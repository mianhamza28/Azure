https://github.com/mianhamza28/myapp-frontend


https://github.com/mianhamza28/myapp-backend


# Build and Deploy a Full-Stack App on Azure: React + Node.js + PostgreSQL (Docker), Static Web Apps, VM Image and Load Balancer

*A complete, beginner-friendly, step-by-step guide with every command, every file, and every error I hit along the way (with fixes).*

---

## What you will build

A small but real full-stack app (a Taskboard: add, complete, filter and delete tasks) deployed the way production systems are:

```
                         HTTPS
  Browser  ───────────────────────────►  Azure Static Web Apps
     │                                    (React frontend, built by GitHub Actions)
     │  HTTPS (API calls)
     ▼
  Azure Front Door  ──HTTP──►  Azure Load Balancer (public IP, port 80)
  (free HTTPS endpoint)                │
                                       ├──► Backend VM 1  (Node + Express, port 3000)
                                       ├──► Backend VM 2  (created from the same VM image)
                                       └──► Backend VM 3
                                                   │  private network only
                                                   ▼
                                          DB VM: PostgreSQL in Docker (port 5432)
```

**Stack and versions used**

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 5 |
| Backend | Node.js 22 LTS, Express 4, `pg` |
| Database | PostgreSQL 16 in Docker |
| Containers | Docker, Docker Compose |
| Hosting | Azure Static Web Apps, Azure VMs, Azure Load Balancer, Azure Front Door |
| CI/CD | GitHub + GitHub Actions |

**Two decisions that matter (and save you hours)**

1. **Run PostgreSQL on its own VM (or a managed database), never on every backend VM.** If each backend VM ran its own Postgres, every VM would have a different copy of your data. All backend VMs must talk to one database.
2. **Put the backend code in `/opt`, not in your home folder.** The standard way to create a VM image (`waagent -deprovision+user`) deletes the admin user *and its entire home directory*. Code in `~/` would vanish from the image. Details in Part 10.

> **Node.js version:** Node.js 20 reached end-of-life in April 2026. Use **Node 22 LTS** (supported until April 2027) or newer.

---

## Table of contents

1. [Prerequisites](#part-1-prerequisites)
2. [Create the two GitHub repositories](#part-2-create-the-two-github-repositories)
3. [Build the React frontend](#part-3-build-the-react-frontend)
4. [Build the Node.js + Express + PostgreSQL backend](#part-4-build-the-nodejs--express--postgresql-backend)
5. [Run everything locally with Docker](#part-5-run-everything-locally-with-docker)
6. [Connect frontend and backend locally](#part-6-connect-frontend-and-backend-locally)
7. [Push both projects to GitHub](#part-7-push-both-projects-to-github)
8. [Deploy the frontend to Azure Static Web Apps](#part-8-deploy-the-frontend-to-azure-static-web-apps)
9. [Create the database VM and backend VM](#part-9-create-the-database-vm-and-backend-vm)
10. [Create a VM image](#part-10-create-a-vm-image)
11. [Add multiple VMs and a load balancer](#part-11-add-multiple-vms-and-a-load-balancer)
12. [Add HTTPS and connect the frontend to the live backend](#part-12-add-https-and-connect-the-frontend-to-the-live-backend)
13. [Troubleshooting: errors and solutions](#part-13-troubleshooting-errors-and-solutions)
14. [Security checklist](#part-14-security-checklist)
15. [Clean up to avoid surprise bills](#part-15-clean-up-to-avoid-surprise-bills)
16. [Command cheat sheet](#part-16-command-cheat-sheet)
17. [Publishing kit (Hashnode + LinkedIn)](#part-17-publishing-kit)

---

## Part 1: Prerequisites

You need accounts for **GitHub** and **Microsoft Azure** (a free trial works; some resources below are paid, see Part 15).

Install these on your PC (Windows examples; macOS/Linux have equivalents):

```powershell
winget install OpenJS.NodeJS.LTS      # Node.js (LTS)
winget install Git.Git                # Git
winget install GitHub.cli             # GitHub CLI ("gh")
```

Also install **VS Code** and **Docker Desktop** from their websites. Close and reopen PowerShell (and VS Code) after installing, so the new programs are on your `PATH`.

Verify everything:

```powershell
node -v      # v22.x or newer
npm -v
git --version
gh --version
docker --version
docker compose version
```

Tell Git who you are (required for your first commit):

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Part 2: Create the two GitHub repositories

We use **two repositories**: one for the frontend, one for the backend. They deploy to different places and change at different speeds.

Create the folders:

```powershell
mkdir myapp-frontend
mkdir myapp-backend
```

### Option A: GitHub CLI (fast)

Log in once:

```powershell
gh auth login
```

Answer the prompts: **GitHub.com** → **HTTPS** → **Y** (authenticate Git) → **Login with a web browser**. Copy the 8-character code shown, press Enter, paste it in the browser and click **Authorize**. Check:

```powershell
gh auth status
```

Later, once a project folder has code in it, one command creates the repo and pushes it (we do this in Part 7):

```powershell
git init
git add .
git commit -m "first commit"
gh repo create myapp-frontend --private --source=. --remote=origin --push
```

### Option B: VS Code only

Open the folder in VS Code → **Source Control** icon → **Publish to GitHub** → sign in → choose **Private** → **Publish**. (Make at least one commit first.)

> **About branch names:** older Git versions create `master`, newer setups use `main`. Both work. The workflow file Azure generates in Part 8 matches whichever branch you select. In my examples the branch is `master`.

---

## Part 3: Build the React frontend

The frontend has one rule: **every backend call goes through one file** (`src/api/client.js`) and the backend URL comes from an environment variable. That makes connecting to the backend later a one-line change.

It also includes a **mock mode** (data stored in the browser's `localStorage`), so you can build and deploy the UI before the backend exists.

### Project structure

```
myapp-frontend/
├── public/
│   └── staticwebapp.config.json
├── src/
│   ├── api/
│   │   ├── client.js        # fetch wrapper (the only place that knows the URL)
│   │   ├── mockTasks.js     # fake backend using localStorage
│   │   └── tasks.js         # picks mock or real API
│   ├── components/
│   │   ├── TaskForm.jsx
│   │   └── TaskList.jsx
│   ├── hooks/
│   │   └── useTasks.js      # loading / error / CRUD state
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

### The API contract (what the backend must provide)

| Method | URL | Body | Response |
|---|---|---|---|
| GET | `/api/tasks` | none | `[{ id, title, done, createdAt }]` |
| POST | `/api/tasks` | `{ title }` | the new task |
| PATCH | `/api/tasks/:id` | `{ done }` or `{ title }` | the updated task |
| DELETE | `/api/tasks/:id` | none | `204 No Content` |
| GET | `/health` | none | `200` (for the load balancer) |

Errors always look like `{ "message": "what went wrong" }`.

### Files

**`package.json`**

```json
{
  "name": "myapp-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1",
    "vite": "^5.4.0"
  }
}
```

**`vite.config.js`**

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

**`index.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Taskboard</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=Public+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**`.env.example`** (copy it to `.env`)

```bash
# Backend base URL (load balancer / domain). No trailing slash.
VITE_API_URL=http://localhost:3000

# true = run without a backend, using the browser's localStorage (testing only)
VITE_USE_MOCK=true
```

**`.gitignore`**

```text
node_modules
dist
.env
```

**`public/staticwebapp.config.json`** (makes page refreshes work on Azure and keeps `/api/*` out of the HTML fallback)

```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/api/*", "/assets/*", "/*.{png,jpg,svg,ico,css,js}"]
  }
}
```

**`src/main.jsx`**

```jsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';
import './styles.css';

createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**`src/api/client.js`**

```javascript
// Every backend call goes through this file.
// The backend URL is configured only in .env (VITE_API_URL).
const BASE_URL = (import.meta.env.VITE_API_URL || '').replace(/\/$/, '');

export async function request(path, options = {}) {
  let res;
  try {
    res = await fetch(`${BASE_URL}${path}`, {
      headers: { 'Content-Type': 'application/json' },
      ...options,
    });
  } catch {
    throw new Error('Cannot reach the server. Check your internet connection or the backend.');
  }

  if (!res.ok) {
    let message = `Request failed (${res.status})`;
    try {
      const body = await res.json();
      if (body.message) message = body.message;
    } catch { /* response body was not JSON */ }
    throw new Error(message);
  }

  if (res.status === 204) return null;

  const type = res.headers.get('content-type') || '';
  if (!type.includes('application/json')) {
    throw new Error('The backend did not return JSON. Check VITE_API_URL.');
  }
  return res.json();
}
```

**`src/api/mockTasks.js`**

```javascript
// Used until the backend is ready (VITE_USE_MOCK=true).
const KEY = 'taskboard-mock';
const wait = (ms = 250) => new Promise((r) => setTimeout(r, ms));

const read = () => {
  try { return JSON.parse(localStorage.getItem(KEY)) ?? []; } catch { return []; }
};
const write = (tasks) => localStorage.setItem(KEY, JSON.stringify(tasks));

export const mockTasks = {
  async list() { await wait(); return read(); },
  async create(title) {
    await wait();
    const task = { id: crypto.randomUUID(), title, done: false, createdAt: new Date().toISOString() };
    write([task, ...read()]);
    return task;
  },
  async update(id, changes) {
    await wait();
    const tasks = read().map((t) => (t.id === id ? { ...t, ...changes } : t));
    write(tasks);
    return tasks.find((t) => t.id === id);
  },
  async remove(id) {
    await wait();
    write(read().filter((t) => t.id !== id));
    return null;
  },
};
```

**`src/api/tasks.js`**

```javascript
import { request } from './client.js';
import { mockTasks } from './mockTasks.js';

// Node backend endpoints:
//   GET    /api/tasks          -> [{ id, title, done, createdAt }]
//   POST   /api/tasks          body: { title }
//   PATCH  /api/tasks/:id      body: { done } or { title }
//   DELETE /api/tasks/:id      -> 204
const realTasks = {
  list: () => request('/api/tasks'),
  create: (title) => request('/api/tasks', { method: 'POST', body: JSON.stringify({ title }) }),
  update: (id, changes) => request(`/api/tasks/${id}`, { method: 'PATCH', body: JSON.stringify(changes) }),
  remove: (id) => request(`/api/tasks/${id}`, { method: 'DELETE' }),
};

export const tasksApi = import.meta.env.VITE_USE_MOCK === 'true' ? mockTasks : realTasks;
```

**`src/hooks/useTasks.js`**

```javascript
import { useCallback, useEffect, useState } from 'react';
import { tasksApi } from '../api/tasks.js';

export function useTasks() {
  const [tasks, setTasks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  const run = useCallback(async (fn) => {
    setError('');
    try { return await fn(); } catch (e) { setError(e.message); }
  }, []);

  const load = useCallback(async () => {
    setLoading(true);
    const data = await run(() => tasksApi.list());
    if (data) setTasks(data);
    setLoading(false);
  }, [run]);

  useEffect(() => { load(); }, [load]);

  const add = async (title) => {
    const task = await run(() => tasksApi.create(title));
    if (task) setTasks((prev) => [task, ...prev]);
    return Boolean(task);
  };

  const toggle = async (task) => {
    const updated = await run(() => tasksApi.update(task.id, { done: !task.done }));
    if (updated) setTasks((prev) => prev.map((t) => (t.id === task.id ? updated : t)));
  };

  const remove = async (id) => {
    const ok = await run(async () => { await tasksApi.remove(id); return true; });
    if (ok) setTasks((prev) => prev.filter((t) => t.id !== id));
  };

  return { tasks, loading, error, add, toggle, remove, reload: load };
}
```

**`src/components/TaskForm.jsx`**

```jsx
import { useState } from 'react';

export default function TaskForm({ onAdd }) {
  const [title, setTitle] = useState('');
  const [busy, setBusy] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    const value = title.trim();
    if (!value || busy) return;
    setBusy(true);
    const ok = await onAdd(value);
    if (ok) setTitle('');
    setBusy(false);
  }

  return (
    <form className="task-form" onSubmit={handleSubmit}>
      <label htmlFor="new-task" className="visually-hidden">New task</label>
      <input
        id="new-task"
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="What needs doing?"
        maxLength={120}
        autoComplete="off"
      />
      <button type="submit" disabled={busy || !title.trim()}>
        {busy ? 'Adding' : 'Add task'}
      </button>
    </form>
  );
}
```

**`src/components/TaskList.jsx`**

```jsx
export default function TaskList({ tasks, onToggle, onRemove }) {
  return (
    <ul className="task-list">
      {tasks.map((task) => (
        <li key={task.id} className={task.done ? 'task done' : 'task'}>
          <label>
            <input type="checkbox" checked={task.done} onChange={() => onToggle(task)} />
            <span className="task-title">{task.title}</span>
          </label>
          <button className="ghost" onClick={() => onRemove(task.id)} aria-label={`Delete ${task.title}`}>
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

**`src/App.jsx`**

```jsx
import { useMemo, useState } from 'react';
import { useTasks } from './hooks/useTasks.js';
import TaskForm from './components/TaskForm.jsx';
import TaskList from './components/TaskList.jsx';

const FILTERS = ['All', 'Open', 'Done'];

export default function App() {
  const { tasks, loading, error, add, toggle, remove, reload } = useTasks();
  const [filter, setFilter] = useState('All');

  const visible = useMemo(() => {
    if (filter === 'Open') return tasks.filter((t) => !t.done);
    if (filter === 'Done') return tasks.filter((t) => t.done);
    return tasks;
  }, [tasks, filter]);

  const openCount = tasks.filter((t) => !t.done).length;

  return (
    <main className="shell">
      <header className="masthead">
        <h1>Taskboard</h1>
        <p className="count">
          <strong>{openCount}</strong> {openCount === 1 ? 'task' : 'tasks'} left
        </p>
      </header>

      <TaskForm onAdd={add} />

      {error && (
        <div className="notice" role="alert">
          <span>{error}</span>
          <button className="ghost" onClick={reload}>Try again</button>
        </div>
      )}

      <nav className="filters" aria-label="Filter tasks">
        {FILTERS.map((f) => (
          <button key={f} className={f === filter ? 'chip active' : 'chip'} onClick={() => setFilter(f)}>
            {f}
          </button>
        ))}
      </nav>

      {loading ? (
        <p className="empty">Loading tasks…</p>
      ) : visible.length === 0 ? (
        <p className="empty">
          {tasks.length === 0 ? 'No tasks yet. Add your first one above.' : `No ${filter.toLowerCase()} tasks.`}
        </p>
      ) : (
        <TaskList tasks={visible} onToggle={toggle} onRemove={remove} />
      )}
    </main>
  );
}
```

**`src/styles.css`**

```css
:root {
  --bg: #e9efe9;
  --paper: #fbfcf9;
  --ink: #16241f;
  --muted: #5d6f67;
  --line: #cfdad2;
  --accent: #1f6f5c;
  --accent-ink: #ffffff;
  --danger: #a3361f;
  --notice-bg: #fbe9e3;
  --radius: 10px;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #101a17;
    --paper: #17241f;
    --ink: #e6efe9;
    --muted: #93a69c;
    --line: #2a3d36;
    --accent: #4fc0a2;
    --accent-ink: #0b1612;
    --danger: #ff9b84;
    --notice-bg: #3a1f19;
  }
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: 'Public Sans', system-ui, sans-serif;
  line-height: 1.5;
}
.shell { max-width: 640px; margin: 0 auto; padding: 56px 20px 80px; }
.masthead { display: flex; align-items: baseline; justify-content: space-between; margin-bottom: 28px; }
h1 {
  font-family: 'Bricolage Grotesque', system-ui, sans-serif;
  font-weight: 800; font-size: clamp(2.4rem, 8vw, 3.6rem);
  letter-spacing: -0.03em; line-height: 1; margin: 0;
}
.count { margin: 0; color: var(--muted); }
.count strong { color: var(--ink); font-size: 1.25rem; }

.task-form { display: flex; gap: 10px; margin-bottom: 18px; }
.task-form input {
  flex: 1; padding: 14px 16px; font: inherit; color: var(--ink);
  background: var(--paper); border: 1px solid var(--line); border-radius: var(--radius);
}
button {
  font: inherit; font-weight: 600; cursor: pointer; padding: 0 20px;
  background: var(--accent); color: var(--accent-ink);
  border: 0; border-radius: var(--radius);
}
button:disabled { opacity: .45; cursor: not-allowed; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }

.filters { display: flex; gap: 8px; margin: 22px 0 14px; }
.chip {
  padding: 6px 14px; background: transparent; color: var(--muted);
  border: 1px solid var(--line); border-radius: 999px; font-weight: 500;
}
.chip.active { background: var(--ink); color: var(--bg); border-color: var(--ink); }

.task-list { list-style: none; margin: 0; padding: 0; background: var(--paper);
  border: 1px solid var(--line); border-radius: var(--radius); }
.task { display: flex; align-items: center; justify-content: space-between; gap: 12px;
  padding: 14px 16px; border-bottom: 1px solid var(--line); }
.task:last-child { border-bottom: 0; }
.task label { display: flex; align-items: center; gap: 12px; flex: 1; cursor: pointer; min-width: 0; }
.task input[type='checkbox'] { width: 20px; height: 20px; accent-color: var(--accent); flex-shrink: 0; }
.task-title { overflow-wrap: anywhere; }
.task.done .task-title { color: var(--muted); text-decoration: line-through; }

button.ghost { background: transparent; color: var(--muted); padding: 6px 10px; font-weight: 500; }
button.ghost:hover { color: var(--danger); }

.notice { display: flex; justify-content: space-between; align-items: center; gap: 12px;
  background: var(--notice-bg); color: var(--danger);
  padding: 12px 16px; border-radius: var(--radius); }
.empty { text-align: center; color: var(--muted); padding: 40px 0; }
.visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); }

@media (max-width: 480px) { .task-form { flex-direction: column; } .task-form button { padding: 14px; } }
@media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
```

### Run it

```powershell
cd myapp-frontend
copy .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173`. With `VITE_USE_MOCK=true` you have a working app with no backend. Add a task, tick it, refresh the page: it is still there (stored in your browser).

> **Important Vite rule:** variables starting with `VITE_` are **baked into the JavaScript at build time** and are visible to anyone who opens the site. Never put secrets in them. After editing `.env`, restart `npm run dev`.

If `npm run dev` fails with *"An Application Control policy has blocked this file"*, jump to [Error 1](#error-1-application-control-policy-has-blocked-rollupwin32-x64-msvcnode).

---

## Part 4: Build the Node.js + Express + PostgreSQL backend

### Project structure

```
myapp-backend/
├── deploy/
│   └── myapp-backend.service   # systemd unit for the VMs
├── src/
│   ├── middleware/errors.js
│   ├── routes/tasks.js
│   ├── app.js                  # Express app (CORS, helmet, routes)
│   ├── config.js               # reads environment variables
│   ├── db.js                   # PostgreSQL pool + auto-create table
│   └── server.js               # starts the server, graceful shutdown
├── test/api.test.js
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml          # Postgres + API (local development)
├── docker-compose.db.yml       # Postgres only (for the DB VM)
├── ecosystem.config.cjs        # optional PM2 config
└── package.json
```

### Design choices worth knowing

* **Two health endpoints.** `/health` only says "the process is alive". The load balancer uses this one. `/health/db` also checks PostgreSQL. If the load balancer probed the database, a short database hiccup would mark *every* backend VM unhealthy at once and take the whole API offline.
* **Input validation** on every route; errors always return `{ message }` so the frontend can display them.
* **The table creates itself** on first start (`CREATE TABLE IF NOT EXISTS`), and the app retries the database connection for about a minute, so start order does not matter.
* **Graceful shutdown** on `SIGTERM`, so Docker, PM2 and systemd can stop it cleanly.
* **CORS is an allow-list** set with `CORS_ORIGIN`.

### Files

**`package.json`**

```json
{
  "name": "myapp-backend",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "main": "src/server.js",
  "engines": { "node": ">=22" },
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test test/api.test.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.21.2",
    "helmet": "^8.0.0",
    "pg": "^8.13.1"
  }
}
```

**`src/config.js`**

```javascript
import 'dotenv/config';

const hasDb = Boolean(process.env.DATABASE_URL || process.env.PGHOST);
if (!hasDb) {
  console.error('FATAL: set DATABASE_URL (or PGHOST/PGUSER/PGPASSWORD/PGDATABASE) in .env.');
  process.exit(1);
}

export const config = {
  env: process.env.NODE_ENV || 'development',
  port: Number(process.env.PORT) || 3000,
  host: process.env.HOST || '0.0.0.0',
  // Comma separated list. Empty or "*" = allow every origin (testing only).
  corsOrigins: (process.env.CORS_ORIGIN || '*')
    .split(',')
    .map((s) => s.trim().replace(/\/$/, ''))
    .filter(Boolean),
  dbSsl: process.env.DATABASE_SSL === 'true',
};
```

**`src/db.js`**

```javascript
import pg from 'pg';
import { config } from './config.js';

const { Pool } = pg;

// Uses DATABASE_URL if set, otherwise the PGHOST/PGUSER/... environment variables.
export const pool = new Pool({
  connectionString: process.env.DATABASE_URL || undefined,
  ssl: config.dbSsl ? { rejectUnauthorized: false } : false,
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});

pool.on('error', (err) => console.error('Postgres pool error:', err.message));

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

// Creates the table on first start. Retries if the database is still starting.
export async function initDb({ retries = 20, delayMs = 3000 } = {}) {
  for (let attempt = 1; attempt <= retries; attempt++) {
    try {
      await pool.query(`
        CREATE TABLE IF NOT EXISTS tasks (
          id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
          title      VARCHAR(120) NOT NULL,
          done       BOOLEAN      NOT NULL DEFAULT FALSE,
          created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
        );
      `);
      console.log('Database ready.');
      return;
    } catch (err) {
      console.error(`DB connect fail (${attempt}/${retries}): ${err.message}`);
      if (attempt === retries) throw err;
      await sleep(delayMs);
    }
  }
}
```

**`src/middleware/errors.js`**

```javascript
export class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

export const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

export function notFound(req, res) {
  res.status(404).json({ message: `Route not found: ${req.method} ${req.originalUrl}` });
}

// The frontend expects errors in the shape { message }.
// eslint-disable-next-line no-unused-vars
export function errorHandler(err, req, res, next) {
  if (err instanceof HttpError) {
    return res.status(err.status).json({ message: err.message });
  }
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ message: 'Request body is not valid JSON.' });
  }
  if (err.type === 'entity.too.large') {
    return res.status(413).json({ message: 'Request body is too large.' });
  }
  console.error(err);
  res.status(500).json({ message: 'Something went wrong on the server. Please try again.' });
}
```

**`src/routes/tasks.js`**

```javascript
import { Router } from 'express';
import { pool } from '../db.js';
import { HttpError, asyncHandler } from '../middleware/errors.js';

const router = Router();

const UUID_RE = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
const COLUMNS = `id, title, done, created_at AS "createdAt"`;

function parseTitle(value) {
  if (typeof value !== 'string') throw new HttpError(400, 'title must be a string.');
  const title = value.trim();
  if (!title) throw new HttpError(400, 'title cannot be empty.');
  if (title.length > 120) throw new HttpError(400, 'title cannot be longer than 120 characters.');
  return title;
}

function checkId(id) {
  if (!UUID_RE.test(id)) throw new HttpError(400, 'id is not valid.');
}

// GET /api/tasks
router.get('/', asyncHandler(async (req, res) => {
  const { rows } = await pool.query(`SELECT ${COLUMNS} FROM tasks ORDER BY created_at DESC`);
  res.json(rows);
}));

// POST /api/tasks   { title }
router.post('/', asyncHandler(async (req, res) => {
  const title = parseTitle(req.body?.title);
  const { rows } = await pool.query(
    `INSERT INTO tasks (title) VALUES ($1) RETURNING ${COLUMNS}`,
    [title]
  );
  res.status(201).json(rows[0]);
}));

// PATCH /api/tasks/:id   { done } or { title }
router.patch('/:id', asyncHandler(async (req, res) => {
  checkId(req.params.id);
  const body = req.body ?? {};
  const hasTitle = body.title !== undefined;
  const hasDone = body.done !== undefined;
  if (!hasTitle && !hasDone) throw new HttpError(400, 'Send done or title.');

  const title = hasTitle ? parseTitle(body.title) : null;
  if (hasDone && typeof body.done !== 'boolean') {
    throw new HttpError(400, 'done must be true or false.');
  }
  const done = hasDone ? body.done : null;

  const { rows } = await pool.query(
    `UPDATE tasks
        SET title = COALESCE($1, title),
            done  = COALESCE($2, done)
      WHERE id = $3
      RETURNING ${COLUMNS}`,
    [title, done, req.params.id]
  );
  if (rows.length === 0) throw new HttpError(404, 'Task not found.');
  res.json(rows[0]);
}));

// DELETE /api/tasks/:id
router.delete('/:id', asyncHandler(async (req, res) => {
  checkId(req.params.id);
  const { rowCount } = await pool.query('DELETE FROM tasks WHERE id = $1', [req.params.id]);
  if (rowCount === 0) throw new HttpError(404, 'Task not found.');
  res.status(204).end();
}));

export default router;
```

**`src/app.js`**

```javascript
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import { config } from './config.js';
import { pool } from './db.js';
import tasksRouter from './routes/tasks.js';
import { notFound, errorHandler, asyncHandler } from './middleware/errors.js';

const app = express();

app.disable('x-powered-by');
app.set('trust proxy', true); // Needed when running behind a load balancer / Nginx

app.use(helmet());

const allowAll = config.corsOrigins.includes('*');
app.use(cors({
  origin: allowAll ? true : config.corsOrigins,
  methods: ['GET', 'POST', 'PATCH', 'DELETE', 'OPTIONS'],
}));

app.use(express.json({ limit: '100kb' }));

// Load balancer health probe: only checks that the app is alive (no DB check).
app.get('/health', (req, res) => res.status(200).json({ status: 'ok' }));

// Deep check: also verifies the database connection.
app.get('/health/db', asyncHandler(async (req, res) => {
  try {
    await pool.query('SELECT 1');
    res.status(200).json({ status: 'ok', db: 'up' });
  } catch {
    res.status(503).json({ status: 'error', db: 'down' });
  }
}));

app.use('/api/tasks', tasksRouter);

app.use(notFound);
app.use(errorHandler);

export default app;
```

**`src/server.js`**

```javascript
import app from './app.js';
import { config } from './config.js';
import { initDb, pool } from './db.js';

await initDb();

const server = app.listen(config.port, config.host, () => {
  console.log(`API running at http://${config.host}:${config.port} (${config.env})`);
  console.log(`CORS origins: ${config.corsOrigins.join(', ')}`);
});

// Graceful shutdown on PM2 / Docker / systemd stop
async function shutdown(signal) {
  console.log(`${signal} received, shutting down...`);
  server.close(async () => {
    await pool.end().catch(() => {});
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 10_000).unref();
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

**`Dockerfile`**

```dockerfile
FROM node:22-alpine

ENV NODE_ENV=production
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY src ./src

# run as the unprivileged "node" user instead of root
USER node

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||3000)+'/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "src/server.js"]
```

**`.dockerignore`**

```text
node_modules
npm-debug.log
.env
.git
.gitignore
test
*.md
```

**`.gitignore`**

```text
node_modules
.env
*.log
```

**`docker-compose.yml`** (Postgres + API, for your PC)

```yaml
# Whole stack (Postgres + API) locally with one command:
#   docker compose up -d --build
services:
  db:
    image: postgres:16-alpine
    container_name: myapp-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "127.0.0.1:${DB_PORT:-5432}:5432"   # reachable from this PC only
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build: .
    container_name: myapp-api
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      NODE_ENV: production
      PORT: 3000
      PGHOST: db
      PGPORT: 5432
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
      PGDATABASE: ${POSTGRES_DB}
      CORS_ORIGIN: ${CORS_ORIGIN:-*}
    ports:
      - "${PORT:-3000}:3000"

volumes:
  pgdata:
```

**`docker-compose.db.yml`** (Postgres only, for the database VM)

```yaml
# Postgres only (for the separate DB VM). Backend VMs connect to it.
#   docker compose -f docker-compose.db.yml up -d
services:
  db:
    image: postgres:16-alpine
    container_name: myapp-db
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "5432:5432"   # Never expose this to the internet; backend VMs reach it over the private VNet
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 10

volumes:
  pgdata:
```

**`.env.example`** (copy to `.env`)

```bash
# ---- Server ----
PORT=3000
NODE_ENV=development

# Frontend URL(s), comma separated, no trailing slash.
# Local testing:  http://localhost:5173
# Production:     https://<your-app>.azurestaticapps.net
CORS_ORIGIN=http://localhost:5173

# ---- Postgres (docker compose uses these to create the database) ----
# Use letters and numbers only in the password (special characters break URLs).
POSTGRES_USER=appuser
POSTGRES_PASSWORD=ChangeMe123
POSTGRES_DB=appdb
DB_PORT=5432

# ---- How the backend connects (when NOT using the full docker compose stack) ----
# Node on your PC, Postgres on localhost:
DATABASE_URL=postgresql://appuser:ChangeMe123@localhost:5432/appdb
# Separate DB VM:
# DATABASE_URL=postgresql://appuser:ChangeMe123@<DB_VM_PRIVATE_IP>:5432/appdb
# Azure Database for PostgreSQL requires SSL:
# DATABASE_SSL=true
```

**`ecosystem.config.cjs`** (optional: only if you prefer PM2 over systemd)

```javascript
// On a VM: pm2 start ecosystem.config.cjs && pm2 save
module.exports = {
  apps: [
    {
      name: 'backend',
      script: 'src/server.js',
      instances: 1,
      autorestart: true,
      max_memory_restart: '300M',
      env: { NODE_ENV: 'production' },
    },
  ],
};
```

**`deploy/myapp-backend.service`** (systemd unit used on the VMs in Part 9)

```ini
[Unit]
Description=MyApp Backend (Node.js API)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp-backend
# .env is loaded by the app itself (dotenv) from WorkingDirectory
Environment=NODE_ENV=production
ExecStart=/usr/bin/node src/server.js
Restart=always
RestartSec=5
# basic hardening
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

**`test/api.test.js`** (automated tests of the whole API, run with `npm test`)

```javascript
// Run with the server + DB already running:  npm test
// Other target: BASE_URL=http://VM_IP:3000 npm test
import test from 'node:test';
import assert from 'node:assert/strict';

const BASE = process.env.BASE_URL || 'http://localhost:3000';
const json = (method, path, body) =>
  fetch(`${BASE}${path}`, {
    method,
    headers: { 'Content-Type': 'application/json' },
    body: body === undefined ? undefined : JSON.stringify(body),
  });

test('GET /health', async () => {
  const res = await fetch(`${BASE}/health`);
  assert.equal(res.status, 200);
});

test('GET /health/db', async () => {
  const res = await fetch(`${BASE}/health/db`);
  assert.equal(res.status, 200);
});

test('tasks CRUD (frontend contract)', async () => {
  // create
  let res = await json('POST', '/api/tasks', { title: '  Test task  ' });
  assert.equal(res.status, 201);
  const task = await res.json();
  assert.equal(task.title, 'Test task');
  assert.equal(task.done, false);
  assert.ok(task.id && task.createdAt);

  // list
  res = await json('GET', '/api/tasks');
  const list = await res.json();
  assert.ok(Array.isArray(list));
  assert.ok(list.some((t) => t.id === task.id));

  // toggle done
  res = await json('PATCH', `/api/tasks/${task.id}`, { done: true });
  assert.equal(res.status, 200);
  assert.equal((await res.json()).done, true);

  // rename
  res = await json('PATCH', `/api/tasks/${task.id}`, { title: 'Renamed' });
  const renamed = await res.json();
  assert.equal(renamed.title, 'Renamed');
  assert.equal(renamed.done, true);

  // delete
  res = await json('DELETE', `/api/tasks/${task.id}`);
  assert.equal(res.status, 204);
  res = await json('DELETE', `/api/tasks/${task.id}`);
  assert.equal(res.status, 404);
});

test('validation errors use { message }', async () => {
  let res = await json('POST', '/api/tasks', { title: '   ' });
  assert.equal(res.status, 400);
  assert.ok((await res.json()).message);

  res = await json('POST', '/api/tasks', { title: 'x'.repeat(121) });
  assert.equal(res.status, 400);

  res = await json('PATCH', '/api/tasks/not-a-uuid', { done: true });
  assert.equal(res.status, 400);

  res = await json('PATCH', '/api/tasks/00000000-0000-4000-8000-000000000000', { done: true });
  assert.equal(res.status, 404);

  res = await fetch(`${BASE}/api/tasks`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: '{bad json',
  });
  assert.equal(res.status, 400);

  res = await fetch(`${BASE}/nope`);
  assert.equal(res.status, 404);
});
```

---

## Part 5: Run everything locally with Docker

```powershell
cd myapp-backend
copy .env.example .env
docker compose up -d --build
```

You should see `myapp-db ... Healthy` and `myapp-api ... Started`.

### Test the API

```powershell
curl.exe http://localhost:3000/health
curl.exe http://localhost:3000/health/db
```

Expected:

```
{"status":"ok"}
{"status":"ok","db":"up"}
```

> **Windows PowerShell gotcha:** plain `curl` is an alias for `Invoke-WebRequest` and shows a scary "Security Warning" prompt. Type **`curl.exe`** (with `.exe`) or use `Invoke-RestMethod`.

Create and list a task. In PowerShell the easiest way is `Invoke-RestMethod`:

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:3000/api/tasks -ContentType "application/json" -Body '{"title":"first task"}'
Invoke-RestMethod http://localhost:3000/api/tasks
```

On Linux/macOS (or Git Bash) plain curl works:

```bash
curl -X POST http://localhost:3000/api/tasks -H "Content-Type: application/json" -d '{"title":"first task"}'
curl http://localhost:3000/api/tasks
```

(For `curl.exe` on PowerShell see [Error 5](#error-5-powershell-curl-says-body-is-not-valid-json).)

### Run the automated tests

With the stack running:

```powershell
npm install
npm test
```

All four test groups (health, DB health, full create/read/update/delete cycle, validation errors) should pass.

### Useful Docker commands

```powershell
docker compose logs -f api      # follow API logs
docker compose ps               # container status
docker compose down             # stop (data is kept in the volume)
docker compose down -v          # stop AND delete the database data
```

### Alternative: Node on your PC, only Postgres in Docker

```powershell
docker compose -f docker-compose.db.yml up -d
npm install
npm run dev          # restarts automatically when you edit code
```

---

## Part 6: Connect frontend and backend locally

In `myapp-frontend/.env`:

```
VITE_USE_MOCK=false
VITE_API_URL=http://localhost:3000
```

Restart the dev server (`Ctrl + C`, then `npm run dev`) and open `http://localhost:5173`. Add a task and refresh: it now comes back from **PostgreSQL**, not from the browser.

The backend `.env` must allow the frontend's origin: `CORS_ORIGIN=http://localhost:5173`. If Vite picked another port, put that port there and restart the backend (`docker compose up -d --build`).

---

## Part 7: Push both projects to GitHub

Before pushing, confirm secrets are ignored:

```powershell
git init
git add .
git ls-files | findstr /i ".env"
```

You should see only `.env.example`, **never** `.env`.

```powershell
git commit -m "first commit"
gh repo create myapp-frontend --private --source=. --remote=origin --push
```

Repeat inside `myapp-backend` with `gh repo create myapp-backend ...`. Open the repo in the browser to verify:

```powershell
gh repo view --web
```

---

## Part 8: Deploy the frontend to Azure Static Web Apps

### 8.1 Create the resource

1. Azure Portal → **Create a resource** → **Static Web App** → **Create**.
2. Choose your **Subscription** and **Resource Group** (create `myapp-rg`).
3. Name it, plan type **Free**, pick the nearest region.
4. **Deployment details**: **GitHub** → sign in → select organization, **repository** (`myapp-frontend`) and **branch**.
5. **Build Presets**: pick **React**, then **change Output location to `dist`** (the React preset defaults to `build`, which is for Create React App, not Vite).
   * App location: `/`
   * Api location: leave empty
   * Output location: `dist`
6. **Review + create** → **Create**.

Azure adds a GitHub Actions workflow to your repo and runs the first build. Bring it to your PC:

```powershell
git pull
```

The file is `.github/workflows/azure-static-web-apps-<name>.yml`. Your site URL looks like `https://<random-name>.<n>.azurestaticapps.net`.

### 8.2 Tell the build which API to use (very important)

`.env` is in `.gitignore`, so it is **not** in GitHub, and GitHub Actions never sees it. If you do nothing, the build has no `VITE_API_URL`, the app calls `/api/tasks` on its own domain, gets the website's HTML back, and fails with `JSON.parse: unexpected character at line 1 column 1` (see [Error 7](#error-7-the-azure-site-shows-jsonparse-unexpected-character-at-line-1-column-1)).

Add an `env:` block to the **Build And Deploy** step. It must sit at the same indentation as `with:`. Until the backend is live, use mock mode:

```yaml
name: Azure Static Web Apps CI/CD

on:
  push:
    branches:
      - master
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches:
      - master

jobs:
  build_and_deploy_job:
    if: github.event_name == 'push' || (github.event_name == 'pull_request' && github.event.action != 'closed')
    runs-on: ubuntu-latest
    name: Build and Deploy Job
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: true
          lfs: false
      - name: Build And Deploy
        id: builddeploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_<YOUR_APP_NAME> }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "/"
          api_location: ""
          output_location: "dist"
        env:
          VITE_USE_MOCK: "true"
          VITE_API_URL: ""

  close_pull_request_job:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    name: Close Pull Request Job
    steps:
      - name: Close Pull Request
        id: closepullrequest
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_<YOUR_APP_NAME> }}
          action: "close"
```

Replace `<YOUR_APP_NAME>` with the exact secret name Azure generated in your file (keep what is already there).

Commit and push:

```powershell
git add .
git commit -m "set build env"
git push
```

Open **GitHub → Actions**. A new run appears (yellow = running, green tick = done, about 1 to 2 minutes). Then press `Ctrl + F5` on your site.

> **Verify the push really happened.** `git commit` only saves locally. Run `git log --oneline -3`: if `origin/master` is *behind* `HEAD`, you forgot `git push`, and no new workflow will start.

Later, when the backend is live, change the same block to the real values (Part 12):

```yaml
        env:
          VITE_USE_MOCK: "false"
          VITE_API_URL: "https://<your-https-backend-url>"
```

Prefer not to hard-code it? Create a **repository variable** (GitHub → Settings → Secrets and variables → Actions → **Variables**) named `VITE_API_URL` and use `VITE_API_URL: ${{ vars.VITE_API_URL }}`.

---

## Part 9: Create the database VM and backend VM

<!-- TODO (author): run Parts 9-12 once on your own subscription and adjust any portal wording before publishing. -->

### 9.1 Network layout

Create both VMs in the **same resource group and the same Virtual Network / subnet**. Inside one VNet, Azure's default NSG rule `AllowVnetInBound` already lets the VMs talk to each other on every port, so port 5432 never needs to be opened to the internet.

### 9.2 Create the DB VM

Azure Portal → **Virtual machines** → **Create** → **Azure virtual machine**:

| Setting | Value |
|---|---|
| Resource group | `myapp-rg` |
| Name | `db-vm` |
| Image | Ubuntu Server 24.04 LTS (22.04 LTS also works) |
| Size | `B1ms` or `B2s` (testing) |
| Authentication | SSH public key (recommended), username `azureuser` |
| Inbound ports | **SSH (22) only** |
| Virtual network | create a new one (e.g. `myapp-vnet`) |

After it is created:

1. **Give the DB VM a static private IP** (otherwise it can change and break all backends): VM → **Networking** → click the network interface → **IP configurations** → `ipconfig1` → **Assignment: Static** → Save. Note the private IP (for example `10.0.0.4`).
2. In **Networking**, restrict the SSH rule's source to **your own public IP** instead of "Any".

Connect and install Docker:

```bash
ssh azureuser@<DB_VM_PUBLIC_IP>

sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
exit        # log out, then SSH in again so the group change applies
```

Get the compose file onto the VM. If your backend repo is **private**, `git clone` asks for a username and a **Personal Access Token** as the password (GitHub → Settings → Developer settings → Personal access tokens, read-only *Contents* permission is enough). Or simply copy the two files from your PC:

```powershell
scp docker-compose.db.yml .env azureuser@<DB_VM_PUBLIC_IP>:~/
```

Start PostgreSQL (use a **strong password with letters and numbers only** in `.env`):

```bash
docker compose -f docker-compose.db.yml up -d
docker ps
docker exec -it myapp-db psql -U appuser -d appdb -c "select version();"
```

`restart: always` plus the named volume means the database survives reboots and container re-creation.

### 9.3 Create the backend VM

Same wizard, with:

| Setting | Value |
|---|---|
| Name | `backend-vm-1` |
| Image / size | same as above |
| Virtual network / subnet | **the same ones as `db-vm`** |
| Inbound ports | SSH (22) |

Afterwards, **Networking → Add inbound port rule**: destination port **3000**, protocol **TCP**, name `Allow-3000` (for testing you can use source *Any*; Part 12 tightens it).

### 9.4 Install Node.js and the backend (the right way for an image)

```bash
ssh azureuser@<BACKEND_VM_PUBLIC_IP>

sudo apt update && sudo apt upgrade -y
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs git
node -v     # v22.x
```

Create a dedicated service user and put the app in **`/opt`**:

```bash
sudo useradd --system --home /nonexistent --shell /usr/sbin/nologin myapp
sudo git clone https://github.com/<your-user>/myapp-backend.git /opt/myapp-backend
cd /opt/myapp-backend
sudo npm ci --omit=dev
sudo cp .env.example .env
sudo nano .env
```

Set these values in `.env`:

```
NODE_ENV=production
PORT=3000
CORS_ORIGIN=https://<your-static-web-app>.azurestaticapps.net
DATABASE_URL=postgresql://appuser:<your-password>@<DB_VM_PRIVATE_IP>:5432/appdb
```

Lock down permissions:

```bash
sudo chown -R myapp:myapp /opt/myapp-backend
sudo chmod 600 /opt/myapp-backend/.env
```

Install and start the systemd service (it restarts the app after crashes and starts it at boot):

```bash
sudo cp /opt/myapp-backend/deploy/myapp-backend.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now myapp-backend
sudo systemctl status myapp-backend --no-pager
```

Check it:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/health/db      # {"status":"ok","db":"up"}
journalctl -u myapp-backend -f            # live logs (Ctrl + C to leave)
```

From your PC: `http://<BACKEND_VM_PUBLIC_IP>:3000/health`.

> **Why systemd instead of PM2?** PM2 is great, but its startup script is tied to a login user. After `waagent -deprovision+user` that user is deleted. A dedicated system user plus a systemd unit has no such dependency. (PM2 still works if you prefer it; use `ecosystem.config.cjs`.)

---

## Part 10: Create a VM image

An image lets you create identical backend VMs in minutes.

### 10.1 Generalize the VM

On the backend VM:

```bash
sudo systemctl stop myapp-backend
sudo waagent -deprovision+user -force
```

What this does: removes SSH host keys, machine-specific data, the root password, **and the last provisioned user (`azureuser`) with its entire home directory**. That is why the app lives in `/opt/myapp-backend` and runs as `myapp`: both survive.

> **Warning:** `-deprovision+user` cannot be undone, and after capturing a *generalized* image you can no longer restart that VM. Do not run it on a VM you still need. If you want to keep the original, take a snapshot or clone it first.

Close the SSH session.

### 10.2 Capture the image

1. Azure Portal → open `backend-vm-1` → **Stop** (wait until the status is *Stopped (deallocated)*).
2. Click **Capture** → **Image**.
3. **Share image to Azure Compute Gallery**: *Yes, share it to a gallery as a VM image version*.
4. Create a **target gallery** (e.g. `myappGallery`) and a **VM image definition** (name `myapp-backend-image`, publisher/offer/SKU any short names, OS state **Generalized**, same VM generation as your VM).
5. Version number: `1.0.0`.
6. Optionally tick **Automatically delete this VM after creating the image**.
7. **Review + create**.

### 10.3 Create VMs from the image

Compute Gallery → your gallery → the image definition → version `1.0.0` → **Create VM**.

* Choose the **same resource group, VNet and subnet**.
* Because the old admin user was removed, you must **enter a new username and SSH key (or password)** in the wizard.
* Do not expose extra ports; SSH (22) is enough.
* If your region supports it, place the VMs in **different Availability Zones** (zone 1, zone 2) so one zone outage does not take everything down.

Create at least two VMs (`backend-vm-2`, `backend-vm-3`). Each boots with the service enabled, so after about a minute `http://<VM_IP>:3000/health` answers.

> **Changing configuration later** (for example a new `CORS_ORIGIN`): SSH in, edit `/opt/myapp-backend/.env`, run `sudo systemctl restart myapp-backend` on each VM. For code updates: `cd /opt/myapp-backend && sudo git pull && sudo npm ci --omit=dev && sudo chown -R myapp:myapp . && sudo systemctl restart myapp-backend`. For lasting changes, build a new image version (`1.0.1`).

---

## Part 11: Add multiple VMs and a load balancer

1. Azure Portal → **Load balancers** → **Create**:
   * SKU: **Standard**, Type: **Public**, Tier: **Regional**
   * Frontend IP configuration: **Add** → create a new **Standard, Static** public IP
2. **Backend pool**: create `backend-pool`, associate it with your **Virtual network**, then add all backend VMs (by NIC).
3. **Health probe**:
   * Protocol: **HTTP**, Port: **3000**, Path: **`/health`**
   * Interval: **5** seconds
4. **Load balancing rule**:
   * Frontend port **80** → Backend port **3000**, Protocol TCP
   * Backend pool `backend-pool`, Health probe from step 3
   * Session persistence: **None**
5. **NSG**: every backend VM's network security group must **allow inbound TCP 3000** (a Standard load balancer is closed to inbound traffic until an NSG allows it). Azure's health probes come from `168.63.129.16`, which the default `AllowAzureLoadBalancerInBound` rule already permits.
6. **Review + create**.

Test (replace with your load balancer's public IP):

```bash
curl http://<LB_PUBLIC_IP>/health
curl http://<LB_PUBLIC_IP>/api/tasks
```

**Test failover:** SSH into one VM and run `sudo systemctl stop myapp-backend`. After the probe notices (a few probe intervals), the load balancer stops sending traffic there and requests keep succeeding via the other VMs. Start it again with `sudo systemctl start myapp-backend`. You can also watch **Load balancer → Metrics → Health probe status**.

---

## Part 12: Add HTTPS and connect the frontend to the live backend

### The problem: Mixed Content

Your Static Web App is served over **HTTPS**. Azure Load Balancer only forwards raw TCP/HTTP. A browser **blocks** an HTTPS page from calling an `http://` API ("Mixed Content"). So the API needs a trusted HTTPS address.

### Your options

| Option | Needs a domain? | Notes |
|---|---|---|
| **Azure Front Door (Standard)** in front of the load balancer | No (you get `*.azurefd.net` with HTTPS) | Easiest. Has a monthly base cost; check current Azure pricing |
| **Azure Application Gateway v2** | Yes + a TLS certificate | Replaces the load balancer for HTTP(S) traffic |
| **Nginx + Let's Encrypt** on a single VM | Yes | Works for one VM, not directly for a load-balanced set |

### Front Door walkthrough

1. Azure Portal → **Front Door and CDN profiles** → **Create** → **Azure Front Door** → **Quick create**.
2. Tier: **Standard**. Choose the resource group, name the profile, name the **endpoint** (e.g. `myapp-api`).
3. **Origin type: Public IP address** → select your load balancer's public IP.
4. **Caching: disabled** (this is an API, you do not want responses cached).
5. **Create**. Wait for the deployment to finish. Global propagation can take several minutes.
6. Open the Front Door profile → **Origin groups** → your origin → make sure the origin uses **HTTP port 80**. Then **Routes** → your route: *Accepted protocols* **HTTP and HTTPS**, **Redirect all traffic to use HTTPS** enabled, *Forwarding protocol* **HTTP only** (the load balancer speaks HTTP).
7. Test: `https://<your-endpoint>.z01.azurefd.net/health` should return `{"status":"ok"}`.

**Lock the backend down.** Replace the NSG rule that allowed TCP 3000 from *Any* with one whose **source is the service tag `AzureFrontDoor.Backend`**. Anyone talking straight to the load balancer IP is then blocked. For stronger protection also validate the `X-Azure-FDID` header in your app.

### Connect everything

**1. Backend CORS.** On every backend VM, set the exact frontend origin (scheme + host only, **no trailing slash, no path**) and restart:

```
CORS_ORIGIN=https://<your-static-web-app>.azurestaticapps.net
```

```bash
sudo systemctl restart myapp-backend
```

**2. Frontend build variables.** Edit the workflow (Part 8.2):

```yaml
        env:
          VITE_USE_MOCK: "false"
          VITE_API_URL: "https://<your-endpoint>.z01.azurefd.net"
```

```powershell
git add .
git commit -m "use live backend"
git push
```

After the GitHub Action turns green, hard-refresh the site. Add a task, refresh the page, check it persists. You can confirm it in the database:

```bash
docker exec -it myapp-db psql -U appuser -d appdb -c "select * from tasks;"
```

You now have a frontend on Static Web Apps, a load-balanced backend on identical VMs, and one PostgreSQL database.

---

## Part 13: Troubleshooting: errors and solutions

Errors 1 to 10 are real errors I hit while building this project, in the order they happened. Errors 11 to 19 are the most likely problems on the VM, database and load balancer parts, with their fixes.

### Error 1: `Application Control policy has blocked rollup.win32-x64-msvc.node`

```
Error: An Application Control policy has blocked this file.
...\node_modules\@rollup\rollup-win32-x64-msvc\rollup.win32-x64-msvc.node
code: 'ERR_DLOPEN_FAILED'
```

**Cause:** Windows (Smart App Control, WDAC or AppLocker) blocks the unsigned native Rollup binary that Vite uses. It is not a bug in your code, and the drive (C: or D:) does not matter.

**Fix A (works without admin rights):** replace Rollup with its WebAssembly build. Add this to `package.json`, at the top level next to `devDependencies`:

```json
  "overrides": {
    "rollup": "npm:@rollup/wasm-node"
  }
```

Then reinstall from scratch and verify the native file is gone:

```powershell
Remove-Item -Recurse -Force node_modules, package-lock.json
npm install
Test-Path node_modules\@rollup\rollup-win32-x64-msvc     # must print False
npm run dev
```

Gotchas: use the top-level `"rollup"` key (not nested under `vite`), and you must delete `node_modules` and the lock file, otherwise the old binary stays installed.

**Fix B:** develop in WSL2 or GitHub Codespaces (Linux has no such policy).

**Fix C:** on a personal PC, turn off Smart App Control (Windows Security → App & browser control → Smart App Control settings). It cannot be turned back on without resetting Windows.

Deployment is not affected: GitHub Actions builds on Linux. (The override is harmless there.)

### Error 2: `npm warn install-scripts ... esbuild` and "2 vulnerabilities"

**Cause:** an informational warning about esbuild's install script, and an `npm audit` report for the Vite 5 dev server.

**Fix:** ignore both for this project if `npm run dev` works. Do **not** run `npm audit fix --force`, it can upgrade packages across major versions and break the build.

### Error 3: `gh : The term 'gh' is not recognized`

**Cause:** GitHub CLI is not installed, or the current terminal started before it was installed so its `PATH` is stale.

**Fix:**

```powershell
winget install --id GitHub.cli
```

Then **close and reopen the terminal** (for VS Code's built-in terminal, quit VS Code completely). Check `gh --version`. If it is still not found, call it by full path: `& "C:\Program Files\GitHub CLI\gh.exe" --version`. If even that is blocked, use VS Code's **Publish to GitHub** button instead.

### Error 4: PowerShell "Security Warning: Script Execution Risk" when using `curl`

```
Invoke-WebRequest parses the content of the web page. Script code in the web page might be run...
```

**Cause:** in Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`, not the real curl.

**Fix:** use `curl.exe http://localhost:3000/health` (note `.exe`), or `Invoke-RestMethod http://localhost:3000/health`.

### Error 5: PowerShell curl says "Body is not valid JSON"

```
{"message":"Request body is not valid JSON."}
curl: (3) URL rejected: Found a backslash where a forward slash was expected
```

**Cause:** PowerShell does not understand `\"` escaping inside a double-quoted string, so the JSON arrives broken. (The 400 response proves the backend's error handling works.)

**Fix 1 (simplest):**

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:3000/api/tasks -ContentType "application/json" -Body '{"title":"first task"}'
```

**Fix 2:** put the JSON in a file:

```powershell
'{"title":"first task"}' | Out-File -Encoding ascii body.json
curl.exe -X POST http://localhost:3000/api/tasks -H "Content-Type: application/json" -d "@body.json"
Remove-Item body.json
```

### Error 6: I pushed nothing / GitHub Actions does not start / the site did not change

**Symptom:** the Actions tab shows only the first run, and the site behaves like the old code.

**Cause:** `git commit` saves locally; only `git push` uploads. `git log --oneline -3` showed my new commit with `HEAD -> master` but `origin/master` pointing at an older commit.

**Fix:**

```powershell
git status
git log --oneline -3
git push
```

If Git says the remote has newer work: `git pull --rebase`, then `git push`. Also make sure files are saved in VS Code (no white dot on the tab).

### Error 7: The Azure site shows `JSON.parse: unexpected character at line 1 column 1`

**Cause:** the build on GitHub had no `VITE_API_URL` (your `.env` is not in the repo), so the app requested `/api/tasks` from the Static Web App itself, which answered with `index.html`. The browser then tried to parse HTML as JSON. Also, `http://localhost:3000` can never work from Azure: `localhost` is each visitor's own computer.

**Fix:**

1. Add the `env:` block to the workflow (Part 8.2) with `VITE_USE_MOCK: "true"` until a public HTTPS backend exists, then the real URL.
2. Add `"/api/*"` to the `exclude` list in `staticwebapp.config.json` so API paths are never rewritten to the HTML page.
3. Keep the content-type check in `client.js`. It turns this confusing error into *"The backend did not return JSON. Check VITE_API_URL."*

### Error 8: Browser console shows a CORS error

```
Access to fetch at 'http://...' from origin 'https://...' has been blocked by CORS policy
```

**Cause:** the backend's `CORS_ORIGIN` does not contain the exact origin of the page.

**Fix:** set `CORS_ORIGIN` to the page origin: scheme + host (+ port if any), **no trailing slash, no path** (e.g. `https://myapp.azurestaticapps.net`). Several values are comma-separated. Restart the backend (`docker compose up -d --build`, or `sudo systemctl restart myapp-backend`). Locally, if Vite runs on `5174`, use that port.

### Error 9: "Mixed Content" in the browser console

```
Mixed Content: The page at 'https://...' was loaded over HTTPS, but requested an insecure resource 'http://...'
```

**Cause:** HTTPS site calling an HTTP API.

**Fix:** give the API an HTTPS address (Part 12: Front Door, Application Gateway, or Nginx + Let's Encrypt) and put that `https://` URL into `VITE_API_URL`.

### Error 10: Frontend still talks to the old backend after editing `.env`

**Cause:** Vite reads `.env` only at startup/build time.

**Fix:** stop the dev server and run `npm run dev` again. For Azure, change the `env:` in the workflow and push so a new build runs. For Docker, an environment change needs `docker compose up -d --build` (or at least `up -d`).

### Error 11: Load balancer shows backend VMs as unhealthy

**Checklist:**

1. Health probe settings: **HTTP**, port **3000**, path **`/health`** (not `/`; `/` returns 404 and counts as unhealthy).
2. Is the service running? `sudo systemctl status myapp-backend` and `curl localhost:3000/health` on the VM.
3. NSG allows inbound **TCP 3000**.
4. The VM is in the same VNet and is actually added to the backend pool.
5. Logs: `journalctl -u myapp-backend -n 50 --no-pager`.

### Error 12: Backend VM cannot reach the database

Typical log lines: `ECONNREFUSED`, `ETIMEDOUT`, `password authentication failed`.

* Use the DB VM's **private** IP in `DATABASE_URL`, and make it static (Part 9.2).
* Both VMs must be in the same VNet. From the backend VM test the port: `nc -zv <DB_PRIVATE_IP> 5432`.
* On the DB VM: `docker ps` shows `myapp-db` as healthy; `docker logs myapp-db`.
* Username, password and database name must match the `POSTGRES_*` values **used when the volume was first created**. Changing `POSTGRES_PASSWORD` later does nothing for an existing volume; either change the password inside Postgres or run `docker compose down -v` to start fresh (this deletes the data).
* Special characters in the password break `DATABASE_URL`. Use letters and numbers, or URL-encode them.
* The app retries the connection 20 times (3 seconds apart) before exiting, which hides short start-up races.

### Error 13: Docker Compose problems on your PC

* **`port is already allocated` (5432 or 3000):** another Postgres/app is using the port. Stop it, or change `DB_PORT` / `PORT` in `.env`.
* **API container keeps restarting:** `docker compose logs api`. Usually a database or env problem.
* **Docker daemon not running:** start Docker Desktop and wait until it says *running*.

### Error 14: After the image, I cannot SSH into the new VMs with my old user

**Cause:** `waagent -deprovision+user` deleted the old admin user and its keys by design.

**Fix:** when creating a VM from the image, enter a username and SSH key (or password) in the creation wizard. To reset access later: VM → **Reset password** (uses the VM access extension).

### Error 15: My app and `.env` disappeared from the new VMs

**Cause:** they were stored in the deleted user's home directory.

**Fix:** keep everything in `/opt/myapp-backend`, owned by the `myapp` service user, run by systemd (Part 9.4), then deprovision again and capture a new image version.

### Error 16: GitHub Actions: "workflow file is invalid" or the `env:` is ignored

**Cause:** wrong YAML indentation. `env:` must be at the **same level as `with:`**, using spaces (never tabs).

**Fix:** compare with the workflow in Part 8.2. A YAML linter in VS Code (the *YAML* extension) shows the exact line.

### Error 17: Refreshing a page on the Azure site returns 404

**Fix:** ship `public/staticwebapp.config.json` with a `navigationFallback` (Part 3). This app has only one page, but the rule protects you as soon as you add routes.

### Error 18: `git commit`: "Please tell me who you are"

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Error 19: Cannot `git clone` the private backend repo on a VM

**Fix:** use a Personal Access Token as the password when Git prompts (read-only *Contents* permission), or add a read-only **deploy key** to the repo, or make the repo public (it contains no secrets because `.env` is ignored).

---

## Part 14: Security checklist

* `.env` files are in `.gitignore`; run `git ls-files | findstr /i ".env"` before every push.
* Strong, unique database password; PostgreSQL port 5432 **never** exposed to the internet.
* SSH restricted to your own IP (or use Azure Bastion), key-based login.
* `.env` on VMs is `chmod 600`, owned by the service user; the app runs as an unprivileged user (not root).
* HTTPS everywhere users connect; CORS restricted to your frontend's exact origin.
* Remember: `VITE_*` variables are public in the browser bundle. Put no secrets there.
* Keep the OS and Node up to date (`sudo apt update && sudo apt upgrade`), and move to a new Node LTS before the current one reaches end-of-life.
* For production consider **Azure Database for PostgreSQL (Flexible Server)** (set `DATABASE_SSL=true`) and **Azure Key Vault** for secrets.

---

## Part 15: Clean up to avoid surprise bills

Running VMs, Standard public IPs, the load balancer, Front Door and disks all cost money, even when idle. When you are done experimenting:

```bash
az group delete --name myapp-rg --yes --no-wait
```

(or Azure Portal → Resource groups → `myapp-rg` → **Delete resource group**). Also delete the Static Web App's resource group if it is separate, and the Compute Gallery with its image versions. Stopping a VM without **deallocating** it still bills compute; use **Stop** in the portal (it deallocates) rather than shutting down from inside the OS.

---

## Part 16: Command cheat sheet

```powershell
# Git / GitHub
git status
git add . ; git commit -m "message" ; git push
git log --oneline -3
git pull --rebase
gh auth login ; gh auth status
gh repo create <name> --private --source=. --remote=origin --push
gh repo view --web

# Frontend
npm install ; npm run dev ; npm run build

# Backend + Docker (local)
docker compose up -d --build
docker compose logs -f api
docker compose ps
docker compose down        # keep data
docker compose down -v     # delete data
npm test

# PowerShell API checks
curl.exe http://localhost:3000/health
Invoke-RestMethod http://localhost:3000/api/tasks
```

```bash
# On a VM
sudo systemctl status myapp-backend --no-pager
sudo systemctl restart myapp-backend
journalctl -u myapp-backend -f
curl http://localhost:3000/health/db
docker ps
docker exec -it myapp-db psql -U appuser -d appdb
sudo waagent -deprovision+user -force     # only right before capturing an image!
```

---

## Part 17: Publishing kit

*(Not part of the tutorial: copy-paste material for your posts.)*

### Hashnode

* **Title:** Build and Deploy a Full-Stack App on Azure: React, Node.js, PostgreSQL, Docker, VM Image and Load Balancer
* **Subtitle:** Every step, every command, and every error I hit (with fixes)
* **Slug:** `deploy-react-node-postgres-azure-vm-load-balancer`
* **Tags:** `azure`, `react`, `nodejs`, `docker`, `postgresql`, `devops`
* **SEO description:** A complete beginner-friendly guide to deploying a React frontend on Azure Static Web Apps and a Node.js + PostgreSQL backend on load-balanced Azure VMs created from a custom image, with full code and troubleshooting.

### LinkedIn post

> I just deployed a full-stack app on Azure end to end, and wrote down everything, including the mistakes. 🚀
>
> What's in the stack:
> ✅ React (Vite) frontend on Azure Static Web Apps, deployed by GitHub Actions
> ✅ Node.js + Express API with automated tests
> ✅ PostgreSQL in Docker on its own VM
> ✅ A custom VM image → multiple identical backend VMs
> ✅ Azure Load Balancer + HTTPS with Front Door
>
> Lessons that cost me hours (so they don't cost you):
> 1️⃣ Never run Postgres on every backend VM. Use one shared database.
> 2️⃣ `waagent -deprovision+user` deletes the admin user *and its home folder*. Keep your app in `/opt`.
> 3️⃣ Vite bakes `VITE_*` variables in at build time. If your CI build doesn't have them, your site calls itself and breaks with `JSON.parse: unexpected character`.
> 4️⃣ HTTPS sites can't call HTTP APIs (Mixed Content). Plan HTTPS for the backend early.
> 5️⃣ Node 20 is end-of-life since April 2026. Start new projects on Node 22 LTS.
>
> The full guide has every file, command, and a troubleshooting section with 19 common errors and their fixes. Link in the comments 👇
>
> #Azure #DevOps #NodeJS #React #Docker #PostgreSQL #CloudComputing

---

*Found a mistake or have a better approach? Leave a comment. Happy shipping!*
