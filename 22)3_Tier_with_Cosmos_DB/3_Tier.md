# Azure CRUD App: React + Node.js + Cosmos DB + Key Vault

Moving a Node.js API from Azure SQL to Azure Cosmos DB, adding full CRUD, and securing the secrets with Azure Key Vault.

```
Browser → React (Azure Static Web Apps)
        → Nginx (HTTPS) → Node.js (PM2) on a Linux VM
                              ├── Azure Key Vault  (secrets, via Managed Identity)
                              └── Azure Cosmos DB  (data)
```

## Table of Contents

1. [Why We Use This in Real-World Projects](#1-why-we-use-this-in-real-world-projects)
2. [Prerequisites and Placeholders](#2-prerequisites-and-placeholders)
3. [Azure SQL vs Cosmos DB](#3-azure-sql-vs-cosmos-db)
4. [Check the Existing Backend](#4-check-the-existing-backend)
5. [Create the Cosmos DB Account](#5-create-the-cosmos-db-account)
6. [Connect Node.js to Cosmos DB (CRUD API)](#6-connect-nodejs-to-cosmos-db-crud-api)
7. [Update the React Frontend](#7-update-the-react-frontend)
8. [Deploy to Azure Static Web Apps](#8-deploy-to-azure-static-web-apps)
9. [Secure Secrets with Azure Key Vault](#9-secure-secrets-with-azure-key-vault)
10. [Add a Read Replica (Optional)](#10-add-a-read-replica-optional)
11. [Clean Up](#11-clean-up)
12. [Errors and Solutions](#12-errors-and-solutions)
13. [Security Notes](#13-security-notes)

---

## 1. Why We Use This in Real-World Projects

| Service | Real-world reason |
|---|---|
| Azure Static Web Apps | Hosts the frontend without managing a web server |
| Nginx | Provides HTTPS and forwards requests to the API |
| PM2 | Keeps the Node.js process running and restarts it if it crashes |
| Cosmos DB | Flexible JSON data, fast reads and writes, easy global distribution |
| Key Vault | Keeps secrets out of code and configuration files |
| Managed Identity | Lets the VM access Azure services without a stored password |
| Replication | Brings data closer to users and improves availability |

Typical use cases: user profiles, product catalogs, IoT data and applications with users in several regions.

## 2. Prerequisites and Placeholders

This guide starts from a working setup:

- An Azure subscription and a resource group
- A Linux VM with Node.js, npm and PM2
- Nginx with HTTPS, forwarding to port `3000`
- A Node.js API in `~/sql-app`, running in PM2 as `sql-api`
- A React (Vite) app in `~/hm-react`, hosted on Azure Static Web Apps

Replace these placeholders with your own values:

| Placeholder | Meaning |
|---|---|
| `<resource-group>` | Your resource group |
| `<cosmos-account>` | Cosmos DB account name (globally unique) |
| `<key-vault>` | Key Vault name (globally unique) |
| `<vm-name>` | Your VM name |
| `<vm-ip>` | VM public IP |
| `<api-domain>` | HTTPS domain of your API |

## 3. Azure SQL vs Cosmos DB

| Azure SQL | Cosmos DB for NoSQL |
|---|---|
| SQL server | Cosmos DB account |
| Database | Database (`hmdb`) |
| Table | Container (`users`) |
| Row | Item (JSON document) |
| Username and password | URI and key |

Existing SQL data is **not** copied automatically. This guide starts with an empty container.

## 4. Check the Existing Backend

```bash
ssh -i <your-key>.pem azureuser@<vm-ip>
pm2 status
ls ~/sql-app
```

**Expected:** `sql-api` is `online`, and `server.js` and `node_modules` exist.

## 5. Create the Cosmos DB Account

1. In the Azure portal, search **Azure Cosmos DB** and click **Create**.
2. Choose **Azure Cosmos DB for NoSQL**.
3. Fill in:
   - Resource group: `<resource-group>`
   - Account name: `<cosmos-account>`
   - Location: a region near your VM
   - Capacity mode: **Provisioned throughput**
   - Free Tier Discount: **Apply** (if shown)
4. Click **Review + create**, then **Create**.
5. Open the resource, go to **Settings → Keys**, and note the **URI** and **Primary Key**.

The free tier gives the first 1000 RU/s and 25 GB free, for one account per subscription. If you choose **Serverless**, the code still works, but the free tier and Section 10 do not apply.

## 6. Connect Node.js to Cosmos DB (CRUD API)

### 6.1 Back up and change packages

```bash
cd ~/sql-app
cp server.js server.sql.bak.js
npm uninstall mssql
npm install @azure/cosmos dotenv
npm ls --depth=0
```

**Expected:** `@azure/cosmos`, `cors`, `dotenv` and `express` are listed.

### 6.2 Store the connection values (temporary)

```bash
nano .env
```

```
COSMOS_ENDPOINT=<your-uri>
COSMOS_KEY=<your-primary-key>
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`, then restrict access:

```bash
chmod 600 .env
```

### 6.3 Write the API

This creates the database and container on the first request.

```bash
cat > server.js << 'EOF'
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const { CosmosClient } = require('@azure/cosmos');

const app = express();
app.use(express.json());
app.use(cors());

const client = new CosmosClient({
  endpoint: process.env.COSMOS_ENDPOINT,
  key: process.env.COSMOS_KEY
});

let container;
async function getContainer() {
  if (!container) {
    const { database } = await client.databases.createIfNotExists({ id: 'hmdb' });
    const result = await database.containers.createIfNotExists({
      id: 'users',
      partitionKey: { paths: ['/id'] }
    });
    container = result.container;
  }
  return container;
}

app.get('/', (req, res) => {
  res.send('Node app is running!');
});

app.get('/users', async (req, res) => {
  try {
    const c = await getContainer();
    const { resources } = await c.items
      .query('SELECT c.id, c.name, c.email FROM c ORDER BY c._ts ASC')
      .fetchAll();
    res.json(resources);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/users', async (req, res) => {
  try {
    const { name, email } = req.body;
    if (!name || !email) {
      return res.status(400).json({ error: 'name and email are required' });
    }
    const c = await getContainer();
    await c.items.create({ id: Date.now().toString(), name, email });
    res.status(201).json({ message: 'User added' });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.put('/users/:id', async (req, res) => {
  try {
    const { name, email } = req.body;
    if (!name || !email) {
      return res.status(400).json({ error: 'name and email are required' });
    }
    const c = await getContainer();
    const { id } = req.params;
    await c.item(id, id).replace({ id, name, email });
    res.json({ message: 'User updated' });
  } catch (err) {
    res.status(err.code === 404 ? 404 : 500).json({ error: err.message });
  }
});

app.delete('/users/:id', async (req, res) => {
  try {
    const c = await getContainer();
    const { id } = req.params;
    await c.item(id, id).delete();
    res.json({ message: 'User deleted' });
  } catch (err) {
    res.status(err.code === 404 ? 404 : 500).json({ error: err.message });
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
EOF
```

### 6.4 Restart and test

```bash
pm2 restart sql-api
sleep 5
pm2 logs sql-api --lines 10 --nostream
curl http://localhost:3000/users; echo
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"name":"Ali","email":"ali@test.com"}'; echo
curl http://localhost:3000/users; echo
```

**Expected:** `[]`, then `User added`, then the new record. Confirm it in **Data Explorer → hmdb → users → Items**.

| Method | Route | Action |
|---|---|---|
| GET | `/users` | Fetch users |
| POST | `/users` | Add user |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Delete user |

## 7. Update the React Frontend

This adds **Add, Fetch, Edit and Delete** to the UI.

```bash
cd ~/hm-react
cp src/App.jsx ~/App.jsx.bak
cat > src/App.jsx << 'EOF'
import { useEffect, useState } from 'react';

const API_URL = 'https://<api-domain>';

export default function App() {
  const [users, setUsers] = useState([]);
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [editId, setEditId] = useState(null);
  const [error, setError] = useState('');

  async function request(path, options) {
    const res = await fetch(API_URL + path, options);
    if (!res.ok) throw new Error('Request failed: ' + res.status);
    return res.json();
  }

  async function fetchUsers() {
    try {
      setUsers(await request('/users'));
      setError('');
    } catch (err) {
      setError(err.message);
    }
  }

  useEffect(() => { fetchUsers(); }, []);

  function resetForm() {
    setEditId(null);
    setName('');
    setEmail('');
  }

  async function saveUser() {
    if (!name.trim() || !email.trim()) return;
    try {
      await request(editId ? `/users/${editId}` : '/users', {
        method: editId ? 'PUT' : 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name: name.trim(), email: email.trim() })
      });
      resetForm();
      await fetchUsers();
    } catch (err) {
      setError(err.message);
    }
  }

  async function deleteUser(id) {
    if (!window.confirm('Delete this user?')) return;
    try {
      await request(`/users/${id}`, { method: 'DELETE' });
      if (id === editId) resetForm();
      await fetchUsers();
    } catch (err) {
      setError(err.message);
    }
  }

  function startEdit(u) {
    setEditId(u.id);
    setName(u.name);
    setEmail(u.email);
  }

  return (
    <div style={{ maxWidth: 900, margin: '40px auto', fontFamily: 'Arial' }}>
      <style>{`
        input, button { padding: 10px; margin: 0 8px 8px 0; }
        table { width: 100%; border-collapse: collapse; }
        th, td { border: 1px solid #ccc; padding: 10px; text-align: left; }
      `}</style>
      <h1>Users</h1>
      <input placeholder="Name" value={name} onChange={e => setName(e.target.value)} />
      <input placeholder="Email" value={email} onChange={e => setEmail(e.target.value)} />
      <button onClick={saveUser}>{editId ? 'Update User' : 'Add User'}</button>
      {editId && <button onClick={resetForm}>Cancel</button>}
      <button onClick={fetchUsers}>Fetch Users</button>
      {error && <p style={{ color: 'red' }}>{error}</p>}
      <table>
        <thead>
          <tr><th>ID</th><th>Name</th><th>Email</th><th>Actions</th></tr>
        </thead>
        <tbody>
          {users.map(u => (
            <tr key={u.id}>
              <td>{u.id}</td>
              <td>{u.name}</td>
              <td>{u.email}</td>
              <td>
                <button onClick={() => startEdit(u)}>Edit</button>
                <button onClick={() => deleteUser(u.id)}>Delete</button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
EOF
```

Replace `<api-domain>` in the file, then build:

```bash
nano src/App.jsx
npm run build
```

**Expected:** `✓ built`

## 8. Deploy to Azure Static Web Apps

1. In the portal, open your Static Web App → **Overview → Manage deployment token** and copy it.
2. Save it in a private temporary file:

```bash
(umask 077; nano ~/swa.token)
```

3. Deploy, then delete the file:

```bash
cd ~/hm-react
SWA_CLI_DEPLOYMENT_TOKEN=$(tr -d '[:space:]' < ~/swa.token) npx @azure/static-web-apps-cli deploy ./dist --env production
rm ~/swa.token
```

Type `y` if asked to install the CLI.

**Expected:** `Project deployed to https://...`

4. Open the site, press `Ctrl+F5`, and test Add, Edit, Delete and Fetch.

If your Static Web App is connected to GitHub, commit the same change there, or the next pipeline run will overwrite this deployment.

## 9. Secure Secrets with Azure Key Vault

### 9.1 Create the Key Vault

1. **Key vaults → Create**, in `<resource-group>`, named `<key-vault>`.
2. Access configuration: **Azure role-based access control**.
3. For a lab, leave purge protection disabled. In production, enable it.

### 9.2 Add the secrets

1. **Key Vault → Access control (IAM) → Add role assignment**: give **your account** the **Key Vault Secrets Officer** role. Wait a few minutes.
2. **Objects → Secrets → Generate/Import** and create:

| Name | Value |
|---|---|
| `cosmos-endpoint` | Cosmos DB URI |
| `cosmos-key` | Cosmos DB Primary Key |

### 9.3 Give the VM access

1. **VM → Identity → System assigned → On → Save**.
2. **Key Vault → Access control (IAM) → Add role assignment**: **Key Vault Secrets User** → **Managed identity** → `<vm-name>`.
3. Verify both entries under the **Role assignments** tab.

### 9.4 Update the backend

```bash
cd ~/sql-app
npm install @azure/identity @azure/keyvault-secrets
cp server.js server.before-kv.js
nano server.js
```

Replace everything from `const client = new CosmosClient({` down to the end of the `getContainer()` function with:

```javascript
const { DefaultAzureCredential } = require('@azure/identity');
const { SecretClient } = require('@azure/keyvault-secrets');

const vault = new SecretClient(process.env.KEY_VAULT_URL, new DefaultAzureCredential());

let container;
async function getContainer() {
  if (!container) {
    const endpoint = (await vault.getSecret('cosmos-endpoint')).value;
    const key = (await vault.getSecret('cosmos-key')).value;
    const client = new CosmosClient({ endpoint, key });
    const { database } = await client.databases.createIfNotExists({ id: 'hmdb' });
    const result = await database.containers.createIfNotExists({
      id: 'users',
      partitionKey: { paths: ['/id'] }
    });
    container = result.container;
  }
  return container;
}
```

Keep the `CosmosClient` import at the top and all the routes below.

### 9.5 Remove the key from the VM and test

```bash
echo "KEY_VAULT_URL=https://<key-vault>.vault.azure.net/" > .env
pm2 restart sql-api
sleep 8
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"name":"KVTest","email":"kv@test.com"}'; echo
curl http://localhost:3000/users; echo
```

**Expected:** `User added`, and `KVTest` appears in the list.

## 10. Add a Read Replica (Optional)

A replica is a copy of your data in another Azure region. No code change is required for replication.

**Cost:** throughput and storage are billed per region. For example, 400 RU/s in two regions uses 800 RU/s, within the free tier. In three regions it uses 1200 RU/s, above it. Check your RU/s under **Data Explorer → hmdb → users → Scale & Settings**.

1. Open `<cosmos-account>` → **Replicate data globally**.
2. Click **Manage regions** (or **Add region**).
3. Choose a second region, then **Save**.
4. Keep **Multi-region writes** off.
5. Optional: turn on **Service-Managed Failover** (needs at least two regions).

**Expected:** one write region and one read region.

## 11. Clean Up

Do this only after all tests pass.

```bash
cd ~/sql-app
rm -f server.sql.bak.js server.before-kv.js
rm -f ~/App.jsx.bak
cat .env
```

**Expected:** `.env` contains only `KEY_VAULT_URL`.

- Delete the old **SQL database** and **SQL server** if no longer needed. This permanently removes their data.
- Remove the extra Cosmos DB region if you no longer need it.
- Do **not** delete the whole resource group unless you want to remove the entire project.

## 12. Errors and Solutions

| Error or symptom | Reason | Solution |
|---|---|---|
| Free tier option is missing | Another account already uses it, or Serverless is selected | Use Provisioned throughput, or continue without free tier |
| `cp: warning: behavior of -n is non-portable` | Warning only | Ignore it, or use `cp` without `-n` |
| `remove write-protected regular file` or permission denied on `server.js` | File is owned by another user, such as root | `sudo chown azureuser:azureuser server.js` |
| `injected env (2) from .env` in the error log | Informational message from dotenv | No action needed |
| Old messages in `pm2 logs` | Logs keep earlier runs | Check the newest lines |
| `Use --update-env to update environment variables` | PM2 notice | No action needed here, because the app reads `.env` itself |
| `curl: (7) Failed to connect` right after restart | Server may still be starting | Wait 5 seconds and retry. If it persists, check `pm2 logs sql-api` |
| GET returns `[]` but data was added | Needs checking | Retry, check Data Explorer, and verify the `cosmos-endpoint` value |
| Key Vault `403 Forbidden` | Role is missing or not active yet | Check the role, wait a few minutes, restart PM2 |
| Invalid secret name | Underscores are not allowed | Use letters, numbers and dashes |
| Token shows `command not found` | It was pasted at the shell prompt | Reset the token, then follow Section 8 |
| `200~` appears around pasted text | Terminal bracketed paste characters | Paste into the `nano` file as in Section 8 |
| Deploy stays at `Checking Azure session...` | CLI did not receive the token | Press `Ctrl+C` and repeat Section 8 |
| `StaticSitesClient local binary` not found | First-time setup | Wait while the CLI downloads it |

## 13. Security Notes

- Never share keys or tokens in screenshots, chats, GitHub or LinkedIn. If one is exposed, reset it immediately.
- Do not commit `.env` to Git.
- This demo API has **no authentication**, and CORS allows every origin. Before production, add authentication and restrict CORS to your frontend URL.
- Use test data only.
