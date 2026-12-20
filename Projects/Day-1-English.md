# Run Two Node.js Apps on Two Azure VMs with PM2, Nginx and a Standard Load Balancer

In this guide you will build a small but production-style setup on Azure:

- **Two Ubuntu VMs** (`Dev` and `Dev2`) in the same virtual network, in different availability zones
- **Two Node.js apps** on each VM, managed by **PM2** (App 1 on port `3000`, App 2 on port `3001`)
- **Nginx** as a reverse proxy, so only port `80` is exposed
- An Azure **Standard Load Balancer** that spreads traffic across both VMs and removes a VM from rotation when its app stops working
- A reusable **VM image** to clone the first VM into the second one

Everything here was tested end to end, including reboot tests and a failover test. Real problems I hit along the way are written up as **Gotchas** and collected in a troubleshooting table at the end.

> **Note on placeholders:** public IPs are written as `<LB_PUBLIC_IP>`, `<DEV_PUBLIC_IP>` and `<DEV2_PUBLIC_IP>`. Replace them with your own values. A VM's public IP can change after a stop/start unless you reserved it, but the Load Balancer's static IP does not.

---

## Prerequisites

- An Azure subscription with permission to create VMs, a virtual network and a load balancer
- One Ubuntu 24.04 VM (`Dev`) you can SSH into, with Node.js and npm installed
- A Node.js (Express) app in `~/project/psebbatch3` that listens on port `3000`
- A laptop with `ssh` and `curl` (Git Bash, WSL, macOS or Linux; PowerShell works for the test commands too)

**Estimated time:** 1.5 to 2 hours, including the image capture and the reboot tests.

---

## Table of Contents

0. [Prerequisites](#prerequisites)
1. [Architecture and resource list](#1-architecture-and-resource-list)
2. [Part 1: Run App 1 with PM2 on `Dev`](#part-1-run-app-1-with-pm2-on-dev)
3. [Part 2: Put Nginx in front (reverse proxy)](#part-2-put-nginx-in-front-reverse-proxy)
4. [Part 3: Add App 2 on port 3001 under `/app2/`](#part-3-add-app-2-on-port-3001-under-app2)
5. [Part 4: Bind both apps to localhost and lock down the NSG](#part-4-bind-both-apps-to-localhost-and-lock-down-the-nsg)
6. [Part 5: Make PM2 survive reboots](#part-5-make-pm2-survive-reboots)
7. [Part 6: Add an `X-Served-By` header](#part-6-add-an-x-served-by-header)
8. [Part 7: Capture an image of `Dev`](#part-7-capture-an-image-of-dev)
9. [Part 8: Create `Dev2` from the image](#part-8-create-dev2-from-the-image)
10. [Part 9: Configure `Dev2` and fix its NSG](#part-9-configure-dev2-and-fix-its-nsg)
11. [Part 10: Create the Standard Load Balancer](#part-10-create-the-standard-load-balancer)
12. [Part 11: Test and failover](#part-11-test-and-failover)
13. [Part 12: Stop/start VMs, cost and cleanup](#part-12-stopstart-vms-cost-and-cleanup)
14. [Part 13: Troubleshooting table](#part-13-troubleshooting-table)
15. [Part 14: Command cheat sheet](#part-14-command-cheat-sheet)
16. [Part 15: Final checklist](#part-15-final-checklist)
17. [Part 16: Security and next steps](#part-16-security-and-next-steps)

---

## 1. Architecture and resource list

```
                    Internet
                        |
            http://<LB_PUBLIC_IP>   (static)
                        |
              +---------------------+
              |    Load Balancer    |   psebb-lb (Standard, Public)
              |  rule: TCP 80 -> 80 |   probe: HTTP :80 path /
              +---------------------+
                 |               |
         +-------+--+         +--+-------+
         |   Dev    |         |   Dev2   |
         |  Zone 1  |         |  Zone 3  |
         | Nginx:80 |         | Nginx:80 |
         +-+------+-+         +-+------+-+
           |      |             |      |
      127.0.0.1  127.0.0.1   127.0.0.1  127.0.0.1
        :3000    :3001         :3000    :3001
     psebbatch3  app2        psebbatch3  app2
```

### Azure resources

| Item | Value |
|---|---|
| Resource group | `ONE` |
| Region | East US 2 |
| VM 1 | `Dev`, Zone 1, Ubuntu 24.04, `Standard_D2alds_v6` (2 vCPU, 4 GiB) |
| VM 2 | `Dev2`, Zone 3, same image and size |
| VM user | `azureuser` |
| Virtual network | `vnet-eastus2-2`, subnet `snet-eastus2-1` (**both VMs in this one**) |
| NSGs | `Dev-nsg`, `Dev2-nsg` |
| Compute gallery / image definition | `test` / `new` (x64 Gen2), **Specialized** |
| Load Balancer | `psebb-lb` (Standard, Public, Regional) |
| Frontend | `psebb-frontend`, public IP `psebb-lb-ip` (Static) |
| Backend pool | `psebb-pool` (NICs of `Dev` and `Dev2`) |
| Rule | `http-rule`: TCP 80 to 80 |
| Health probe | `http-probe`: **HTTP**, port 80, path `/`, interval 5 s |

### Apps (identical on both VMs)

| App | Folder | Port | PM2 name | URL via Nginx |
|---|---|---|---|---|
| App 1 | `~/project/psebbatch3` | 3000 | `psebbatch3` | `http://<IP>/` |
| App 2 | `~/project/app2` | 3001 | `app2` | `http://<IP>/app2/` |

> All shell commands in this guide run **inside the VM** (over SSH). Steps marked "Portal" are done in the Azure portal.

---

## Part 1: Run App 1 with PM2 on `Dev`

### 1.1 Check the project folder

```bash
cd ~/project/psebbatch3
ls
```

Expected: `app.js  node_modules  package-lock.json  package.json`. The presence of `node_modules` means `npm install` was already done.

### 1.2 Install PM2

```bash
sudo npm install -g pm2
```

### 1.3 Start the app

```bash
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
pm2 status
pm2 logs psebbatch3 --lines 30
```

The logs should show something like `Server is running on http://localhost:3000`. Press `Ctrl+C` to leave the logs; that does not stop the app.

### 1.4 Gotcha: `Script already launched, add -f option to force re-execution`

A process with that name is already registered in PM2.

```bash
pm2 status
pm2 restart psebbatch3
# or start fresh:
pm2 delete psebbatch3 && pm2 start app.js --name psebbatch3
```

Avoid `-f`: it creates a duplicate process and causes port conflicts.

### 1.5 Confirm the port

```bash
sudo ss -tlnp | grep node
```

You should see `node` listening on port `3000`.

---

## Part 2: Put Nginx in front (reverse proxy)

Goal: only port `80` is public, and Nginx forwards requests to the app on port `3000`.

### 2.1 Install Nginx

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
```

### 2.2 Create the site config

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Save with `Ctrl+O`, Enter, `Ctrl+X`.

### 2.3 Enable, test and reload

```bash
sudo ln -s /etc/nginx/sites-available/psebbatch3 /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
curl http://localhost/
```

Expected: `syntax is ok` / `test is successful`, and the app's response (`Welcome to Node.js and Express!`).

### 2.4 Gotcha: `502 Bad Gateway`

Nginx is fine, but nothing is listening on port 3000. Typical signs: `sudo ss -tlnp | grep node` prints nothing, and `pm2 status` is empty or shows `errored`.

```bash
pm2 status
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
pm2 logs psebbatch3 --lines 30
sudo ss -tlnp | grep node
```

---

## Part 3: Add App 2 on port 3001 under `/app2/`

### 3.1 Create App 2

```bash
mkdir -p ~/project/app2
cd ~/project/app2
npm init -y
npm install express
nano app.js
```

```js
const express = require('express');
const app = express();
const PORT = 3001;

app.get('/', (req, res) => {
  res.send('App 2 is running (port 3001)');
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.listen(PORT, '127.0.0.1', () => {
  console.log(`App 2 is running on http://127.0.0.1:${PORT}`);
});
```

Binding to `127.0.0.1` keeps port 3001 private to the VM.

### 3.2 Start it with PM2

```bash
cd ~/project/app2
pm2 start app.js --name app2
pm2 status
curl http://127.0.0.1:3001
```

Both `psebbatch3` and `app2` must be `online`. If only `app2` is listed, start the other one:

```bash
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
```

### 3.3 Route `/app2/` through Nginx

Replace the whole config:

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

```nginx
server {
    listen 80;
    server_name _;

    location = /app2 {
        return 301 /app2/;
    }

    location /app2/ {
        proxy_pass http://127.0.0.1:3001/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Key points:

- The **trailing `/`** in `proxy_pass http://127.0.0.1:3001/;` matters. It strips the `/app2/` prefix before the request reaches the app.
- `location = /app2` redirects `/app2` to `/app2/`. Without it, `/app2` falls through to App 1.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 3.4 Test

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3001
curl http://localhost/
curl http://localhost/app2/
```

| Command | Expected |
|---|---|
| `127.0.0.1:3000` | `Welcome to Node.js and Express!` |
| `127.0.0.1:3001` | `App 2 is running (port 3001)` |
| `localhost/` | `Welcome to Node.js and Express!` |
| `localhost/app2/` | `App 2 is running (port 3001)` |

> **Gotcha:** `curl http://localhost/` goes to **App 1 (port 3000)**, not App 2. If `/` returns 502 while App 2 is fine, the problem is App 1, not Nginx.
>
> **Sub-path caveat:** if App 2 serves HTML with absolute links (`/style.css`, `/login`), they will break under `/app2/` and hit App 1 instead. Use relative links, or give App 2 its own subdomain or port.

---

## Part 4: Bind both apps to localhost and lock down the NSG

### 4.1 App 2

```bash
cd ~/project/app2
sed -i "s/'0.0.0.0'/'127.0.0.1'/" app.js
grep -n "listen" app.js
pm2 restart app2
```

Expected: `app.listen(PORT, '127.0.0.1', () => {`

### 4.2 App 1

```bash
cd ~/project/psebbatch3
grep -n "listen" app.js
```

If the line is `app.listen(PORT, () => {` (no host), the app listens on all interfaces. Fix it:

```bash
sed -i "s/app.listen(PORT, () => {/app.listen(PORT, '127.0.0.1', () => {/" app.js
grep -n "listen" app.js
pm2 restart psebbatch3
```

If `sed` does not match (different spacing), edit the line by hand in `nano app.js`:

```js
app.listen(PORT, '127.0.0.1', () => {
```

### 4.3 Verify

```bash
sudo ss -tlnp | grep node
```

Expected:

```
LISTEN 0 511 127.0.0.1:3000 ...
LISTEN 0 511 127.0.0.1:3001 ...
```

If you see `*:3000` or `0.0.0.0:3001`, that app is still reachable from outside. Recheck its `listen` line.

### 4.4 Network Security Group (Portal)

VM, then **Network settings**, then **Inbound port rules**.

| Port | Action |
|---|---|
| 22 (SSH) | Keep |
| 80 (HTTP) | Keep (**required**) |
| 3000, 3001, 8080, any test rules | **Delete** |

**Do not touch the default rules** (priority 65000 and above). In particular, `65001 AllowAzureLoadBalancerInBound` is what lets the Load Balancer's health probe reach your VM.

> **Gotcha:** opening port `8080` does nothing here, because Nginx listens on **80**. Always open the port that something is actually listening on.

If `ufw` is active, allow Nginx:

```bash
sudo ufw status
sudo ufw allow 'Nginx Full'    # only if needed
```

---

## Part 5: Make PM2 survive reboots

Without this, a reboot or a stop/start empties PM2's process list, the apps do not come back, and Nginx returns **502**. The tell-tale sign is `pm2 status` printing "Spawning PM2 daemon" followed by an empty table.

### 5.1 Save the process list

```bash
pm2 status          # both apps online
pm2 save
```

If the list is empty:

```bash
pm2 resurrect
sleep 5
pm2 status
```

### 5.2 Create the systemd startup service

```bash
pm2 startup
```

PM2 prints a long command. **Copy that exact line and run it with `sudo`.** On Ubuntu with a global npm install it looks like this (use the line from your own output):

```bash
sudo env PATH=$PATH:/usr/bin /usr/local/lib/node_modules/pm2/bin/pm2 startup systemd -u azureuser --hp /home/azureuser
```

You should end with `[PM2] [v] Command successfully executed.` Then:

```bash
pm2 save
systemctl status pm2-azureuser --no-pager
```

Expected: `Loaded: ... enabled`. `Active: inactive (dead)` is fine at this point, because PM2 was started by hand, not by the service. The service takes over on the next boot.

> **Gotchas:**
> - If the printed line starts with `env PATH=...` and you forget `sudo`, PM2 just prints the instructions again and installs nothing.
> - A `sudo` prompt that says `Sorry, try again` means the password was wrong. Nothing is shown while you type; that is normal.
> - If `systemctl status` leaves you in a pager (`lines 1-24/24 (END)`), press `q`. Use `--no-pager` next time.

### 5.3 Reboot test (do not skip)

```bash
sudo reboot
```

After about 60 seconds, SSH back in:

```bash
uptime -p
systemctl status pm2-azureuser --no-pager
pm2 status
curl -sI http://localhost/ | head -1
curl -sI http://localhost/app2/ | head -1
```

| Check | Expected |
|---|---|
| `uptime -p` | Short (`up 1 minute`). Something like `up 2 hours` means **no reboot happened** |
| `pm2-azureuser` | `active (running)` |
| `pm2 status` | `psebbatch3` and `app2` both `online`, restarts `0` |
| curl | Both `HTTP/1.1 200 OK` |

Right after boot, the apps need 10 to 20 seconds before they listen. If you get a 502, wait 20 to 30 seconds and retry.

---

## Part 6: Add an `X-Served-By` header

This makes it obvious **which VM answered** when you test the Load Balancer.

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

Add this line right below `server_name _;`:

```nginx
    add_header X-Served-By $hostname always;
```

Final config (everything combined):

```nginx
server {
    listen 80;
    server_name _;
    add_header X-Served-By $hostname always;

    location = /app2 {
        return 301 /app2/;
    }

    location /app2/ {
        proxy_pass http://127.0.0.1:3001/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -sI http://localhost/ | grep -i x-served-by
curl -sI http://localhost/app2/ | grep -i x-served-by
```

Notes:

- **`always` is important.** Without it Nginx omits the header on error responses such as 502, which is exactly when you want to know which VM answered.
- Nginx lowercases the hostname, so `Dev` shows up as `dev` and `Dev2` as `dev2`.
- If you already added the line without `always`:

```bash
sudo sed -i 's/add_header X-Served-By \$hostname;/add_header X-Served-By $hostname always;/' /etc/nginx/sites-available/psebbatch3
grep -n "X-Served-By" /etc/nginx/sites-available/psebbatch3
sudo nginx -t && sudo systemctl reload nginx
```

> **Gotcha (typo):** a stray character such as `server_name _;i` makes `nginx -t` fail with `unknown directive`. Always run `sudo nginx -t` after editing.

---

## Part 7: Capture an image of `Dev`

> **Finish and test everything on `Dev` first, then capture.** The image contains the VM's disk (apps, PM2, Nginx config, the PM2 startup service). It does **not** contain NSG rules, which matters later.

### 7.1 Pre-capture checks on `Dev`

```bash
pm2 status                              # both online
pm2 save
systemctl is-enabled pm2-azureuser      # must print: enabled
grep -n "X-Served-By" /etc/nginx/sites-available/psebbatch3
```

If you capture before `pm2 startup` is done, the clone will boot with the apps stopped and you will have to repeat the startup steps on it.

### 7.2 Capture (Portal)

1. Open VM **`Dev`**, click **Capture**.
2. Choose **Share image to Azure compute gallery**.
3. **Do not** tick "Automatically delete this virtual machine after creating the image".
4. **Target Azure compute gallery:** create a new one (`test`).
5. **Operating system state:** **Specialized** (an exact clone; no deprovisioning needed).
6. **Target VM image definition:** create a new one (`new`, x64 Gen2). Fill in publisher, offer and SKU as you like.
7. **Version number:** for example `1.0.0`.
8. Leave replication at the default (1 replica, same region).
9. **Review + create**, then **Create**. It takes roughly 5 to 15 minutes.

A Specialized clone keeps the original VM's **user, password/SSH settings and hostname**. You will fix the hostname in Part 9.

> Do **not** run `sudo waagent -deprovision+user -force` for a Specialized image. It removes the login user. That command is only for **Generalized** images.

### 7.3 Find the image later

Portal search: **Azure compute galleries**, then `test`, then **Definitions**, then `new`, then **Versions**. The version's **Provisioning state** should be `Succeeded`.

---

## Part 8: Create `Dev2` from the image

Open the gallery, then `test`, `new`, the version, and click **Create VM**.

### 8.1 Basics tab

| Field | Value |
|---|---|
| Resource group | `ONE` |
| Virtual machine name | `Dev2` |
| Region | East US 2 |
| Availability options | Availability zone |
| **Availability zone** | **Zone 3** (`Dev` is in Zone 1) |
| Security type | Trusted launch (leave the default) |
| Image | `new - x64 Gen2` |
| Size | `Standard_D2alds_v6` (same as `Dev`) |

You can see which zone `Dev` is in on its **Overview** page (for example "East US 2 (Zone 1)").

> **Gotcha (size not available in a zone):** picking Zone 2 gave `This size is not available in zone 2. Zones '1, 3' are supported.` Zone 3 solved it and also put the two VMs in different zones. For a Load Balancer the zones do not have to match; different zones simply protect you if one data center has a problem.

### 8.2 Networking tab (the most important tab)

| Field | Value |
|---|---|
| **Virtual network** | **`vnet-eastus2-2`** (the **existing** VNet that `Dev` uses) |
| Subnet | `snet-eastus2-1` |
| Public IP | Create new |
| NIC network security group | Basic |
| Public inbound ports | Allow selected ports |
| Select inbound ports | **HTTP (80)** and **SSH (22)** |

Before you click **Create**, check the Review page and confirm the virtual network is `vnet-eastus2-2` and the subnet is `snet-eastus2-1`.

### 8.3 Gotcha: Azure creates a new VNet by default

When you create a VM from an image, the Networking tab defaults to a **new** VNet. That happened twice, producing VMs in `vnet-eastus2-3` and `vnet-eastus2-4`, while `Dev` is in `vnet-eastus2-2`.

This is a real problem because:

- A Standard Load Balancer's NIC-based backend pool only accepts VMs from **its own VNet**.
- A VM's VNet **cannot be changed** after creation.
- VNet peering does **not** make a VM from another VNet eligible for the backend pool.

So the fix is to delete the misplaced VM and create it again from the image, this time choosing the existing VNet by hand.

### 8.4 Verify after creation

Compare both VMs on their **Overview** pages:

| | `Dev` | `Dev2` |
|---|---|---|
| Status | Running | Running |
| Zone | 1 | 3 |
| Virtual network / subnet | `vnet-eastus2-2/snet-eastus2-1` | `vnet-eastus2-2/snet-eastus2-1` |
| Size | Standard D2alds v6 | Standard D2alds v6 |

---

## Part 9: Configure `Dev2` and fix its NSG

### 9.1 SSH in

```bash
ssh azureuser@<DEV2_PUBLIC_IP>
```

The **password is the same as on `Dev`** (a Specialized clone keeps the user and password).

> Both VMs have similar prompts. Run `hostname` before important commands to be sure which VM you are on. In a new session the `Dev2` prompt reads `azureuser@dev2`.

### 9.2 Change the hostname

A clone boots with the original hostname:

```bash
hostname
sudo hostnamectl set-hostname dev2
hostname
```

It should print `dev2`. Log in again to see it in the prompt. You do not need to edit `/etc/hosts` (on these Azure images there is no `127.0.1.1` line, and nothing breaks without it).

### 9.3 Check the apps

```bash
pm2 status
```

If the table is empty ("Spawning PM2 daemon"):

```bash
pm2 resurrect
sleep 5
pm2 status
curl http://localhost/
curl http://localhost/app2/
```

Running `curl` immediately after `resurrect` can return 502, because the apps have only just started. Give them a few seconds.

### 9.4 Startup service

```bash
systemctl is-enabled pm2-azureuser
```

If it prints `enabled`, you are done. Otherwise:

```bash
pm2 save
pm2 startup
# run the printed "sudo env PATH=..." line with sudo
pm2 save
```

### 9.5 Header check and reboot test

```bash
grep -n "X-Served-By" /etc/nginx/sites-available/psebbatch3
sudo nginx -t && sudo systemctl reload nginx
curl -sI http://localhost/ | grep -iE "HTTP|x-served-by"
```

Expected: `200 OK` and `X-Served-By: dev2`. Then run the full reboot test from Part 5.3 on `Dev2` too.

### 9.6 Add the missing port 80 rule to `Dev2-nsg` (very important)

NSG rules are **not** part of the image. When `Dev2` was created, HTTP (80) did not get selected, so `Dev2-nsg` contained only SSH and the default rules.

What this looks like in practice:

- The Load Balancer's health probe is allowed in by `65001 AllowAzureLoadBalancerInBound`, so `Dev2` shows as **Up**.
- Real internet traffic hits `65500 DenyAllInBound` and is **dropped**.
- Result: in a test loop through the Load Balancer, only `dev` ever answered and the remaining requests timed out.

Fix: `Dev2`, then **Network settings**, then **Create port rule**, then **Inbound port rule**:

| Field | Value |
|---|---|
| Source | Any |
| Source port ranges | `*` |
| Destination | Any |
| Service | HTTP (or Custom) |
| Destination port ranges | `80` |
| Protocol | TCP |
| Action | Allow |
| Priority | `310` |
| Name | `allow-http-80` |

Wait about a minute, then test from your laptop:

```bash
curl -sI -m 5 http://<DEV2_PUBLIC_IP>/ | grep -iE "HTTP|x-served-by"
```

You should get `HTTP/1.1 200 OK` and `X-Served-By: dev2`.

Both NSGs should now match:

| Rule | `Dev-nsg` | `Dev2-nsg` |
|---|---|---|
| 22 SSH | Allow | Allow |
| 80 HTTP | Allow (310) | Allow (310) |
| 65000 / 65001 / 65500 | default | default |

---

## Part 10: Create the Standard Load Balancer

### 10.1 Pick the right type

Portal, then **Load balancers**, then **Create**, then **Standard Load balancer**.

> **Gotcha:** the menu also offers **Gateway Load balancer**. That is for network appliances such as firewalls, not for spreading web traffic across VMs. Choose **Standard**.

### 10.2 Basics

| Field | Value |
|---|---|
| Resource group | `ONE` |
| Name | `psebb-lb` |
| Region | East US 2 |
| SKU | **Standard** |
| Type | **Public** |
| Tier | Regional |

### 10.3 Frontend IP configuration

**Add a frontend IP configuration**:

| Field | Value |
|---|---|
| Name | `psebb-frontend` |
| IP version | IPv4 |
| IP type | IP address |
| Public IP address | **Create new**: name `psebb-lb-ip`, SKU **Standard**, assignment **Static** |
| Gateway Load balancer | None |

Click **Save** to close the side panel. The static IP will not change when you stop and start your VMs.

### 10.4 Backend pool

Create this first, because the rule needs a pool to point at:

| Field | Value |
|---|---|
| Name | `psebb-pool` |
| Virtual network | `vnet-eastus2-2` |
| Backend Pool Configuration | **NIC** |
| IP configurations | Tick **`Dev` and `Dev2`** |

If `Dev2` is missing from the list, it is in a different VNet (see Part 8.3).

### 10.5 Load balancing rule

> The wizard's tab order is: Basics, Frontend IP configuration, Backend pools, **Inbound rules**, Outbound rules, Tags, Review + create. If you are inside a side panel, save it first to get back to the tabs.

**Add a load balancing rule**:

| Field | Value |
|---|---|
| Name | `http-rule` |
| IP version | IPv4 |
| Frontend IP address | `psebb-frontend` |
| Backend pool | `psebb-pool` |
| Protocol | TCP |
| Port | `80` |
| Backend port | `80` |
| **Health probe** | **Create new**: name `http-probe`, protocol **HTTP**, port `80`, path `/`, interval `5` |
| Session persistence | None |
| Idle timeout | 4 minutes |
| Enable TCP Reset | Unchecked |
| Enable Floating IP | **Unchecked** (disabled) |
| Outbound SNAT | **(Recommended) Use outbound rules** (the default) |

About the SNAT option: it only affects traffic that leaves your VMs for the internet (`apt`, `npm`, and so on). Both VMs have their own public IP, so outbound access keeps working. If you later remove the VMs' public IPs, you will need an explicit **Outbound rule** on the Load Balancer.

### 10.6 Review and create

Click **Review + create**, wait for "Validation passed", then **Create**. The review page should show: Standard, Public, Regional, East US 2, `psebb-frontend`, `psebb-pool`, `http-rule`, `http-probe`, and no outbound rules.

### 10.7 The health probe must be HTTP, not TCP

After the Load Balancer is created, open **Health probes**. In this build the probe came out as **TCP**.

**Why TCP is not good enough:** a TCP probe only checks that port 80 accepts connections. Port 80 is **Nginx**, and Nginx keeps running even when the Node app behind it has crashed. The Load Balancer would keep sending users to that VM, and they would get 502s. An **HTTP probe on `/`** expects a `200 OK`, so a VM whose app is down is taken out of rotation automatically. That is the whole point of failover.

Fix: Load Balancer, then **Health probes**, then `http-probe`:

- **Protocol:** HTTP
- **Path:** `/` (a new field appears after you switch to HTTP)
- **Port:** `80`, **Interval:** `5`
- **Save**

If the protocol cannot be edited in your portal version, create `http-probe-2` (HTTP, 80, `/`, 5), switch `http-rule` to use it under **Load balancing rules**, then delete the old probe.

### 10.8 Verify

1. **Backend pools** → `psebb-pool` lists `Dev` and `Dev2`.
2. **Resource visualizer** should show:

   ```
   psebb-frontend -> http-rule -> psebb-pool -> Dev
                                             -> Dev2
   ```

   A `?` badge on the VMs only means the health state is not known yet. It is not an error.
3. **Load balancing rules** → `http-rule` → **Health status → View details** should show both VMs as `Up`.
4. Optional: **Monitoring → Metrics**, metric `Health Probe Status`, aggregation `Avg`, split by `Backend IP Address` (100 means Up, 0 means Down). On a brand-new Load Balancer the metric list may say "No results found" for several minutes. That is normal; the curl test below is faster.

---

## Part 11: Test and failover

### 11.1 Load balancing test (from your laptop)

**Git Bash / WSL / macOS / Linux:**

```bash
for i in {1..10}; do curl -sI -m 5 http://<LB_PUBLIC_IP>/ | grep -i x-served-by; done
```

**PowerShell:**

```powershell
1..10 | ForEach-Object { curl.exe -sI -m 5 http://<LB_PUBLIC_IP>/ | Select-String -Pattern "x-served-by" }
```

Expected: `dev` and `dev2` alternating, for example:

```
X-Served-By: dev2
X-Served-By: dev
X-Served-By: dev2
X-Served-By: dev
...
```

Also open `http://<LB_PUBLIC_IP>/` and `http://<LB_PUBLIC_IP>/app2/` in a browser.

> Refreshing one browser tab often keeps hitting the same VM, because the Load Balancer distributes by connection (5-tuple hash). A `curl` loop opens a new connection every time, so it is the right way to test.

To see the status code of each request:

```bash
for i in {1..10}; do curl -sI -m 5 -w "code=%{http_code}\n" http://<LB_PUBLIC_IP>/ | grep -iE "x-served-by|code="; done
```

`code=000` means a timeout.

### 11.2 Failover test

1. On `Dev`, stop App 1:

   ```bash
   pm2 stop psebbatch3
   ```

2. Wait about 10 to 15 seconds for the probe to mark `Dev` as down, then run the loop again. Only `dev2` should answer.
3. Bring it back:

   ```bash
   pm2 start psebbatch3
   ```

   After another 10 to 15 seconds both `dev` and `dev2` should answer again.

> The health probe only checks `/` (App 1). If only `app2` goes down, the Load Balancer will not notice and `/app2/` may return errors. Add a second probe/rule or external monitoring if you need that.

### 11.3 Test each VM directly (bypassing the Load Balancer)

```bash
curl -sI -m 5 http://<DEV_PUBLIC_IP>/  | grep -iE "HTTP|x-served-by"
curl -sI -m 5 http://<DEV2_PUBLIC_IP>/ | grep -iE "HTTP|x-served-by"
```

Each should return `200 OK` with its own header. If one times out, check that VM's NSG for port 80 (Part 9.6).

---

## Part 12: Stop/start VMs, cost and cleanup

### 12.1 After stopping and starting the VMs

1. Wait 1 to 2 minutes after the VMs show **Running**.
2. Look up each VM's public IP again on its Overview page (it can change). The Load Balancer's static IP stays the same.
3. SSH in and verify:

```bash
hostname
systemctl status pm2-azureuser --no-pager
pm2 status
curl -sI http://localhost/ | grep -iE "HTTP|x-served-by"
curl -sI http://localhost/app2/ | head -1
```

If Part 5 was done correctly, the apps come back by themselves and there is nothing to fix.

### 12.2 Cost

A **stopped (deallocated)** VM does not bill for compute, but these keep billing: the **Standard Load Balancer**, **public IPs**, **managed disks** and the **gallery image**. If you are done experimenting, delete the Load Balancer and the extra resources.

### 12.3 Cleanup

After the Load Balancer test passes, delete leftovers from any misplaced VMs: the VM itself (with its NIC, public IP and OS disk), its NSG, and the unused VNets (`vnet-eastus2-3`, `vnet-eastus2-4`) once nothing uses them. Keep `Dev` and `Dev2`.

---

## Part 13: Troubleshooting table

### PM2 and the apps

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `Script already launched, add -f option` | A process with that name is already registered | `pm2 restart <name>`, or `pm2 delete <name>` then `pm2 start` again. Avoid `-f` |
| 2 | `pm2 status` is empty, "Spawning PM2 daemon" | The process list was lost (reboot or stop/start without `pm2 startup`) | `pm2 resurrect` (or start the apps by hand), then Part 5 |
| 3 | 502 immediately after `pm2 resurrect` | Apps started a second ago and are not listening yet | `sleep 5` to `sleep 10`, then retry |
| 4 | `pm2 startup` prints instructions but no service is installed | The `sudo env PATH=...` line was run without `sudo` | Run the whole line with `sudo`; look for `Command successfully executed` |
| 5 | `sudo` says `Sorry, try again` | Wrong password | A Specialized clone uses the same password as the source VM. Nothing is echoed while typing |
| 6 | `pm2-azureuser` shows `inactive (dead)` | PM2 was started manually, not by the service | Fine as long as it is `enabled`. The real test is after a reboot |
| 7 | Service `inactive` and `uptime -p` says hours | The VM was never rebooted | `sudo reboot`, then check `uptime -p` is short |
| 8 | Stuck at `lines 1-24/24 (END)` | `systemctl status` opened a pager | Press `q`; use `--no-pager` |
| 9 | `ss -tlnp \| grep node` prints nothing | No Node process is running | `pm2 status`, `pm2 logs`, `pm2 resurrect` |
| 10 | `EADDRINUSE` | The port is already taken | `sudo ss -tlnp \| grep <port>`, check `pm2 status`, remove duplicates |
| 11 | `Command 'url' not found` | Typo: the `c` of `curl` was lost | Type `curl` |

### Nginx

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 12 | `502 Bad Gateway` | Nginx is fine, nothing listens on the target port | See #2 and #9. `/` goes to 3000, `/app2/` to 3001 |
| 13 | `nginx -t` fails with `unknown directive "i"` | Stray character in the config (`server_name _;i`) | Remove it and rerun `sudo nginx -t` |
| 14 | `nginx -t` OK but header missing | Not reloaded, or the line is outside `server { }` | `grep -n "X-Served-By" ...`, then `sudo systemctl reload nginx` |
| 15 | Header present only sometimes | No `always`, so error responses omit it | `add_header X-Served-By $hostname always;` |
| 16 | Header shows `dev`, not `Dev` | Nginx lowercases `$hostname` | Expected behavior |
| 17 | `ln: File exists` | Symlink already created | Harmless, continue with `sudo nginx -t` |
| 18 | Default "Welcome to nginx" page | Default site still enabled | `sudo rm /etc/nginx/sites-enabled/default` and reload |
| 19 | `/app2/` returns 404 or `Cannot GET` | Missing trailing `/` in `proxy_pass`, or wrong location order | Compare with the config in Part 3.3 |
| 20 | `/app2/` loads but CSS/links are broken | Absolute paths in the app's HTML | Relative links, or a separate subdomain/port |

### Azure VM and networking

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 21 | `This size is not available in zone 2` | `Standard_D2alds_v6` is not offered in that zone | Pick Zone 1 or 3 |
| 22 | VM from the image landed in a new VNet | "Create new VNet" is the default on the Networking tab | Delete the VM and recreate it, choosing the existing `vnet-eastus2-2`. A VM's VNet cannot be changed, and peering does not help the LB pool |
| 23 | `Dev2` missing from the backend pool list | It is in a different VNet | Same as #22 |
| 24 | Both VMs report hostname `Dev` | Specialized clones keep the source hostname | `sudo hostnamectl set-hostname dev2` |
| 25 | Opened port 8080, nothing changed | Nginx listens on 80 | Open 80, remove 8080 |
| 26 | `Dev2` times out from outside but `curl` works inside | `Dev2-nsg` has no port 80 rule (NSGs are not in the image) | Part 9.6 |
| 27 | Warning triangle on the SSH rule | Source is `Any` | Restrict the source to your own IP |
| 28 | `grep "127.0.1.1" /etc/hosts` is empty | The line does not exist on this Azure image | Nothing to do |

### Load Balancer

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 29 | Two options in the Create menu | Gateway LB is a different product | Choose **Standard Load balancer** |
| 30 | Only `dev` ever answers, other requests time out | `Dev2-nsg` lacks the port 80 rule (#26) | Part 9.6 |
| 31 | Probe shows `Tcp` | The wizard created a TCP probe | Switch to HTTP, port 80, path `/` (Part 10.7) |
| 32 | A VM with a dead app still receives traffic | TCP probe (Nginx still answers) | HTTP probe (Part 10.7) |
| 33 | Metrics: "No results found" | New Load Balancers take several minutes to publish metrics | Wait, or use the curl test |
| 34 | `?` badge on VMs in Resource visualizer | Health state not shown | Not an error; use **Health status → View details** or curl |
| 35 | Timeout on the LB IP | Backends `Down`, or port 80 blocked | Check **Health status**, run `curl -I http://localhost/` on each VM, check NSGs |
| 36 | `AllowAzureLoadBalancerInBound` was overridden | A Deny rule with priority below 65001 blocks probes | Default rules cannot be deleted; do not add a broader Deny with a lower number |

---

## Part 14: Command cheat sheet

### PM2

```bash
pm2 status                       # status of both apps
pm2 logs                         # all logs (Ctrl+C to leave)
pm2 logs app2 --lines 50
pm2 restart psebbatch3
pm2 restart app2
pm2 stop psebbatch3              # for the failover test
pm2 start psebbatch3
pm2 resurrect                    # restore the saved list
pm2 save                         # save the list (after adding/removing apps)
pm2 startup                      # then run the printed "sudo env PATH=..." line with sudo
```

### Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/nginx/access.log
```

### Ports and tests

```bash
sudo ss -tlnp | grep node
curl -sI http://localhost/ | grep -iE "HTTP|x-served-by"
curl -sI http://localhost/app2/ | head -1
```

### System

```bash
hostname
uptime -p
sudo hostnamectl set-hostname dev2
systemctl is-enabled pm2-azureuser
systemctl status pm2-azureuser --no-pager
sudo reboot
sudo ufw status
```

### Load Balancer test (from your laptop)

```bash
for i in {1..10}; do curl -sI -m 5 http://<LB_PUBLIC_IP>/ | grep -i x-served-by; done
```

---

## Part 15: Final checklist

### On each VM (`Dev` and `Dev2`)

- [ ] `hostname` is correct (`Dev` / `dev2`)
- [ ] `pm2 status`: `psebbatch3` and `app2` both `online`
- [ ] `sudo ss -tlnp | grep node`: `127.0.0.1:3000` and `127.0.0.1:3001`
- [ ] `sudo nginx -t` reports `syntax is ok`
- [ ] `curl -sI http://localhost/` returns `200 OK` with `dev` / `dev2`
- [ ] `curl -sI http://localhost/app2/` returns `200 OK`
- [ ] `systemctl is-enabled pm2-azureuser` prints `enabled`
- [ ] Reboot test passed (service `active (running)`, apps `online` on their own)

### In Azure

- [ ] `Dev` and `Dev2` are in the **same VNet** (`vnet-eastus2-2`) and subnet (`snet-eastus2-1`)
- [ ] `Dev` is in Zone 1, `Dev2` in Zone 3
- [ ] Both NSGs allow `22` and `80`; nothing opens `3000`, `3001` or `8080`
- [ ] Default rule `65001 AllowAzureLoadBalancerInBound` is intact
- [ ] `psebb-lb` is Standard and Public, with a **Static** frontend IP
- [ ] `psebb-pool` contains both `Dev` and `Dev2`
- [ ] `http-rule` is TCP 80 to 80, Floating IP disabled
- [ ] Health probe is **HTTP**, port 80, path `/`, interval 5 (not TCP)

### Tests

- [ ] The curl loop against the LB IP shows both `dev` and `dev2`, with no `code=000`
- [ ] `http://<LB_PUBLIC_IP>/` and `/app2/` open in a browser
- [ ] Failover: after `pm2 stop psebbatch3` on `Dev`, only `dev2` answers
- [ ] Failback: after `pm2 start psebbatch3`, both answer again
- [ ] Ports `3000` and `3001` are **not** reachable from outside

### Cleanup

- [ ] Misplaced VMs, their NSGs and unused VNets are deleted

---

## Part 16: Security and next steps

1. **Restrict SSH.** Port 22 with source `Any` shows a warning in the portal. Change the source to your own public IP on both NSGs.
2. **Deploy to both VMs.** A code change has to reach `Dev` and `Dev2` (for example `git pull` and `pm2 restart <name>` on each), or the two will run different versions.
3. **Keep the apps stateless.** Local files, uploads and in-memory sessions live on one VM only. Use a shared database or storage. If you need sticky sessions, set **Session persistence** on the rule to `Source IP`.
4. **Monitor App 2 as well.** The probe only checks `/`. Add another probe and rule, or an external uptime check, if `/app2/` matters.
5. **HTTPS.** Let's Encrypt issues certificates for domain names, not bare IPs. Point a domain's A record at the Load Balancer IP, open `443` in the NSGs, and install a certificate on both VMs (or terminate TLS on Application Gateway).
6. **Back up and version your image.** Take disk snapshots or enable Azure Backup. When you change the setup, run `pm2 save` and capture a new image version (for example `1.0.1`) before creating more clones.
7. **Mind the bill.** A Standard Load Balancer, public IPs and disks keep costing money while the VMs are stopped.
8. **Scale out later.** The same image works for a third VM, or for a Virtual Machine Scale Set if you want autoscaling.

---

*Tested on Ubuntu 24.04, Nginx 1.24, PM2 7.x and Azure Standard Load Balancer in East US 2.*
