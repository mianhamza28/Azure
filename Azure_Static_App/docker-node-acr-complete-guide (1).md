# Build a Node.js App, Dockerize It in VS Code, and Push It to Azure Container Registry (ACR): The Complete Beginner-to-Pull Guide (Windows + Ubuntu)

> **What you will build:** A simple Node.js (Express) app, packaged as a Docker image using VS Code, pushed to Azure Container Registry (ACR), and pulled back on Windows and on Ubuntu.
>
> **Also included:** Every real error I ran into on the way (Docker prerequisites, `npm` not recognized, PowerShell execution policy, `az` not recognized, and more) with the exact fix for each.

---

## Table of Contents

1. [What You Will Learn](#1-what-you-will-learn)
2. [Architecture and Workflow](#2-architecture-and-workflow)
3. [Prerequisites](#3-prerequisites)
4. [Step 1: Install Docker Desktop on Windows](#4-step-1-install-docker-desktop-on-windows)
5. [Step 2: Install Node.js](#5-step-2-install-nodejs)
6. [Step 3: Set Up VS Code](#6-step-3-set-up-vs-code)
7. [Step 4: Create the Node.js App](#7-step-4-create-the-nodejs-app)
8. [Step 5: Create the Dockerfile](#8-step-5-create-the-dockerfile)
9. [Step 6: Build the Docker Image](#9-step-6-build-the-docker-image)
10. [Step 7: Test the Image Locally](#10-step-7-test-the-image-locally)
11. [Step 8: Sign in to Azure](#11-step-8-sign-in-to-azure)
12. [Step 9: Create a Resource Group and an ACR](#12-step-9-create-a-resource-group-and-an-acr)
13. [Step 10: Install Azure CLI and Log in](#13-step-10-install-azure-cli-and-log-in)
14. [Step 11: Tag and Push the Image to ACR](#14-step-11-tag-and-push-the-image-to-acr)
15. [Step 12: Verify the Push](#15-step-12-verify-the-push)
16. [Step 13: Pull the Image](#16-step-13-pull-the-image)
17. [Pulling on Ubuntu](#17-pulling-on-ubuntu)
18. [Troubleshooting: Errors and Solutions](#18-troubleshooting-errors-and-solutions)
19. [Pushing Updates (Versioning)](#19-pushing-updates-versioning)
20. [Cost, Cleanup and Security Best Practices](#20-cost-cleanup-and-security-best-practices)
21. [Command Cheat Sheet](#21-command-cheat-sheet)
22. [Conclusion](#22-conclusion)

---

## 1. What You Will Learn

- Install and configure Docker Desktop (including the WSL 2 prerequisite)
- Move Docker's storage from the `C:` drive to another drive
- Create a Node.js + Express app from scratch
- Generate a Dockerfile and build an image using the VS Code Docker extension
- Create an Azure Resource Group and Azure Container Registry
- Tag, push, verify and pull images
- Run the image on a separate Ubuntu machine
- Fix the most common errors

---

## 2. Architecture and Workflow

```
 Node.js App  -->  Dockerfile  -->  Docker Image  -->  ACR (Azure)  -->  Pull anywhere
 (VS Code)         (VS Code)        (local build)      push/store        Windows / Ubuntu / Azure services
```

| Stage | Tool |
|---|---|
| Write code | VS Code + Node.js |
| Package app | Docker Desktop |
| Store image | Azure Container Registry |
| Authenticate | Azure CLI (`az`) |
| Run anywhere | `docker pull` + `docker run` |

---

## 3. Prerequisites

| Requirement | Notes |
|---|---|
| Windows 10/11 (64-bit) | Admin rights needed once, to enable Windows features |
| Virtualization enabled | Check in Task Manager > Performance > CPU > "Virtualization: Enabled" |
| Azure account + subscription | A free account works for practice |
| Internet connection | To download images and tools |
| Free disk space | At least 20-30 GB if you plan to use Docker regularly |

**What to install (and where):**

| Item | Type | Why |
|---|---|---|
| Docker Desktop | Windows app | Builds and runs containers |
| Node.js (LTS recommended) | Windows app | Creates the app and runs `npm` locally |
| VS Code | Windows app | Editor |
| Docker extension (Microsoft) | VS Code extension | Dockerfile generation, build, push from the UI |
| Azure Resources extension (Microsoft) | VS Code extension | Sign in to Azure and create resources from VS Code |
| Azure CLI | Windows app | `az login`, `az acr login` |

> **Note:** You do **not** need to run `npm install` inside Docker manually. The Dockerfile runs it during the image build. You only run `npm install` locally to create/test the project.

---

## 4. Step 1: Install Docker Desktop on Windows

### 4.1 Download and install

Download Docker Desktop from the official site and run the installer.

### 4.2 Common error: "Installation failed. One prerequisite is not fulfilled"

**Error message:**

```
Installation failed. One prerequisite is not fulfilled.
Docker Desktop requires the "Virtual Machine Platform" Windows feature,
which is not enabled on this machine.
A per-user installation cannot enable it, because that requires administrator privileges.
```

**Cause:** Docker Desktop needs the Windows feature **Virtual Machine Platform** (used by WSL 2). Hardware virtualization in BIOS being enabled is a separate thing; this Windows feature must also be turned on, and that needs admin rights.

**Solution A (recommended): enable it via WSL**

1. Click Start, type **PowerShell**, right-click, choose **Run as administrator**.
2. Run:

```powershell
wsl --install
```

Expected output (summary):

```
Installing: Windows Subsystem for Linux
Windows Subsystem for Linux has been installed.
Installing Windows optional component: VirtualMachinePlatform
The operation completed successfully.
The requested operation is successful. Changes will not be effective until the system is rebooted.
```

3. **Restart the computer.** This is required.
4. Run the Docker Desktop installer again.

**Solution B: re-run the installer and choose "All-users installation".** It asks for admin permission and enables the feature for you.

**Solution C: enable the features manually (if `wsl --install` fails):**

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

Restart, then re-run the installer.

**If it still fails:** check that virtualization is enabled in BIOS/UEFI (Intel VT-x / AMD-V / SVM Mode). On a work or school PC you may need your IT team to enable the feature.

### 4.3 Install Docker on a different drive (for example `E:`)

By default, Docker uses `C:` for program files and for its disk image (images, containers, volumes). The disk image grows the most.

**Method 1: At install time (best).** Open PowerShell in the folder containing the installer:

```powershell
Start-Process 'Docker Desktop Installer.exe' -Wait -ArgumentList 'install --accept-license --installation-dir=E:\Docker --wsl-default-data-root=E:\Docker\wsl'
```

- `--installation-dir` puts program files on `E:`
- `--wsl-default-data-root` puts the (large) WSL data on `E:`

Use your actual installer file name if it differs (for example `Docker Desktop Installer (1).exe`), and create the `E:\Docker` folder first.

**Method 2: Docker is already installed (move only the disk image).**

1. Open Docker Desktop > **Settings (gear) > Resources > Advanced**
2. Under **Disk image location**, click **Browse** and select `E:\Docker\data`
3. Click **Apply & restart**

> To move the program files themselves, uninstall Docker and reinstall with Method 1.

### 4.4 Verify Docker

Start Docker Desktop and wait until the whale icon in the system tray stops animating. Then:

```powershell
docker --version
docker run hello-world
```

---

## 5. Step 2: Install Node.js

### 5.1 Install

Option A: download the **LTS** Windows installer from nodejs.org and keep **"Add to PATH"** ticked.

Option B:

```powershell
winget install OpenJS.NodeJS.LTS
```

> Close and reopen VS Code after installing. A terminal that was open before the install will not see the new PATH.

### 5.2 Verify

```powershell
node -v
npm -v
```

### 5.3 Error: `npm : The term 'npm' is not recognized`

```
npm : The term 'npm' is not recognized as the name of a cmdlet, function, script file...
```

**Cause:** Node.js is not installed, or the terminal was opened before installing.

**Solution:**
1. Install Node.js (see above).
2. **Fully close and reopen VS Code** (and the terminal).
3. Run `node -v` again. If it still fails, restart the computer or re-run the Node installer and make sure the PATH option is enabled.

### 5.4 Error: `npm.ps1 cannot be loaded because running scripts is disabled on this system`

```
npm : File C:\Program Files\nodejs\npm.ps1 cannot be loaded because running scripts
is disabled on this system.
+ CategoryInfo : SecurityError: (:) [], PSSecurityException
+ FullyQualifiedErrorId : UnauthorizedAccess
```

**Cause:** PowerShell's execution policy blocks scripts, including `npm.ps1`. Node itself is fine.

**Solution 1 (recommended):**

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Type `Y` when asked. This applies only to your user and needs no admin rights. `RemoteSigned` allows local scripts and requires a signature for scripts downloaded from the internet.

**Solution 2 (no policy change):** use `npm.cmd` instead of `npm`:

```powershell
npm.cmd -v
npm.cmd init -y
npm.cmd install express
```

Or switch the VS Code terminal to **Command Prompt** from the dropdown next to the `+` icon.

> Note: your local Node version may be newer than the LTS (mine was v26.x). That is fine, because the container uses its own Node version defined in the Dockerfile (LTS recommended).

---

## 6. Step 3: Set Up VS Code

Press **Ctrl+Shift+X** and install:

1. **Docker** (Microsoft)
2. **Azure Resources** (Microsoft), used for signing in to Azure and managing resources

Keep Docker Desktop running while you work.

---

## 7. Step 4: Create the Node.js App

### 7.1 Create the project folder

Create a folder, for example `E:\project`, and open it in VS Code: **File > Open Folder**.

> If you see "I don't have a package.json": that is normal for a new project. You create it in the next step.

### 7.2 Initialize and install Express

Open the terminal (**Ctrl+`**):

```powershell
npm init -y
npm install express
```

This creates `package.json`, `package-lock.json` and `node_modules`.

### 7.3 Create `index.js`

Create a file named `index.js` in the project root:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from Docker!');
});

app.listen(3000, () => {
  console.log('App running on port 3000');
});
```

### 7.4 Add a `start` script to `package.json`

Open `package.json` and add `"start": "node index.js"` inside `"scripts"`:

```json
{
  "name": "project",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs",
  "dependencies": {
    "express": "^5.3.0"
  }
}
```

Save with **Ctrl+S**. (The Dockerfile generated by VS Code runs `npm start`, so this script is important.)

### 7.5 Run locally

```powershell
npm start
```

Expected terminal output:

```
> project@1.0.0 start
> node index.js
App running on port 3000
```

Open `http://localhost:3000` in your browser. You should see: **Hello from Docker!**

Stop the app with **Ctrl+C** so port 3000 is free for Docker later.

| Problem | Fix |
|---|---|
| `Cannot find module 'express'` | Run `npm install` |
| `EADDRINUSE` (port already in use) | Close the other terminal/app using port 3000 |
| Terminal prints nothing | `index.js` is empty or unsaved; paste the code and save |

---

## 8. Step 5: Create the Dockerfile

### 8.1 Generate it with VS Code

1. Press **Ctrl+Shift+P**
2. Run **Docker: Add Docker Files to Workspace**
3. Answer the prompts:
   - Application platform: **Node.js**
   - Package file: **package.json**
   - Port: **3000**
   - Docker Compose files: **No**

This creates `Dockerfile` and `.dockerignore`.

### 8.2 What the Dockerfile looks like

The generated file is similar to this (yours may differ slightly depending on the extension version):

```dockerfile
FROM node:lts-alpine
ENV NODE_ENV=production
WORKDIR /usr/src/app
COPY ["package.json", "package-lock.json*", "npm-shrinkwrap.json*", "./"]
RUN npm install --production --silent && mv node_modules ../
COPY . .
EXPOSE 3000
RUN chown -R node /usr/src/app
USER node
CMD ["npm", "start"]
```

If you prefer to write it by hand, this simple version also works:

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]
```

And a `.dockerignore`:

```
node_modules
npm-debug.log
.git
```

**Why `.dockerignore`?** It stops your local `node_modules` and Git history from being copied into the image, which keeps the image small and avoids platform issues.

---

## 9. Step 6: Build the Docker Image

### Option A: VS Code UI

1. Right-click `Dockerfile` in the Explorer
2. Click **Build Image...**
3. Enter a name (for example `project:latest` or `myapp:v1`) and press Enter

### Option B: Terminal

```powershell
docker build -t project:latest .
```

Verify:

```powershell
docker images
```

Example output:

```
IMAGE            ID             DISK USAGE   CONTENT SIZE
project:latest   7b25318bd635   263MB        65.1MB
```

> The first build downloads the Node base image, so it takes longer.

---

## 10. Step 7: Test the Image Locally

```powershell
docker run -d -p 3000:3000 --name testapp project:latest
```

Open `http://localhost:3000`. You should again see **Hello from Docker!**, now served from inside a container.

Clean up the test container:

```powershell
docker rm -f testapp
```

**What the flags mean:**

| Flag | Meaning |
|---|---|
| `-d` | Run in the background (detached) |
| `-p 3000:3000` | Map host port 3000 to container port 3000 |
| `--name testapp` | Give the container a friendly name |

---

## 11. Step 8: Sign in to Azure

In VS Code:

1. Click the **Azure icon** in the left sidebar
2. Click **Sign in to Azure** and complete the login in your browser
3. Expand your subscription (for example **My Subscription**) to see resource types

If a subscription with a key icon appears, you are signed in.

---

## 12. Step 9: Create a Resource Group and an ACR

A **Resource Group** is a logical folder for your Azure resources. An **ACR** is your private Docker registry.

### Option A: From VS Code

1. Right-click your subscription > **Create Resource...**
2. If a resource group is needed first, choose **Create Resource Group...**, enter a name (for example `myrg`) and pick a location
3. Run **Create Resource...** again and type `container registry` to filter the list, then choose **Create Container Registry...**

> **Gotcha I hit:** The Azure panel showed one `Create resource group "myrg"` as **Succeeded** and a second one as **Failed**. The second was a duplicate attempt (Azure can be slow, 1-2 minutes). The group already existed, so nothing was wrong. Refresh the Azure panel and confirm the group is there, and avoid clicking twice while it is working.

### Option B: Azure Portal (reliable alternative)

1. Open **portal.azure.com**
2. Search for **Container registries** > **Create**
3. Fill in the form:

| Field | Value used |
|---|---|
| Resource group | `myrg` |
| Registry name | `hamzacr123` (must be globally unique; lowercase letters and numbers only, 5-50 characters, no dashes) |
| Location | East US (choose one near you) |
| Domain name label scope | Unsecure (default) |
| Pricing plan | **Basic** |
| Role assignment permissions mode | RBAC Registry Permissions (default) |

4. Click **Review + create**, then **Create**
5. Wait for "Your deployment is complete"

Your registry login server will be:

```
hamzacr123.azurecr.io
```

### Option C: Azure CLI (after Step 10)

```powershell
az group create --name myrg --location eastus
az acr create --resource-group myrg --name hamzacr123 --sku Basic
```

---

## 13. Step 10: Install Azure CLI and Log in

### 13.1 Install

```powershell
winget install -e --id Microsoft.AzureCLI
```

Or download the MSI from `aka.ms/installazurecliwindows`.

### 13.2 Error: `az : The term 'az' is not recognized`

```
az : The term 'az' is not recognized as the name of a cmdlet, function, script file,
or operable program.
```

**Cause 1:** Azure CLI is not installed. Install it as above.

**Cause 2 (very common):** It *is* installed, but your terminal was opened before the install, so it has the old PATH.

**Solution:**
1. **Close all VS Code windows completely** (not just the terminal)
2. Reopen VS Code and your project folder
3. Check:

```powershell
az --version
```

4. If it still fails, restart the computer.

Temporary workaround (full path):

```powershell
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" login
```

### 13.3 Log in

```powershell
az login
```

A browser opens for sign-in. Back in the terminal you will see:

```
Select a subscription and tenant (Type a number or Enter for no changes):
```

If you only have one subscription (the one marked with `*`), just press **Enter**.

On a server without a browser:

```powershell
az login --use-device-code
```

---

## 14. Step 11: Tag and Push the Image to ACR

### 14.1 Log in to the registry

```powershell
az acr login --name hamzacr123
```

Expected:

```
Login Succeeded
```

> Docker Desktop must be running.

### 14.2 Tag the image

A Docker image must be named with the registry address before it can be pushed:

```powershell
docker tag project:latest hamzacr123.azurecr.io/project:v1
```

Format: `docker tag <local-image> <registry>.azurecr.io/<repository>:<tag>`

Check:

```powershell
docker images
```

You should see `hamzacr123.azurecr.io/project` with tag `v1`.

### 14.3 Push

```powershell
docker push hamzacr123.azurecr.io/project:v1
```

The last line looks like:

```
v1: digest: sha256:... size: ...
```

### 14.4 Alternative: push from the VS Code UI

1. Docker sidebar (whale icon) > **Registries > Connect Registry... > Azure** and select your ACR
2. **Images** > `hamzacr123.azurecr.io/project` > `v1` > right-click > **Push...**

---

## 15. Step 12: Verify the Push

```powershell
az acr repository list --name hamzacr123 -o table
```

Expected:

```
Result
--------
project
```

Check the tags:

```powershell
az acr repository show-tags --name hamzacr123 --repository project -o table
```

Expected:

```
Result
--------
v1
```

You can also check in VS Code: Docker sidebar > **Registries > Azure > hamzacr123 > project > v1** (click Refresh first), or in the Azure Portal under the registry's **Repositories** blade.

The image is now stored at:

```
hamzacr123.azurecr.io/project:v1
```

---

## 16. Step 13: Pull the Image

### 16.1 On the same Windows PC

```powershell
az acr login --name hamzacr123
docker pull hamzacr123.azurecr.io/project:v1
docker run -d -p 3000:3000 hamzacr123.azurecr.io/project:v1
```

Open `http://localhost:3000`.

> If the image already exists locally, Docker will not download it again.

### 16.2 On another machine (with Azure CLI)

```bash
az login
az acr login --name hamzacr123
docker pull hamzacr123.azurecr.io/project:v1
```

### 16.3 On another machine (without Azure CLI), using the admin user

1. Azure Portal > your registry > **Settings > Access keys** > enable **Admin user**
2. Copy the username and a password
3. On the other machine:

```bash
docker login hamzacr123.azurecr.io -u <username>
```

Paste the password when prompted, then:

```bash
docker pull hamzacr123.azurecr.io/project:v1
```

### 16.4 From VS Code

Docker sidebar > **Registries > Azure > hamzacr123 > project > v1** > right-click > **Pull**.

---

## 17. Pulling on Ubuntu

### Step 1: Install Docker

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Run Docker without `sudo` (optional but convenient):

```bash
sudo usermod -aG docker $USER
newgrp docker
```

Verify:

```bash
docker --version
```

### Step 2: Authenticate to ACR

**Method A: Azure CLI (recommended)**

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az login --use-device-code
az acr login --name hamzacr123
```

`--use-device-code` is ideal for servers without a browser: it prints a code that you enter at `microsoft.com/devicelogin` on any device.

**Method B: Admin user (no Azure CLI)**

Enable **Admin user** in the Azure Portal (Settings > Access keys), then:

```bash
docker login hamzacr123.azurecr.io -u <username>
```

Enter the password when prompted. For scripts, prefer `--password-stdin` so the password does not stay in your shell history:

```bash
echo "<password>" | docker login hamzacr123.azurecr.io -u <username> --password-stdin
```

### Step 3: Pull and run

```bash
docker pull hamzacr123.azurecr.io/project:v1
docker run -d -p 3000:3000 --name myapp hamzacr123.azurecr.io/project:v1
```

Verify:

```bash
docker ps
curl http://localhost:3000
```

Expected response: `Hello from Docker!`

### Accessing it from outside the server

- Open port **3000** in the cloud firewall / Azure Network Security Group
- If `ufw` is enabled on the server:

```bash
sudo ufw allow 3000/tcp
```

Then browse to `http://<server-ip>:3000`.

### Important: CPU architecture

An image built on a normal Windows PC is **x86_64 (amd64)**. Check the Ubuntu machine:

```bash
uname -m
```

- `x86_64`: works fine
- `aarch64` / `arm64` (ARM servers, Raspberry Pi, ARM VMs): the image will not run as is. Build a multi-platform image with `docker buildx` (for example `--platform linux/amd64,linux/arm64`) or build on an ARM machine.

---

## 18. Troubleshooting: Errors and Solutions

| # | Error / Symptom | Cause | Solution |
|---|---|---|---|
| 1 | `Installation failed. One prerequisite is not fulfilled` (Docker Desktop) | Virtual Machine Platform not enabled; needs admin | Run `wsl --install` in admin PowerShell, **restart**, re-run installer; or re-run installer with **All-users installation**; or use the `dism.exe` commands |
| 2 | Virtualization still seems off | Disabled in BIOS/UEFI | Enable Intel VT-x / AMD-V / SVM Mode; confirm in Task Manager > CPU |
| 3 | `npm : The term 'npm' is not recognized` | Node.js not installed or terminal has old PATH | Install Node.js, **fully restart VS Code**, check `node -v` |
| 4 | `npm.ps1 cannot be loaded because running scripts is disabled` | PowerShell execution policy | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` or use `npm.cmd` / Command Prompt |
| 5 | `Cannot find module 'express'` | Dependencies not installed | Run `npm install` in the project folder |
| 6 | `EADDRINUSE: address already in use :::3000` | Another process is using port 3000 | Stop it (Ctrl+C) or change the port mapping, for example `-p 8080:3000` |
| 7 | `npm start` prints nothing | `index.js` empty/unsaved or missing | Add the code and save |
| 8 | `Cannot connect to the Docker daemon` / `error during connect` | Docker Desktop not running | Start Docker Desktop and wait for the whale icon to settle |
| 9 | Duplicate "Create resource group" (one Succeeded, one Failed) | Slow Azure response, second attempt on existing group | Refresh the Azure panel; if the group exists, continue. Do not click twice |
| 10 | Registry name rejected / "already taken" | ACR names are global, lowercase letters and digits only | Choose another name, for example add digits |
| 11 | `az : The term 'az' is not recognized` | CLI not installed or old PATH in terminal | Install with winget, **close all VS Code windows**, reopen; restart PC if needed |
| 12 | `az login` asks to select subscription | Multiple subscriptions/tenants listed | Press **Enter** for the default (`*`), or type the number |
| 13 | `unauthorized` / `denied` on push or pull | Not logged in to ACR, or token expired | Re-run `az acr login --name <acr>`; or enable Admin user and use `docker login` |
| 14 | `tag does not exist` / `An image does not exist locally with the tag` | Image not tagged with the registry name | `docker tag project:latest <acr>.azurecr.io/project:v1`, then check `docker images` |
| 15 | `exec format error` when running on Ubuntu/ARM | CPU architecture mismatch | Build a multi-platform image with `docker buildx` or build on the same architecture |
| 16 | App unreachable from outside on Ubuntu | Firewall/NSG blocking port 3000 | Open the port in NSG and `sudo ufw allow 3000/tcp` |
| 17 | `permission denied ... docker.sock` on Ubuntu | User not in docker group | `sudo usermod -aG docker $USER` then `newgrp docker` (or log out and in) |

---

## 19. Pushing Updates (Versioning)

When you change your code (for example edit `index.js`), build and push a **new tag** instead of overwriting the old one:

```powershell
docker build -t project:latest .
docker tag project:latest hamzacr123.azurecr.io/project:v2
docker push hamzacr123.azurecr.io/project:v2
```

Why use versioned tags (`v1`, `v2`, ...)?
- You can roll back to a previous version at any time
- Deployments are reproducible
- `latest` alone can silently change and cause confusion

---

## 20. Cost, Cleanup and Security Best Practices

### Cost

ACR (even the **Basic** plan) has a small daily charge while it exists. If this was only practice, delete it when you are done.

### Cleanup

Delete the whole resource group (this removes the ACR and everything inside it):

```powershell
az group delete --name myrg
```

> Be careful: this is permanent. Only run it when you are sure you want to delete everything in that group.

Local cleanup:

```powershell
docker ps -a
docker rm -f <container>
docker rmi <image>
docker system prune
```

### Security tips

- Use the **Admin user** only for testing. For production use a **service principal** or **managed identity** with the `AcrPull` / `AcrPush` roles
- Never paste passwords into commands or commit them to Git; use `--password-stdin` or a secrets manager
- Keep `.dockerignore` updated so secrets and `node_modules` are not copied into images
- Use a specific LTS Node base image and update it regularly
- Run containers as a non-root user (the VS Code generated Dockerfile already uses `USER node`)

### Where to go next

Deploy the image from ACR to:
- **Azure Container Apps** (simplest, with autoscaling)
- **Azure App Service** (Web App for Containers)
- **Azure Kubernetes Service (AKS)** for larger workloads

---

## 21. Command Cheat Sheet

```powershell
# --- Docker prerequisites (admin PowerShell) ---
wsl --install
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

# --- PowerShell script policy fix ---
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

# --- Node project ---
node -v
npm -v
npm init -y
npm install express
npm start

# --- Docker ---
docker build -t project:latest .
docker images
docker run -d -p 3000:3000 --name testapp project:latest
docker rm -f testapp

# --- Azure ---
winget install -e --id Microsoft.AzureCLI
az login
az group create --name myrg --location eastus
az acr create --resource-group myrg --name hamzacr123 --sku Basic
az acr login --name hamzacr123

# --- Tag, push, verify ---
docker tag project:latest hamzacr123.azurecr.io/project:v1
docker push hamzacr123.azurecr.io/project:v1
az acr repository list --name hamzacr123 -o table
az acr repository show-tags --name hamzacr123 --repository project -o table

# --- Pull and run ---
docker pull hamzacr123.azurecr.io/project:v1
docker run -d -p 3000:3000 hamzacr123.azurecr.io/project:v1

# --- Cleanup ---
az group delete --name myrg
```

```bash
# --- Ubuntu ---
sudo apt update && sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER && newgrp docker
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az login --use-device-code
az acr login --name hamzacr123
docker pull hamzacr123.azurecr.io/project:v1
docker run -d -p 3000:3000 --name myapp hamzacr123.azurecr.io/project:v1
uname -m
```

---

## 22. Conclusion

You now have a full, repeatable pipeline:

1. Code a Node.js app
2. Package it with Docker using VS Code
3. Store it in Azure Container Registry
4. Pull and run it anywhere: Windows, Ubuntu, or an Azure service

Most beginners get stuck not on Docker itself but on the small environment issues: missing Windows features, stale terminal PATH after installing tools, PowerShell policies, and registry authentication. Those are all covered above, so you can skip the frustration.

If this guide helped you, share it with someone starting their container journey.

**Tags:** `#Docker` `#Azure` `#ACR` `#NodeJS` `#VSCode` `#DevOps` `#Containers` `#Ubuntu` `#CloudComputing`

---

### Short LinkedIn Post (copy-paste)

> I just built and shipped my first containerized Node.js app to Azure Container Registry, straight from VS Code.
>
> The journey: Node + Express app, Dockerfile, image build, push to ACR, then pull on Windows and Ubuntu.
>
> The real learning was in the errors: the Docker "Virtual Machine Platform" prerequisite, `npm` not recognized, the PowerShell execution policy, and `az` not recognized after install. All fixed, and all documented in my full step-by-step guide.
>
> Full guide with commands, screenshots-ready steps and troubleshooting: [link]
>
> #Docker #Azure #DevOps #NodeJS #Containers #CloudComputing
