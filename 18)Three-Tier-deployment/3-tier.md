# Azure SQL Database + Node.js API on a VM + React Frontend on Azure Static Web Apps

A complete beginner guide: build a database, a secure HTTPS backend API, and a React frontend, all on Azure, step by step.

---

## Table of Contents

- [Why We Use This in Real Time](#why-we-use-this-in-real-time)
- [Architecture](#architecture)
- [Prerequisites and Names Used](#prerequisites-and-names-used)
- [Step 1: Create the Resource Group](#step-1-create-the-resource-group)
- [Step 2: Create Azure SQL Database](#step-2-create-azure-sql-database)
- [Step 3: Create the Table](#step-3-create-the-table)
- [Step 4: Create the Virtual Machine](#step-4-create-the-virtual-machine)
- [Step 5: Open Port 3000](#step-5-open-port-3000)
- [Step 6: Allow the VM in the SQL Firewall](#step-6-allow-the-vm-in-the-sql-firewall)
- [Step 7: Connect with SSH and Install Node.js](#step-7-connect-with-ssh-and-install-nodejs)
- [Step 8: Build the Node.js API](#step-8-build-the-nodejs-api)
- [Step 9: Keep the API Running with PM2](#step-9-keep-the-api-running-with-pm2)
- [Step 10: Enable HTTPS with Nginx and Certbot](#step-10-enable-https-with-nginx-and-certbot)
- [Step 11: Build the React Frontend](#step-11-build-the-react-frontend)
- [Step 12: Push the Code to GitHub](#step-12-push-the-code-to-github)
- [Step 13: Deploy with Azure Static Web Apps](#step-13-deploy-with-azure-static-web-apps)
- [Step 14: Restrict CORS](#step-14-restrict-cors)
- [Step 15: Final Verification](#step-15-final-verification)
- [Step 16: Clean Up](#step-16-clean-up)
- [Errors and Solutions](#errors-and-solutions)

---

## Why We Use This in Real Time

| Component | What it is | Why it is used in real projects |
|---|---|---|
| Resource Group | A logical folder for Azure resources | Keeps one project together. Track cost, control access, and delete everything with one action. |
| Azure SQL Database | Managed SQL Server database (PaaS) | Azure handles backups, patching and high availability. Serverless tier pauses when idle, so you pay less. |
| Virtual Machine (VM) | A server you control (IaaS) | Used when you need full control of the OS and runtime, or to host custom and legacy backends. |
| Node.js + Express | Backend REST API | The browser must never talk to the database directly. The API sits in between and keeps credentials private. |
| PM2 | Node.js process manager | Keeps the API running after you close the terminal, restarts it on crash and on VM reboot. |
| Nginx | Reverse proxy | Receives traffic on ports 80 and 443 and forwards it to the Node app. Hides port 3000 and handles HTTPS. |
| Let's Encrypt + Certbot | Free HTTPS certificates | Browsers require HTTPS. An HTTPS page cannot call an HTTP API (mixed content is blocked). |
| React (Vite) | Frontend library and build tool | Industry standard for building user interfaces. Produces static files in `dist`. |
| GitHub | Source control | Stores the code and triggers automatic deployment. |
| Azure Static Web Apps | Hosting for static frontends | Global hosting with free HTTPS. Builds and deploys automatically from GitHub using GitHub Actions (CI/CD). |
| CORS | Browser security rule | Lets only your frontend website call your API. |

**Which Azure SQL option and why**

| Option | Type | When to use |
|---|---|---|
| Azure SQL Database | PaaS, one database | New cloud apps. Cheapest and fastest to create. **Used in this guide.** |
| Azure SQL Managed Instance | PaaS, full SQL Server instance | Moving an old on-premises SQL Server app with almost 100% compatibility. Takes hours to deploy and costs more. |
| SQL Server on Azure VM | IaaS | Full OS-level control. You manage patching and backups. |

---

## Architecture

```
User Browser
     |
     v
Azure Static Web App (React build, https://YOUR_SWA_URL)
     |  HTTPS request (fetch)
     v
Nginx on VM (ports 80 and 443)  -->  Node.js API (port 3000, managed by PM2)
                                           |
                                           v
                                  Azure SQL Database (hmdb)
```

---

## Prerequisites and Names Used

- An Azure account with an active subscription
- A GitHub account
- A laptop with a browser and a terminal (PowerShell, Terminal)

Replace every value in capital letters (`YOUR_...`) with your own.

| Item | Value used in this guide |
|---|---|
| Resource group | `HM-sql-node-lab` |
| Region | `Central US` (use the same region for SQL and the VM) |
| SQL server name | `YOUR_SQL_SERVER` (must be globally unique, for example `sqlserver-yourname-123`) |
| Database name | `hmdb` |
| SQL admin login | `sqladmin` (different from the VM user to avoid confusion) |
| VM name | `hm-sql` |
| VM username | `azureuser` |
| SSH key name | `hm-sql_key` (downloaded as `hm-sql_key.pem`) |
| DNS label | `YOUR_DNS_LABEL` (for example `hm-sql-api`) |
| API URL | `https://YOUR_DNS_LABEL.centralus.cloudapp.azure.com` |
| GitHub repo | `hm-react-app` |
| Static Web App name | `hm-react-app` |

---

## Step 1: Create the Resource Group

1. Open [portal.azure.com](https://portal.azure.com) and sign in.
2. Search for **Resource groups** and open it.
3. Click **+ Create**.
4. Subscription: select yours.
5. Resource group: `HM-sql-node-lab`
6. Region: `Central US`
7. Click **Review + create**, then **Create**.

**Verify:** `HM-sql-node-lab` appears in the Resource groups list.

---

## Step 2: Create Azure SQL Database

1. Search for **SQL databases**, open it, click **+ Create**.
2. **Basics** tab:
   - Resource group: `HM-sql-node-lab`
   - Database name: `hmdb`
3. Next to **Server**, click **Create new** and fill in:
   - Server name: `YOUR_SQL_SERVER`
   - Location: `Central US`
   - Authentication method: **Use SQL authentication**
   - Server admin login: `sqladmin`
   - Password and Confirm password: a strong password (at least 8 characters, with 3 of these 4: uppercase, lowercase, number, symbol)
   - Click **OK**. Save the password somewhere safe.
4. SQL elastic pool: **No**. Workload environment: **Development**.
5. Under **Compute + storage**, click **Configure database**:
   - Service tier: **General Purpose**
   - Compute tier: **Serverless**
   - Max vCores: `1`
   - Min vCores: `0.5`
   - Enable auto-pause: **ON**, delay `1 hour`
   - Data max size: `32 GB`
   - Zone redundant: **No**
   - Click **Apply**.
6. Backup storage redundancy: **Locally-redundant backup storage**.
7. **Networking** tab:
   - Connectivity method: **Public endpoint** (the default is "No access", change it)
   - Allow Azure services and resources to access this server: **Yes**
   - Add current client IP address: **Yes**
   - Connection policy: **Default**, Minimum TLS version: **TLS 1.2**
8. Leave **Security**, **Additional settings** and **Tags** as default.
9. Click **Review + create**, check the summary, then **Create**. It takes 2 to 5 minutes.
10. When "Your deployment is complete" appears, click **Go to resource**.

**Verify:** The database page shows **Status: Online**.

Serverless note: the first request after idle time can take about a minute, because the database is resuming.

---

## Step 3: Create the Table

1. Open the database `hmdb` and click **Query editor (preview)** in the left menu.
2. Select the **SQL authentication** tab (not Microsoft Entra), enter `sqladmin` and your password, click **OK**.
3. If you see an IP error, click the **Allowlist IP** link under the error and sign in again.
4. Click **New query**, paste this and click **Run**:

```sql
CREATE TABLE users (
  id INT IDENTITY(1,1) PRIMARY KEY,
  name NVARCHAR(100),
  email NVARCHAR(100)
);

INSERT INTO users (name, email) VALUES ('Hamza', 'hamza@test.com');
INSERT INTO users (name, email) VALUES ('Ali', 'ali@test.com');

SELECT * FROM users;
```

**Verify:** The Results pane shows 2 rows (Hamza and Ali). Under `dbo` > Tables, `dbo.users` is listed.

---

## Step 4: Create the Virtual Machine

1. Search for **Virtual machines**, click **Create**, then **Azure virtual machine**.
2. **Basics** tab:
   - Resource group: `HM-sql-node-lab`
   - Virtual machine name: `hm-sql`
   - Region: `Central US` (same as SQL)
   - Availability options: **No infrastructure redundancy required**
   - Image: **Ubuntu Server 24.04 LTS** (22.04 LTS also works)
   - Size: a small B-series size (for example `Standard_B1s`, `B1ms` or `B2ats_v2`). Any available size works for this lab.
   - Authentication type: **SSH public key**
   - Username: `azureuser`
   - SSH public key source: **Generate new key pair**, Key pair name: `hm-sql_key`
   - Public inbound ports: **Allow selected ports**, select **SSH (22)** and **HTTP (80)**
3. **Networking** tab: NIC network security group must be **Basic** (not None).
4. Click **Review + create**, then **Create**.
5. In the popup click **Download private key and create resource**. The file `hm-sql_key.pem` is downloaded **only once**, keep it safe.
6. Click **Go to resource** and note the **Public IP address** (called `VM_PUBLIC_IP` below).

**Verify:** The VM Overview shows **Status: Running** and a Public IP.

---

## Step 5: Open Port 3000

The Node app will run on port 3000.

1. Open VM `hm-sql`, then **Networking** > **Network settings**.
2. Click **Create port rule** > **Inbound port rule**.
3. Destination port ranges: `3000`, Protocol: **TCP**, Action: **Allow**, Name: `Allow-3000`.
4. Click **Add**.

**Verify:** The inbound rules list shows SSH (22), HTTP (80) and `Allow-3000`.

---

## Step 6: Allow the VM in the SQL Firewall

1. Search for **SQL servers** and open `YOUR_SQL_SERVER`.
2. Open **Networking** (under Security), **Public access** tab.
3. Under **Firewall rules**, click **+ Add a firewall rule**:
   - Rule name: `vm-hm-sql`
   - Start IPv4 address and End IPv4 address: `VM_PUBLIC_IP` (same value in both)
4. Click **OK**, then **Save**.

**Verify:** The message "Successfully updated server firewall rules" appears and the rule is listed after a page refresh.

---

## Step 7: Connect with SSH and Install Node.js

**Connect from your laptop terminal** (go to the folder that contains the key file first):

```bash
cd ~/Downloads
chmod 400 hm-sql_key.pem
ssh -i hm-sql_key.pem azureuser@VM_PUBLIC_IP
```

(`chmod` is for Mac and Linux only. On Windows PowerShell skip it.) Type `yes` when asked "Are you sure you want to continue connecting?".

**Verify:** The prompt becomes `azureuser@hm-sql:~$`.

**Install Node.js 20 on the VM:**

```bash
sudo apt update
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

**Verify:**

```bash
node -v
npm -v
```

`node -v` prints `v20.x.x` and `npm -v` prints a version number.

---

## Step 8: Build the Node.js API

**Create the project:**

```bash
mkdir sql-app
cd sql-app
npm init -y
npm install express mssql cors
```

**Verify:** `ls` shows `node_modules`, `package.json`, `package-lock.json`.

**Create the API file:**

```bash
nano server.js
```

Paste the code below. Replace `YOUR_SQL_SERVER` and `YOUR_SQL_PASSWORD` with your values.

```javascript
const express = require('express');
const cors = require('cors');
const sql = require('mssql');

const app = express();
app.use(express.json());
app.use(cors()); // allows all origins for now, restricted in Step 14

const config = {
  user: 'sqladmin',
  password: 'YOUR_SQL_PASSWORD',
  server: 'YOUR_SQL_SERVER.database.windows.net',
  database: 'hmdb',
  options: { encrypt: true, trustServerCertificate: false }
};

app.get('/', (req, res) => {
  res.send('Node app is running!');
});

app.get('/users', async (req, res) => {
  try {
    const pool = await sql.connect(config);
    const result = await pool.request().query('SELECT * FROM users');
    res.json(result.recordset);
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
    const pool = await sql.connect(config);
    await pool.request()
      .input('name', sql.NVarChar(100), name)
      .input('email', sql.NVarChar(100), email)
      .query('INSERT INTO users (name, email) VALUES (@name, @email)');
    res.status(201).json({ message: 'User added' });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

Save with `Ctrl + O`, `Enter`, then exit with `Ctrl + X`. Do not press `Ctrl + C` while pasting; wait 2 to 3 seconds for the paste to finish.

Note: the password is written inside the file only for this lab. In real projects use environment variables or Azure Key Vault.

**Verify the file:**

```bash
tail -3 server.js
```

The last line is `app.listen(3000, ...)`.

**Test run:**

```bash
node server.js
```

The terminal prints `Server running on port 3000`. In your laptop browser open:

- `http://VM_PUBLIC_IP:3000/` shows `Node app is running!`
- `http://VM_PUBLIC_IP:3000/users` shows the JSON for Hamza and Ali

Stop the app with `Ctrl + C`.

---

## Step 9: Keep the API Running with PM2

```bash
sudo npm install -g pm2
pm2 start server.js --name sql-api
pm2 save
pm2 startup
```

`pm2 startup` prints a long command that starts with `sudo env PATH=...`. Copy that line, run it, then run:

```bash
pm2 save
```

**Verify:**

```bash
pm2 status
```

`sql-api` shows **online**. Open `http://VM_PUBLIC_IP:3000/users` again and the JSON still loads. The API now keeps running after you close the terminal and after a VM reboot.

---

## Step 10: Enable HTTPS with Nginx and Certbot

Why: the React site on Azure Static Web Apps is served over HTTPS, and browsers block its calls to an HTTP API. The API must have HTTPS too, and a certificate needs a DNS name instead of a raw IP.

**10.1 Add a DNS name to the public IP (portal)**

1. Open VM `hm-sql`, **Overview**, click the Public IP address link (`hm-sql-ip`).
2. Open **Configuration**.
3. DNS name label: `YOUR_DNS_LABEL` (lowercase letters, numbers and `-` only, unique).
4. Click **Save**.

**Verify:** After refresh the full name shows: `YOUR_DNS_LABEL.centralus.cloudapp.azure.com`

**10.2 Open port 443 (portal)**

VM > **Networking** > **Network settings** > **Create port rule** > **Inbound port rule**: port `443`, Protocol **TCP**, Action **Allow**, Name `Allow-443`, then **Add**.

**Verify:** The rules list shows 22, 80, 3000 and 443.

**10.3 Install Nginx (VM terminal)**

```bash
sudo apt install -y nginx
```

**Verify:** `http://VM_PUBLIC_IP` in the browser shows **Welcome to nginx!**

**10.4 Connect Nginx to the Node app**

```bash
sudo tee /etc/nginx/sites-available/api > /dev/null << 'EOF'
server {
    listen 80;
    server_name YOUR_DNS_LABEL.centralus.cloudapp.azure.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/api /etc/nginx/sites-enabled/api
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

**Verify:** `nginx -t` prints `syntax is ok` and `test is successful`. Then `http://YOUR_DNS_LABEL.centralus.cloudapp.azure.com/users` (no port) shows the JSON.

**10.5 Get a free HTTPS certificate**

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d YOUR_DNS_LABEL.centralus.cloudapp.azure.com
```

Answer the prompts: enter your email, type `Y` for the terms of service, and `N` for sharing your email.

**Verify:** The message "Congratulations! You have successfully enabled HTTPS" appears. Open `https://YOUR_DNS_LABEL.centralus.cloudapp.azure.com/users`. It shows the JSON with a lock icon. Certificates renew automatically; test with:

```bash
sudo certbot renew --dry-run
```

---

## Step 11: Build the React Frontend

This guide builds the React app on the same VM. Vite needs Node 20.19 or newer (or 22.12 or newer), which the Node 20 install in Step 7 provides. You can also do this on your laptop if Node and Git are installed.

**11.1 Create the project**

```bash
cd ~
npm create vite@latest hm-react -- --template react
```

Choose the defaults for any questions about linter or DevTools. When asked "Install with npm and start now?", answer **No**.

```bash
cd hm-react
npm install
```

**Verify:** `ls` shows `node_modules`, `package.json`, `src`, `index.html`.

**11.2 Clear the default styles**

```bash
: > src/index.css
```

**Verify:** `wc -c src/index.css` prints `0 src/index.css`.

**11.3 Replace `src/App.css`**

```bash
cat > src/App.css << 'EOF'
.container { max-width: 600px; margin: 40px auto; padding: 0 16px; font-family: Arial, sans-serif; }
form { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
input { padding: 8px; flex: 1; min-width: 140px; }
button { padding: 8px 16px; cursor: pointer; }
table { width: 100%; border-collapse: collapse; margin-top: 12px; }
th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
th { background: #f0f0f0; }
.status { color: #b00020; }
EOF
```

**11.4 Replace `src/App.jsx`**

Use `nano`, because a long paste with `cat > ... << 'EOF'` can break in an SSH terminal.

```bash
rm src/App.jsx
nano src/App.jsx
```

Paste this code. Replace the API URL with your own.

```jsx
import { useEffect, useState } from 'react'
import './App.css'

const API_URL = 'https://YOUR_DNS_LABEL.centralus.cloudapp.azure.com'

function App() {
  const [users, setUsers] = useState([])
  const [name, setName] = useState('')
  const [email, setEmail] = useState('')
  const [status, setStatus] = useState('')

  async function loadUsers() {
    setStatus('Loading...')
    try {
      const res = await fetch(API_URL + '/users')
      if (!res.ok) throw new Error('Server error ' + res.status)
      setUsers(await res.json())
      setStatus('')
    } catch (err) {
      setStatus('Error: ' + err.message)
    }
  }

  async function addUser(e) {
    e.preventDefault()
    try {
      const res = await fetch(API_URL + '/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name, email }),
      })
      if (!res.ok) throw new Error('Server error ' + res.status)
      setName('')
      setEmail('')
      loadUsers()
    } catch (err) {
      setStatus('Error: ' + err.message)
    }
  }

  useEffect(() => {
    loadUsers()
  }, [])

  return (
    <div className="container">
      <h1>Users</h1>

      <form onSubmit={addUser}>
        <input
          value={name}
          onChange={(e) => setName(e.target.value)}
          placeholder="Name"
          required
        />
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="Email"
          required
        />
        <button type="submit">Add User</button>
      </form>

      <p className="status">{status}</p>

      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
          </tr>
        </thead>
        <tbody>
          {users.map((u) => (
            <tr key={u.id}>
              <td>{u.id}</td>
              <td>{u.name}</td>
              <td>{u.email}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  )
}

export default App
```

Save with `Ctrl + O`, `Enter`, exit with `Ctrl + X`.

**Verify:**

```bash
tail -3 src/App.jsx
grep API_URL src/App.jsx
```

The last line is `export default App`, and `grep` shows your HTTPS API URL.

**11.5 Build**

```bash
npm run build
ls dist
```

**Verify:** The output ends with `built in ...` and `dist` contains `index.html` and `assets`. The dev server (`npm run dev`) is not used on the VM because port 5173 is not open. The site is tested after deployment in Step 13.

---

## Step 12: Push the Code to GitHub

**12.1 Install GitHub CLI and sign in (VM)**

```bash
sudo apt install -y gh
gh auth login
```

Answer the prompts:

1. Where do you use GitHub? **GitHub.com**
2. Preferred protocol for Git operations? **HTTPS**
3. Authenticate Git with your GitHub credentials? **Y**
4. How would you like to authenticate? **Login with a web browser**

The terminal shows a one-time code. On your laptop open `https://github.com/login/device`, enter the code and click **Authorize**. Then press `Enter` in the VM terminal.

A message "Failed opening a web browser" is normal on a VM and can be ignored.

**Verify:** The terminal prints `Logged in as YOUR_GITHUB_USERNAME`.

**12.2 Set your Git identity**

```bash
git config --global user.email "your-email@example.com"
git config --global user.name "Your Name"
```

**12.3 Commit and push**

```bash
cd ~/hm-react
git init
git add .
git commit -m "first commit"
git branch -M main
gh repo create hm-react-app --public --source=. --remote=origin --push
```

**Verify:** The terminal prints `Pushed commits to https://github.com/YOUR_GITHUB_USERNAME/hm-react-app.git`. On GitHub you can see `src`, `package.json` and `index.html`. The folders `node_modules` and `dist` must not be there.

---

## Step 13: Deploy with Azure Static Web Apps

**13.1 Create the Static Web App**

1. In the Azure portal search for **Static Web Apps** and click **+ Create**.
2. **Basics** tab:
   - Subscription: yours
   - Resource group: `HM-sql-node-lab`
   - Name: `hm-react-app`
   - Plan type: **Free**
   - Region for Azure Functions API and staging environments: `Central US` (used only for staging, no API is used here)
3. **Deployment details**:
   - Source: **GitHub**
   - Click **Sign in with GitHub** and authorize
   - Organization: your GitHub username
   - Repository: `hm-react-app`
   - Branch: `main`
4. **Build details**:
   - Build Presets: **React**
   - App location: `/`
   - Api location: leave empty
   - Output location: `dist` (the React preset suggests `build`, change it to `dist` because Vite builds into `dist`)
5. Click **Review + create**, then **Create**.
6. When the deployment completes, click **Go to resource** and copy the **URL** (`https://YOUR_SWA_URL`).

**13.2 Wait for the automatic deployment**

Azure adds a GitHub Actions workflow file to your repo, which builds and deploys the site.

1. On GitHub open the repo > **Actions** tab (or use the **GitHub Action runs** link on the Static Web App Overview page).
2. Wait 2 to 3 minutes until the workflow run turns green.

**Verify:** Open `https://YOUR_SWA_URL`. The page shows the **Users** heading and form, the table lists Hamza and Ali, and **Add User** adds a new row. The first load can take about a minute while the serverless database resumes.

From now on, every `git push` to `main` redeploys the site automatically.

---

## Step 14: Restrict CORS

Until now the API allows every website. Allow only your Static Web App.

On the VM:

```bash
cd ~/sql-app
nano server.js
```

Replace this line:

```javascript
app.use(cors()); // allows all origins for now, restricted in Step 14
```

with:

```javascript
app.use(cors({ origin: 'https://YOUR_SWA_URL' }));
```

The origin must match exactly: it starts with `https://` and has no trailing `/`. Save, exit, then restart:

```bash
pm2 restart sql-api
```

**Verify:** Reload `https://YOUR_SWA_URL`. The table still loads and **Add User** still works. Port 3000 is only needed for the first direct test in Step 8. Nginx reaches the app locally, so you can delete the `Allow-3000` rule in the VM network settings.

---

## Step 15: Final Verification

| Check | Expected result |
|---|---|
| Database | `hmdb` is **Online** and `SELECT * FROM users` returns rows |
| API over HTTPS | `https://YOUR_DNS_LABEL.centralus.cloudapp.azure.com/users` shows JSON with a lock icon |
| PM2 | `pm2 status` shows `sql-api` **online** |
| Static Web App | `https://YOUR_SWA_URL` shows the users table |
| Add User | A new user appears in the table and in the SQL table |

---

## Step 16: Clean Up

Delete everything to stop charges (the VM bills while it is running, and the database storage bills while the database exists).

1. Portal > **Resource groups** > `HM-sql-node-lab`.
2. Click **Delete resource group**, type the group name, click **Delete**.

This removes the VM, public IP, SQL server and database, and the Static Web App. The GitHub repo `hm-react-app` stays until you delete it on GitHub.

---

## Errors and Solutions

| Stage | Error | Cause | Solution |
|---|---|---|---|
| SQL create | Red error "The value must not be empty" under Server | The server was not created yet | Click **Create new** under Server and complete the panel |
| SQL create | Password errors (at least 8 characters, three categories) | Weak password | Use 8 or more characters with 3 of: uppercase, lowercase, number, symbol. Confirm password must match |
| SQL create | Server name not available | Server names are globally unique | Add numbers, for example `sqlserver-yourname-4587` |
| SQL create | Page seems to disappear after clicking OK | The panel closed and returned to the Create page | Scroll up. The server is already selected in the form |
| SQL create | Cannot connect later because "No access" was selected | Connectivity method defaults to No access | Set **Public endpoint** (SQL server > Networking) |
| Query editor | Entra login "Connect as ..." fails | The server uses SQL authentication | Choose the **SQL authentication** tab and use `sqladmin` |
| Query editor | Cannot open server, client with IP address is not allowed | Your IP is not in the firewall | Click **Allowlist IP** or add your IP in SQL server > Networking |
| Query editor / API | Timeout or ETIMEOUT on first request | Serverless database is resuming from pause | Wait about 1 minute and retry |
| Query editor | There is already an object named 'users' | Table already exists | Run only `SELECT * FROM users;` |
| VM create | Size not available or zone capacity error | Size or zone unavailable in the region | Choose another small size, set availability to **No infrastructure redundancy required** |
| SSH | Permission denied (publickey) | Wrong key file, folder or username | Run the command in the folder containing `hm-sql_key.pem` and use `azureuser` |
| SSH | Connection timed out | SSH rule or IP is wrong | Check inbound port 22 and the VM public IP |
| SSH (Windows) | UNPROTECTED PRIVATE KEY FILE | Key file permissions too open | In PowerShell: `icacls .\hm-sql_key.pem /inheritance:r` then `icacls .\hm-sql_key.pem /grant:r "$($env:USERNAME):(R)"` |
| API test | Browser cannot open `:3000` | Port 3000 rule missing, or `https` used | Add `Allow-3000` and use `http://` for port 3000 |
| Node | Login failed for user | Wrong user or password in `server.js` | Fix `user` and `password` in `server.js`, then `pm2 restart sql-api` |
| Node | Cannot open server, IP not allowed (from VM) | VM IP missing in SQL firewall | Add the VM public IP in Step 6 |
| Node | EADDRINUSE port 3000 already in use | An old Node process is running | `pkill -f "node server.js"` or `pm2 restart sql-api` |
| Terminal | Paste stops at a `>` prompt | Long heredoc paste broke in SSH | Press `Ctrl + C`, create the file with `nano` instead |
| Nginx | `nginx -t` fails | Typo in the config or DNS name | Re-check `server_name` and the config text |
| Nginx | 502 Bad Gateway | Node app is not running | `pm2 status`, then `pm2 restart sql-api` |
| Nginx | `ln: failed to create symbolic link, File exists` or `rm: cannot remove default` | Already done earlier | Harmless, continue with the next command |
| Certbot | Timeout during connect | Port 80 closed or DNS label not saved | Check the port 80 rule and the DNS name label |
| Certbot | DNS problem or NXDOMAIN | DNS name label not saved or wrong | Save the label in the public IP Configuration and retry |
| React | Vite says it requires a newer Node version | Node is too old | Use Node 20.19 or newer (or 22.12 or newer) |
| GitHub | gh: Failed opening a web browser | A VM has no browser | Ignore it. Open `github.com/login/device` on your laptop and enter the code |
| GitHub | Please tell me who you are | Git identity not set | Run the two `git config --global` commands, then commit again |
| GitHub | nothing to commit | Already committed | Skip to the `gh repo create` command |
| GitHub | repository name already exists | The repo was created earlier | `git remote add origin https://github.com/YOUR_GITHUB_USERNAME/hm-react-app.git` then `git push -u origin main` |
| Static Web App | Blank page or 404 | Output location was left as `build` | In the repo file `.github/workflows/azure-static-web-apps-*.yml` set `output_location: "dist"`, commit and push |
| Static Web App | Workflow shows red (failed) | Build error | Open the failed run in the Actions tab and read the error |
| Frontend | Error: Failed to fetch | Wrong API URL, HTTPS not working, or CORS mismatch | Open the API URL in the browser, check `API_URL` in `App.jsx` and the CORS origin |
| Frontend | Mixed Content blocked in the console | The API URL starts with `http://` | Use the HTTPS API URL from Step 10 |
| Frontend | Error: Server error 500 | Database is resuming, or a SQL problem | Retry after a minute, then check `pm2 logs sql-api` |
| CORS | CORS error after restricting | Origin does not match exactly | Use `https://YOUR_SWA_URL` with no trailing slash, then `pm2 restart sql-api` |
