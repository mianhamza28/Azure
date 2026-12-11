# Deploy a React (Vite) App to Azure Static Web Apps with GitHub: The Complete Step-by-Step Guide

*From an empty folder to a live URL, with every command, every config, and every error I hit (and how to fix it).*

---

## TL;DR

You will:

1. Create a React app with **Vite**
2. Push it to a new **GitHub repository**
3. Create an **Azure Static Web App** that connects to that repo
4. Let **GitHub Actions** build and deploy automatically on every `git push`

Final result: a live `https://<random-name>.azurestaticapps.net` URL, free SSL, and automatic deployments.

---

## Table of Contents

1. [What you will build](#1-what-you-will-build)
2. [Prerequisites](#2-prerequisites)
3. [Step 1: Install the right Node.js version](#step-1-install-the-right-nodejs-version)
4. [Step 2: Create the React app](#step-2-create-the-react-app)
5. [Step 3: Add the app code](#step-3-add-the-app-code)
6. [Step 4: Test the production build locally](#step-4-test-the-production-build-locally)
7. [Step 5: Initialize Git](#step-5-initialize-git)
8. [Step 6: Create the GitHub repo and push](#step-6-create-the-github-repo-and-push)
9. [Step 7: Create the Azure Static Web App](#step-7-create-the-azure-static-web-app)
10. [Step 8: Verify the deployment](#step-8-verify-the-deployment)
11. [Step 9: Sync the workflow file to your machine](#step-9-sync-the-workflow-file-to-your-machine)
12. [Step 10: Update your app (CI/CD in action)](#step-10-update-your-app-cicd-in-action)
13. [Environment variables](#environment-variables-optional-but-important)
14. [Errors and solutions (with the "why")](#errors-and-solutions-with-the-why)
15. [Final checklist](#final-checklist)
16. [Cleanup](#cleanup-delete-what-you-no-longer-need)
17. [Next steps](#next-steps)

---

## 1. What you will build

A small multi-page React app with:

- Two routes (`/` and `/about`) using React Router
- A counter button (to prove the JavaScript is running)
- A config file so that refreshing on `/about` does **not** return a 404
- Automatic build and deployment through GitHub Actions

**How the pieces fit together**

```
Your code  --git push-->  GitHub repo  --GitHub Actions-->  Build (npm run build)
                                                                  |
                                                                  v
                                       Azure Static Web Apps  <-- uploads the dist/ folder
                                                                  |
                                                                  v
                                           https://<name>.azurestaticapps.net
```

Azure does not build your app itself in this setup. **GitHub Actions** builds it and sends the output folder to Azure.

---

## 2. Prerequisites

| Requirement | How to check |
|---|---|
| Node.js (20.19+ or 22.12+ recommended for current Vite versions) | `node -v` |
| npm | `npm -v` |
| Git | `git --version` |
| A GitHub account | github.com |
| An Azure account with an active subscription (a free account works) | portal.azure.com |

> **Working on a Linux VM (for example an Azure VM)?** Everything below works there too. Pay attention to the Node.js version (Step 1) and to the GitHub login steps for machines without a browser (Step 6).

---

## Step 1: Install the right Node.js version

Current Vite versions require a newer Node.js than many servers ship with (Ubuntu images often have Node 18).

Check your version:

```bash
node -v
```

If it is lower than v20, install **nvm** (Node Version Manager) and Node 22:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 22
nvm use 22
node -v
```

You should see `v22.x.x`.

**Optional, for servers that already run other Node apps (PM2, Nginx, etc.):** keep the system's default Node for the old apps and only use Node 22 in the shell where you work on this project:

```bash
nvm alias default system
# when you work on the React project:
nvm use 22
```

> **Why this matters:** if you skip this, you will hit the very first error in the [errors section](#error-1-npm-create-vite-fails-with-code-1-or-cva-command-failed).

---

## Step 2: Create the React app

```bash
mkdir -p ~/projects && cd ~/projects
npm create vite@latest my-react-app -- --template react
```

The wizard may ask a few questions (linter, DevTools, "Install with npm and start now?"). Answer as you like. If it offers to install and start the dev server, you can say **No** (or stop it with `Ctrl + C` afterwards) because we only need the project files.

Then **move into the project folder and confirm you are in the right place before installing anything**:

```bash
cd my-react-app
ls
```

You should see `package.json`, `index.html`, `src`, `public`, `vite.config.js`.

Install dependencies and React Router:

```bash
npm install
npm install react-router-dom
```

> **Important:** always run `npm install` *inside* the project folder. If `cd my-react-app` failed earlier, npm will create a stray `package.json` and `node_modules` in your home folder. See [Error 2](#error-2-stray-package-json-and-node_modules-in-the-home-folder).

---

## Step 3: Add the app code

Replace or create the following files.

### `src/main.jsx`

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App.jsx";
import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

### `src/App.jsx`

```jsx
import { Routes, Route, Link } from "react-router-dom";
import Home from "./pages/Home.jsx";
import About from "./pages/About.jsx";
import "./App.css";

export default function App() {
  return (
    <div className="container">
      <nav className="nav">
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="*" element={<h2>404 - Page not found</h2>} />
      </Routes>
    </div>
  );
}
```

### `src/pages/Home.jsx` (create the `pages` folder first)

```jsx
import { useState } from "react";

export default function Home() {
  const [count, setCount] = useState(0);
  const appName = import.meta.env.VITE_APP_NAME || "My React App";

  return (
    <div>
      <h1>{appName}</h1>
      <p>Deployed on Azure Static Web Apps! 🚀</p>
      <button onClick={() => setCount(count + 1)}>Clicked {count} times</button>
    </div>
  );
}
```

### `src/pages/About.jsx`

```jsx
export default function About() {
  return (
    <div>
      <h1>About</h1>
      <p>This page is rendered by React Router.</p>
    </div>
  );
}
```

### `src/App.css`

```css
.container {
  max-width: 700px;
  margin: 40px auto;
  padding: 0 16px;
  font-family: system-ui, sans-serif;
}

.nav {
  display: flex;
  gap: 16px;
  margin-bottom: 24px;
  padding-bottom: 12px;
  border-bottom: 1px solid #ddd;
}

button {
  padding: 8px 16px;
  cursor: pointer;
}
```

### `src/index.css`

```css
body {
  margin: 0;
}
```

### `public/staticwebapp.config.json` (required for client-side routing)

```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/assets/*", "/*.{png,jpg,gif,svg,ico,css,js}"]
  }
}
```

**What this does:** React Router handles `/about` in the browser, but the server has no file called `about`. Without this config, refreshing `/about` returns a 404. The fallback rule tells Azure to serve `index.html` for unknown routes so React Router can take over. Because the file is inside `public/`, Vite copies it into `dist/` during the build.

### Pin the Node version in `package.json`

Add this block (keep the rest of the file as it is):

```json
"engines": {
  "node": ">=20"
}
```

Or let npm do it for you:

```bash
npm pkg set engines.node=">=20"
```

### Optional: `.env` (project root)

```
VITE_APP_NAME=My Azure React App
```

> Only variables that start with `VITE_` are exposed to the browser. **Never put secrets in them**, because they end up inside the public JavaScript bundle. See [Environment variables](#environment-variables-optional-but-important).

---

## Step 4: Test the production build locally

**Always do this before deploying.** If the build fails here, it will fail in GitHub Actions too.

```bash
npm run build
ls dist
```

Expected output: a `dist` folder containing `index.html`, an `assets` folder, and `staticwebapp.config.json`.

Optional local preview (on your own PC, not on a remote VM):

```bash
npm run dev       # development server, usually http://localhost:5173
npm run preview   # serves the production build locally
```

> On a remote server, `localhost` refers to the server, not your laptop, so you will not see it in your own browser. You do not need it: the real preview will be the Azure URL.

---

## Step 5: Initialize Git

Set your identity once per machine (use the email linked to your GitHub account so commits are attributed to you):

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

Initialize the repository and commit:

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit"
git status
```

You should see `nothing to commit, working tree clean`.

Check that `.gitignore` contains `node_modules` and `dist` (the Vite template includes them). Also make sure **`package-lock.json` is committed**, because the build uses it for reproducible installs.

---

## Step 6: Create the GitHub repo and push

### Option A: GitHub website

1. Go to github.com, then **New repository**
2. Name it `my-react-app`
3. **Do not** add a README, `.gitignore` or license (keep the repo empty to avoid push conflicts)
4. Click **Create repository**, then run:

```bash
git remote add origin https://github.com/<USERNAME>/my-react-app.git
git push -u origin main
```

GitHub no longer accepts account passwords for Git over HTTPS. Authenticate with the GitHub CLI (below) or a Personal Access Token.

### Option B: GitHub CLI (recommended)

**Install `gh` (Ubuntu/Debian):**

```bash
sudo apt update
sudo apt install gh -y
gh --version
```

If the package is missing or too old, use GitHub's official repository:

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y)) \
&& sudo mkdir -p -m 755 /etc/apt/keyrings \
&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
&& sudo apt update \
&& sudo apt install gh -y
```

(On macOS use `brew install gh`; on Windows use `winget install GitHub.cli`.)

**Log in:**

```bash
gh auth login
```

Choose:

1. **GitHub.com**
2. Protocol: **HTTPS**
3. Authenticate Git with your GitHub credentials? **Yes**
4. How to authenticate? **Login with a web browser**

The terminal prints a **one-time code** (for example `ABCD-1234`).

- Copy the code
- Open `https://github.com/login/device` in a browser **on your own computer or phone**
- Enter the code and click **Authorize** (the button can stay disabled for a few seconds; scroll down and wait)
- Return to the terminal and press **Enter**

On a server without a desktop environment you will see messages like `xdg-open: no method available` and `Failed opening a web browser`. **This is expected. Ignore it.** A successful login ends with:

```
✓ Authentication complete.
✓ Logged in as <your-username>
```

You may also see `Authentication credentials saved in plain text`. On a headless machine there is no system keyring, so the token is stored in `~/.config/gh/hosts.yml`. That is normal; just never share or commit that file.

Verify:

```bash
gh auth status
```

You want to see the scopes `repo` and `workflow`. The `workflow` scope matters later, because you will push changes to files under `.github/workflows/`.

**Create the repo and push in one command:**

```bash
cd ~/projects/my-react-app
gh repo create my-react-app --public --source=. --remote=origin --push
```

(Use `--private` for a private repo; Azure Static Web Apps works with both.)

**Verify:**

```bash
git remote -v
git log --oneline
```

Open `https://github.com/<USERNAME>/my-react-app`. You should see `src`, `public`, `package.json`, `index.html`, `vite.config.js`. You should **not** see `node_modules` or `dist`.

---

## Step 7: Create the Azure Static Web App

Do this in the Azure portal (in your browser).

1. Sign in at **portal.azure.com**
2. In the search bar type **Static Web Apps** and open it
3. Click **+ Create**

### Basics tab

| Field | Value |
|---|---|
| Subscription | Your active subscription |
| Resource Group | **Create new**, for example `rg-react-demo` |
| Name | `my-react-app` |
| Plan type | **Free** |
| Region (for the API and staging environments) | The one closest to you |

### Deployment details

1. Source: **GitHub**
2. Click **Sign in with GitHub** and authorize Azure Static Web Apps
3. Organization: your GitHub username
4. Repository: `my-react-app`
5. Branch: `main`

### Build details

| Field | Value |
|---|---|
| Build Presets | **React** (Azure usually detects it) |
| App location | `/` |
| Api location | *leave empty* |
| Output location | **`dist`** |

> **The most common mistake:** the React preset may pre-fill the output location with `build` (that is Create React App's folder). **Vite outputs to `dist`**, so make sure the field says `dist`.

Optional: click **Preview workflow file** to see what Azure will commit to your repo. It should contain:

```yaml
app_location: "/"
api_location: ""
output_location: "dist"
```

Then click **Review + create**, and **Create**. When it says **"Your deployment is complete"**, click **Go to resource**.

> **Important:** "Deployment complete" in Azure means the *resource* exists. Your site's first build is still running in GitHub Actions and may need another one to three minutes.

### What Azure did for you automatically

- Added a workflow file to your repo: `.github/workflows/azure-static-web-apps-<name>.yml`
- Stored a deployment token as a GitHub repository secret named `AZURE_STATIC_WEB_APPS_API_TOKEN_<NAME>`
- Triggered the first build

For reference, the generated workflow looks similar to this (your secret name will differ; **do not rename it**):

```yaml
name: Azure Static Web Apps CI/CD

on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches:
      - main

jobs:
  build_and_deploy_job:
    if: github.event_name == 'push' || (github.event_name == 'pull_request' && github.event.action != 'closed')
    runs-on: ubuntu-latest
    name: Build and Deploy Job
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: true
          lfs: false
      - name: Build And Deploy
        id: builddeploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_YOUR_NAME }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "/"
          api_location: ""
          output_location: "dist"

  close_pull_request_job:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    name: Close Pull Request Job
    steps:
      - name: Close Pull Request
        id: closepullrequest
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_YOUR_NAME }}
          action: "close"
```

Treat the file Azure generated in your repo as the source of truth, because the exact content can change over time.

---

## Step 8: Verify the deployment

### 1. Check GitHub Actions

Open `https://github.com/<USERNAME>/my-react-app/actions`.

- Yellow circle: building (wait 1 to 3 minutes)
- Green tick: deployed
- Red cross: failed. Click the run, open the failed step, and read the error (see the errors section)

### 2. Open your site

In the Azure portal, open your Static Web App and click the **URL** on the Overview page (`https://<random-name>.azurestaticapps.net`). Hard refresh with `Ctrl + F5` if you see an old page.

### 3. Test everything

- [ ] Home page loads, heading and text are visible
- [ ] Clicking the button increases the counter
- [ ] The **About** link opens `/about`
- [ ] **Refresh test:** press `F5` while on `/about`. It must still load (no 404)
- [ ] A random URL such as `/xyz` shows your app's own "404 - Page not found"

---

## Step 9: Sync the workflow file to your machine

Azure committed the workflow file directly to GitHub, so your local copy does not have it yet. Pull before you push anything new:

```bash
cd ~/projects/my-react-app
git pull
ls .github/workflows
```

If you skip this, your next push fails with `rejected ... (fetch first)`. See [Error 9](#error-9-git-push-rejected-fetch-first-or-non-fast-forward).

---

## Step 10: Update your app (CI/CD in action)

From now on, deploying is just:

```bash
git add .
git commit -m "Describe your change"
git push
```

GitHub Actions rebuilds and redeploys automatically. Wait one to three minutes, then hard refresh the site.

**Bonus:** Pull requests against `main` get their own temporary **preview environment** (a unique URL), which Azure removes when the PR is closed. This is what the `pull_request` trigger and the "Close Pull Request" job in the workflow are for.

---

## Environment variables (optional but important)

React (Vite) reads environment variables **at build time**, not at runtime. That means adding them in the Azure portal's runtime settings has **no effect** on the frontend bundle. They must be available during the GitHub Actions build.

**Steps**

1. GitHub repo, then **Settings**, **Secrets and variables**, **Actions**, **Variables** tab, then **New repository variable**
   - Name: `VITE_APP_NAME`
   - Value: `My Azure React App`
2. Edit your workflow file and pass the variable to the build step with `env:`:

```yaml
      - name: Build And Deploy
        id: builddeploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_YOUR_NAME }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "/"
          api_location: ""
          output_location: "dist"
        env:
          VITE_APP_NAME: ${{ vars.VITE_APP_NAME }}
```

3. Commit and push. The new value appears after the build finishes.

**Rules to remember**

- Vite only exposes variables prefixed with `VITE_` (Create React App uses `REACT_APP_`).
- Anything you expose this way is **visible to every visitor** in the compiled JavaScript. Never put API secrets, database passwords or private keys in frontend variables.
- If the variable is not set, the code falls back to `"My React App"`, which is fine.

---

## Errors and solutions (with the "why")

### Error 1: `npm create vite` fails with `code 1` or `cva ... command failed`

**Symptom**

```
npm ERR! code 1
npm ERR! command failed
npm ERR! command sh -c cva my-react-app --template react
```

**Why:** current `create-vite` versions need a newer Node.js (20+), and the machine had Node 18. The scaffolding crashed before creating the folder.

**Fix:** upgrade Node with nvm (see [Step 1](#step-1-install-the-right-nodejs-version)), then run the create command again.

---

### Error 2: Stray `package.json` and `node_modules` in the home folder

**Symptom:** after the failure above, `cd my-react-app` says `No such file or directory`, and the next `npm install react-router-dom` still runs, printing `added 7 packages`. npm quietly created `package.json`, `package-lock.json` and `node_modules` in your home directory.

**Why:** since the project folder did not exist, the commands ran in whatever folder you were in.

**Fix:** check first, then remove only what the mistaken install created:

```bash
cd ~
ls -la package.json package-lock.json node_modules
```

If the dates are from the mistaken install and you never had a project there, delete them:

```bash
rm -rf ~/node_modules ~/package.json ~/package-lock.json
```

**Prevention:** run `cd my-react-app && ls` and confirm `package.json` exists before any `npm install`.

---

### Error 3: `npm WARN EBADENGINE Unsupported engine`

**Symptom**

```
npm WARN EBADENGINE   package: 'react-router-dom@7.x.x',
npm WARN EBADENGINE   required: { node: '>=20.0.0' },
npm WARN EBADENGINE   current: { node: 'v18.19.1', npm: '9.2.0' }
```

**Why:** the package needs a newer Node than the one you run.

**Fix:** use Node 20+ (preferably 22 LTS) as in Step 1.

---

### Error 4: `remote: Support for password authentication was removed`

**Why:** GitHub no longer accepts account passwords for Git operations over HTTPS.

**Fix:** authenticate with `gh auth login` (recommended) or use a Personal Access Token as the password. If Git still asks for credentials after `gh auth login`, run:

```bash
gh auth setup-git
```

---

### Error 5: `error: src refspec main does not match any`

**Why:** there are no commits yet, or your branch is named `master`.

**Fix:**

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

---

### Error 6: `Author identity unknown` / `Please tell me who you are`

**Why:** Git does not know your name and email on this machine.

**Fix:**

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

---

### Error 7: `Name already exists on this account` (when running `gh repo create`)

**Why:** a repository with that name already exists.

**Fix:** use another name (for example `my-react-app-azure`) or delete the old repo.

---

### Error 8: `remote origin already exists`

**Fix:**

```bash
git remote remove origin
git remote add origin https://github.com/<USERNAME>/my-react-app.git
git push -u origin main
```

---

### Error 9: `git push` rejected (`fetch first` or `non-fast-forward`)

**Why:** the remote contains commits you do not have locally. Two common causes: the repo was created with a README, or Azure added the workflow file to GitHub.

**Fix:**

```bash
git pull origin main --rebase
git push
```

---

### Error 10: `gh auth login` is stuck at "Press Enter to open github.com in your browser"

**Why:** on a server there is no browser, so `gh` waits for you.

**Fix:** open `https://github.com/login/device` on your own device, enter the code, authorize, then press **Enter** in the terminal. The `xdg-open ... not found` and `Failed opening a web browser` messages are harmless. If you get `expired_token`, the code timed out (about 15 minutes), so run `gh auth login` again and use the new code.

---

### Error 11: The "Authorize GitHub CLI" button is disabled

**Why:** GitHub keeps the button disabled for a few seconds on purpose.

**Fix:** scroll to the bottom of the page, wait a moment, then click **Authorize**. Also check that the page shows your account and that the request is yours. If you did not start a login, press **Cancel**.

---

### Error 12: Azure does not show my GitHub repository

**Why:** Azure Static Web Apps has not been authorized on GitHub, or your organization has not approved it.

**Fix:** in the portal, sign in with GitHub again. On GitHub, open **Settings**, **Applications**, **Authorized OAuth Apps** and grant access to Azure Static Web Apps (and to the organization, if the repo belongs to one).

---

### Error 13: `The subscription is not registered to use namespace 'Microsoft.Web'`

**Why:** the resource provider is not enabled on a new subscription.

**Fix:** Azure portal, **Subscriptions**, your subscription, **Resource providers**, search `Microsoft.Web`, click **Register**, wait until it shows *Registered*, then create the Static Web App again.

---

### Error 14: `Failed to find a default file in the app artifacts folder`

**Why:** `output_location` points to the wrong folder. Vite builds to `dist`, Create React App builds to `build`.

**Fix:** open `.github/workflows/azure-static-web-apps-*.yml`, set `output_location: "dist"`, commit and push.

---

### Error 15: Build fails with `npm ci` errors or `Cannot find module`

**Why:** `package-lock.json` is missing from the repo or is out of sync with `package.json`.

**Fix:** run `npm install` locally, commit `package-lock.json` and push.

---

### Error 16: Build fails because of the Node version

**Why:** the build image uses an older Node than your dependencies need.

**Fix:** declare the required version in `package.json`:

```json
"engines": { "node": ">=20" }
```

Commit and push, then check the build logs.

---

### Error 17: Create React App only: `Treating warnings as errors because process.env.CI = true`

**Why:** CRA treats ESLint warnings as errors when it runs in CI.

**Fix:** fix the warnings (best option). Or set `CI: false` in the `env:` of the build step as a temporary workaround.

---

### Error 18: The site loads but shows a blank white page

**Why:** most often a wrong `base` path (Vite) or `homepage` (CRA), so JS and CSS files return 404. It can also be a runtime JavaScript error.

**Fix:** open DevTools (`F12`), then **Console** and **Network**. Look for red errors or 404 files. For a standard Azure Static Web Apps deployment, keep Vite's default `base` and remove `homepage` from CRA's `package.json`.

---

### Error 19: 404 when refreshing a route like `/about`

**Why:** the server does not know client-side routes.

**Fix:** make sure `public/staticwebapp.config.json` exists with the `navigationFallback` rule from Step 3, then push again. Confirm that `dist/staticwebapp.config.json` appears after `npm run build`.

---

### Error 20: Environment variable is `undefined` in the app

**Why:** it was added in the Azure portal (runtime), missing the `VITE_` prefix, or not passed to the build step.

**Fix:** follow [Environment variables](#environment-variables-optional-but-important): prefix with `VITE_`, store it in GitHub Actions variables and pass it through `env:` in the workflow.

---

### Error 21: Workflow fails with a deployment token error (401/403, `deployment_token was not provided`)

**Why:** the GitHub secret is missing, renamed, or the token was reset.

**Fix:** in the Azure portal open your Static Web App, choose **Manage deployment token**, copy the token and update the GitHub secret under **Settings**, **Secrets and variables**, **Actions**. Keep the secret name exactly as written in the workflow file.

---

### Error 22: Azure still shows the default placeholder page

**Why:** the first GitHub Actions run has not finished or failed.

**Fix:** open the Actions tab, wait for a green tick (or read the failed log) and hard refresh with `Ctrl + F5`.

---

### Error 23: Push of the workflow file fails with a scope error

**Symptom:** something like `refusing to allow an OAuth App to create or update workflow ... without workflow scope`.

**Why:** your token lacks the `workflow` permission.

**Fix:** run `gh auth refresh -s workflow` (or log in again and approve the `workflow` scope), then push again.

---

## Final checklist

- [ ] Node 20+ installed and active (`node -v`)
- [ ] Project created and `ls` shows `package.json`
- [ ] Code, `staticwebapp.config.json` and `engines` added
- [ ] `npm run build` succeeds and `dist` exists
- [ ] `package-lock.json` committed, `node_modules` and `dist` ignored
- [ ] GitHub login works (`gh auth status` shows `repo` and `workflow`)
- [ ] Repo created and `main` pushed
- [ ] Azure Static Web App created with **Output location = `dist`**
- [ ] GitHub Actions run is green
- [ ] Live URL works: Home, About, counter, refresh on `/about`, custom 404
- [ ] `git pull` done so the workflow file exists locally
- [ ] Update flow tested with a small change and `git push`

---

## Cleanup (delete what you no longer need)

To remove everything created in Azure for this demo, delete the **resource group**:

Azure portal, **Resource groups**, select your group (for example `rg-react-demo`), **Delete resource group**.

Also delete the GitHub repo if you no longer need it (GitHub repo, **Settings**, **Danger Zone**).

---

## Next steps

- Add a **custom domain** (Azure portal, your Static Web App, **Custom domains**). SSL certificates are managed for you.
- Add an **API** with Azure Functions (`api_location`) when you need a backend.
- Use **pull request preview environments** to review changes before merging.
- Add authentication, route rules and response headers in `staticwebapp.config.json`.

---

## Conclusion

You now have a complete pipeline: a React app in Git, a GitHub repository, and an Azure Static Web App that rebuilds and redeploys on every push, with free SSL and preview environments included. Most problems in this process come from only a few places: the Node.js version, the output folder (`dist` vs `build`), the missing routing config, and build-time environment variables. Check those first when something breaks.

If this guide helped you, share it, and if you hit an error that is not listed here, leave a comment with the exact message and I will add the fix.

*Tags: React, Vite, Azure, Static Web Apps, GitHub Actions, CI/CD, DevOps, Deployment*
