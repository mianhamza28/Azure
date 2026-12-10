# Azure par 2 VMs + PM2 + Nginx + Standard Load Balancer (Complete Guide)

Ye guide aap ke asal setup ke mutabiq hai: **Dev** aur **Dev2** do VMs, har VM par 2 Node apps (PM2 se), Nginx reverse proxy, aur Azure **Standard Load Balancer** jo dono VMs mein traffic baanta hai.

> **Screenshots:** guide ke saath `screenshots/` folder hai. `.md` file aur `screenshots/` folder **ek hi jagah** rakhein (zip extract karein), tab images dikhengi.
> **IPs:** neeche likhi public IPs us waqt ki hain jab screenshots liye gaye. VM stop/start ke baad VM ki public IP badal sakti hai. **Load Balancer ki IP Static hai, wo nahi badalti.**

---

## Fehrist (Index)

1. [Final setup ek nazar mein](#1-final-setup-ek-nazar-mein)
2. [Part 1: VM `Dev` par App 1 ko PM2 se chalana](#part-1-vm-dev-par-app-1-ko-pm2-se-chalana)
3. [Part 2: Nginx reverse proxy](#part-2-nginx-reverse-proxy)
4. [Part 3: App 2 (port 3001) aur `/app2/` path](#part-3-app-2-port-3001-aur-app2-path)
5. [Part 4: Dono apps sirf localhost par + NSG](#part-4-dono-apps-sirf-localhost-par--nsg)
6. [Part 5: PM2 startup (reboot ke baad khud chalna)](#part-5-pm2-startup-reboot-ke-baad-khud-chalna)
7. [Part 6: Nginx header `X-Served-By`](#part-6-nginx-header-x-served-by)
8. [Part 7: Dev ki Image (Capture)](#part-7-dev-ki-image-capture)
9. [Part 8: Image se `Dev2` banana (Zone, Size, VNet)](#part-8-image-se-dev2-banana-zone-size-vnet)
10. [Part 9: Dev2 par setup aur NSG](#part-9-dev2-par-setup-aur-nsg)
11. [Part 10: Standard Load Balancer banana](#part-10-standard-load-balancer-banana)
12. [Part 11: Test aur Failover](#part-11-test-aur-failover)
13. [Part 12: VMs stop/start, Cost, Safai](#part-12-vms-stopstart-cost-safai)
14. [Part 13: Errors aur Solutions (Troubleshooting)](#part-13-errors-aur-solutions-troubleshooting)
15. [Part 14: Commands Cheat Sheet](#part-14-commands-cheat-sheet)
16. [Part 15: Final Checklist](#part-15-final-checklist)
17. [Part 16: Security aur aage ke kaam](#part-16-security-aur-aage-ke-kaam)

---

## 1. Final setup ek nazar mein

```
                    Internet
                        |
        http://20.7.109.147   (psebb-lb-ip, Static)
                        |
              +---------------------+
              |   Load Balancer     |   psebb-lb (Standard, Public)
              |  rule: TCP 80 -> 80 |   probe: HTTP :80 path /
              +---------------------+
                 |               |
         +-------+--+         +--+-------+
         |   Dev    |         |   Dev2   |
         | Zone 1   |         | Zone 3   |
         | Nginx:80 |         | Nginx:80 |
         +-+------+-+         +-+------+-+
           |      |             |      |
      127.0.0.1  127.0.0.1   127.0.0.1  127.0.0.1
        :3000    :3001         :3000    :3001
     psebbatch3  app2        psebbatch3  app2
```

### Resources ki list

| Cheez | Naam / Value |
|---|---|
| Subscription | My Subscription |
| Resource group | `ONE` (Azure mein `one` bhi dikhta hai, ek hi hai) |
| Region | East US 2 |
| VM 1 | **`Dev`**, Zone 1, Ubuntu 24.04, `Standard_D2alds_v6` (2 vCPU, 4 GiB) |
| VM 2 | **`Dev2`**, Zone 3, same image aur same size |
| VM user | `azureuser` |
| Virtual network | `vnet-eastus2-2`, subnet `snet-eastus2-1` (**dono VMs isi mein**) |
| NSG | `Dev-nsg` (Dev), `Dev2-nsg` (Dev2) |
| Public IP (us waqt) | Dev `172.210.240.170`, Dev2 `57.162.16.243` |
| Compute gallery / image definition | gallery `test`, image definition `new` (x64 Gen2), Specialized |
| Load Balancer | `psebb-lb` (Standard, Public, Regional) |
| LB Frontend | `psebb-frontend`, public IP `psebb-lb-ip` = **`20.7.109.147`** (Static) |
| LB Backend pool | `psebb-pool` (NIC: `Dev` aur `Dev2`) |
| LB Rule | `http-rule`: TCP 80 -> 80 |
| LB Health probe | `http-probe`: **HTTP**, port 80, path `/`, interval 5 sec |

### Apps ki list (har VM par same)

| App | Folder | Port | PM2 naam | URL (Nginx ke zariye) |
|---|---|---|---|---|
| App 1 | `~/project/psebbatch3` | 3000 | `psebbatch3` | `http://<IP>/` |
| App 2 | `~/project/app2` | 3001 | `app2` | `http://<IP>/app2/` |

### Ek zaroori baat: purani galtiyon ki kahani

Setup banate hue 2 VMs galat VNet mein ban gayi thin (`Dev9` aur pehla `Dev2`). Is guide mein wo steps sahi tarteeb mein hain, aur galti wali jagah **"Dikkat"** ke nishan se likhi hai.

---

## Part 1: VM `Dev` par App 1 ko PM2 se chalana

> Saari commands **VM ke andar terminal** (SSH / PuTTY) mein chalti hain, Azure portal mein nahi.

### 1.1 Folder check karein

```bash
cd ~/project/psebbatch3
ls
```

Expected: `app.js  node_modules  package-lock.json  package.json`

![Project folder ls](screenshots/01-project-folder-ls.png)

> `node_modules` maujood hai, yani `npm install` ho chuka hai.

### 1.2 PM2 install karein (agar nahi hai)

```bash
sudo npm install -g pm2
```

### 1.3 App start karein

```bash
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
pm2 status
pm2 logs psebbatch3 --lines 30
```

Logs mein `Server is running on http://localhost:3000` aana chahiye. `Ctrl+C` se logs se bahar niklein, isse app band nahi hoti.

![pm2 status online](screenshots/03-pm2-status-online.png)

### 1.4 Agar ye error aaye: `Script already launched`

![Script already launched](screenshots/02-pm2-script-already-launched.png)

**Matlab:** is naam ka process PM2 mein pehle se hai.

```bash
pm2 status                       # dekhein, psebbatch3 pehle se hai
pm2 restart psebbatch3           # ya
pm2 delete psebbatch3 && pm2 start app.js --name psebbatch3
```

`-f` option na use karein, isse duplicate process ban jata hai.

### 1.5 Port confirm karein

```bash
sudo ss -tlnp | grep node
```

Expected: `:3000` par `node` LISTEN kare.

![pm2 start, logs aur ss](screenshots/05-pm2-start-logs-port3000.png)

---

## Part 2: Nginx reverse proxy

**Maqsad:** bahar se sirf port **80** khula rahe, aur Nginx andar se app (port 3000) ko request bheje.

### 2.1 Install

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
```

### 2.2 Config file banayein

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

Ye paste karein (`Ctrl+O`, Enter, `Ctrl+X` se save):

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

### 2.3 Enable karein, default site hatayein, test karein

```bash
sudo ln -s /etc/nginx/sites-available/psebbatch3 /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
curl http://localhost/
```

Expected: `nginx -t` mein `syntax is ok` aur `test is successful`; curl se `Welcome to Node.js and Express!`.

### 2.4 Agar `502 Bad Gateway` aaye

![502 aur node process nahi](screenshots/04-nginx-502-no-node-process.png)

**Matlab:** Nginx theek hai, lekin port 3000 par app nahi chal rahi. Is screenshot mein `ss -tlnp | grep node` ka output **khali** tha, aur `pm2 logs` ne "Spawning PM2 daemon" likha, yani PM2 ki list khali thi.

```bash
pm2 status                       # list khali ho to app dobara start karein
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
pm2 logs psebbatch3 --lines 30
sudo ss -tlnp | grep node
```

---

## Part 3: App 2 (port 3001) aur `/app2/` path

### 3.1 App 2 banayein

```bash
mkdir -p ~/project/app2
cd ~/project/app2
npm init -y
npm install express
nano app.js
```

`app.js`:

```js
const express = require('express');
const app = express();
const PORT = 3001;

app.get('/', (req, res) => {
  res.send('App 2 chal rahi hai (port 3001)');
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.listen(PORT, '127.0.0.1', () => {
  console.log(`App 2 is running on http://127.0.0.1:${PORT}`);
});
```

`'127.0.0.1'` is liye hai ke port 3001 sirf VM ke andar rahe.

### 3.2 PM2 se start

```bash
cd ~/project/app2
pm2 start app.js --name app2
pm2 status
curl http://127.0.0.1:3001
```

### 3.3 Dono apps PM2 mein hon

Agar `pm2 status` mein sirf `app2` ho aur `psebbatch3` na ho:

![Sirf app2 PM2 mein, psebbatch3 dobara start](screenshots/07-pm2-status-only-app2.png)

```bash
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
```

### 3.4 Nginx mein `/app2/` ka path add karein

Pura config badal dein:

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

**Zaroori nuktay:**

- `proxy_pass http://127.0.0.1:3001/;` ke aakhir ka **`/` zaroori** hai (ye `/app2/` ka hissa hata kar app ko request bhejta hai).
- `location = /app2` wala block `/app2` ko `/app2/` par redirect karta hai.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 3.5 Test

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3001
curl http://localhost/
curl http://localhost/app2/
```

| Command | Expected |
|---|---|
| `127.0.0.1:3000` | `Welcome to Node.js and Express!` |
| `127.0.0.1:3001` | `App 2 chal rahi hai (port 3001)` |
| `localhost/` | `Welcome to Node.js and Express!` |
| `localhost/app2/` | `App 2 chal rahi hai (port 3001)` |

### 3.6 `/` par 502 lekin app2 folder mein

Is screenshot mein `curl http://localhost/` ne 502 diya. Dhyan dein: **`/` pehli app (port 3000) ko jata hai**, app2 ko nahi. Wajah ye thi ke port 3000 wali `psebbatch3` PM2 mein nahi thi.

![curl 502 (root path)](screenshots/06-curl-502-app2-folder.png)

> **Dhyan:** agar App 2 ke HTML mein absolute links (`/style.css`, `/login`) hon to wo `/app2/` ke saath toot jate hain (kyunke wo root `/` par, yani App 1 par chale jate hain). Relative links (`style.css`) ya alag subdomain/port use karein.

---

## Part 4: Dono apps sirf localhost par + NSG

### 4.1 App 2

```bash
cd ~/project/app2
sed -i "s/'0.0.0.0'/'127.0.0.1'/" app.js
grep -n "listen" app.js
pm2 restart app2
```

Expected: `app.listen(PORT, '127.0.0.1', () => {`

### 4.2 App 1 (psebbatch3)

```bash
cd ~/project/psebbatch3
grep -n "listen" app.js
```

Agar `app.listen(PORT, () => {` likha ho (host nahi), to:

```bash
sed -i "s/app.listen(PORT, () => {/app.listen(PORT, '127.0.0.1', () => {/" app.js
grep -n "listen" app.js
pm2 restart psebbatch3
```

Agar `sed` match na kare (spacing alag), to `nano app.js` se line haath se badal dein:

```js
app.listen(PORT, '127.0.0.1', () => {
```

### 4.3 Verify

```bash
sudo ss -tlnp | grep node
```

Expected (dono `127.0.0.1` par):

```
LISTEN 0 511 127.0.0.1:3000 ...
LISTEN 0 511 127.0.0.1:3001 ...
```

`*:3000` ya `0.0.0.0:3001` dikhe to wo app abhi bahar se bhi khuli hai, `listen` dobara check karein.

### 4.4 Azure NSG (Portal mein)

VM -> **Network settings** -> **Inbound port rules**.

| Port | Action |
|---|---|
| 22 (SSH) | Rakhein |
| 80 (HTTP) | Rakhein (**zaroori**) |
| 3000, 3001, 8080, test wali rules | **Delete** |

`Dev` ka NSG aisa dikhna chahiye (SSH 300, allow-Http 310, aur neeche default rules):

![Dev-nsg rules](screenshots/14-dev-nsg-rules.png)

**Default rules (priority 65000+) ko haath na lagayein.** In mein `65001 AllowAzureLoadBalancerInBound` Load Balancer ki health probe ke liye zaroori hai.

> **Dikkat (galat port):** ek baar port `8080` ki rule banane lage the. Nginx **80** par sun raha hai, 8080 par nahi, is liye 8080 kholne se kuch faida nahi. Hamesha **80** rakhein.
>
> ![Galat port 8080 wali rule](screenshots/12-nsg-add-rule-8080-wrong-port.png)

Ubuntu firewall (`ufw`) agar active ho to `Nginx Full` allow hona chahiye (Dev2 par aisa hi tha, theek hai):

```bash
sudo ufw status
sudo ufw allow 'Nginx Full'     # agar zaroorat ho
```

---

## Part 5: PM2 startup (reboot ke baad khud chalna)

**Is ke bina:** VM reboot/stop-start ke baad PM2 ki list khali ho jati hai, apps nahi chalti, aur Nginx **502** deta hai.

![Reboot ke baad PM2 khali, 502](screenshots/08-pm2-empty-after-restart-502.png)

(Is screenshot mein "Spawning PM2 daemon" aur khali table dikh rahi hai, jo galti ki nishani hai. Neeche `/app1/` test galat tha, `/app1/` ka koi route hi nahi, App 1 `/` par hai.)

### 5.1 Pehle apps chalayein aur list save karein

```bash
pm2 status                 # dono online hon
pm2 save
```

Agar list khali ho:

```bash
pm2 resurrect
sleep 5
pm2 status
```

### 5.2 Startup service banayein

```bash
pm2 startup
```

Output mein ek lambi line aayegi. **Wo puri line `sudo` ke saath copy karke chalayein.** Aap ki VMs par ye line thi (apni output wali hi copy karein):

```bash
sudo env PATH=$PATH:/usr/bin /usr/local/lib/node_modules/pm2/bin/pm2 startup systemd -u azureuser --hp /home/azureuser
```

Aakhir mein `[PM2] [v] Command successfully executed.` aana chahiye.

> **Aam galti:** line `sudo` ke bina chalane par PM2 sirf instruction dobara print kar deta hai aur service install nahi hoti. `env PATH=...` se shuru ho to `sudo` laga dein.
> **Password:** `sudo` password mangta hai. "Sorry, try again" ka matlab password galat tha. Type karte waqt kuch nazar nahi aata (normal hai).

Phir dobara save:

```bash
pm2 save
systemctl status pm2-azureuser --no-pager
```

Expected: `Loaded: ... enabled`. **`Active: inactive (dead)` abhi theek hai**, kyunke PM2 haath se start hua tha. Service agle boot par chalegi.

![pm2-azureuser enabled](screenshots/33-dev2-pm2-is-enabled.png)

### 5.3 Reboot test (zaroori)

```bash
sudo reboot
```

60 second baad dobara SSH karke:

```bash
uptime -p
systemctl status pm2-azureuser --no-pager
pm2 status
curl -sI http://localhost/ | head -1
curl -sI http://localhost/app2/ | head -1
```

**Pass hone ke liye:**

| Check | Expected |
|---|---|
| `uptime -p` | chhota time (`up 1 minute` jaisa), **`up 2 hours`** ka matlab reboot hua hi nahi |
| `pm2-azureuser` | **`active (running)`** |
| `pm2 status` | `psebbatch3` aur `app2` dono `online`, restarts `0` |
| curl | dono `HTTP/1.1 200 OK` |

Boot ke foran baad curl chalane par 502 aa sakta hai (apps ko port par aane mein 10 se 20 second lagte hain). 20 se 30 second ruk kar dobara chalayein.

Ye service ka ek achha output (`Dev9` ka, pehla kamyab reboot test):

![Service active running, apps online](screenshots/10-dev9-pm2-service-active.png)

> **Pager mein atak jaye** (`lines 1-24/24 (END)`): `q` dabayein. Aage se `--no-pager` use karein.

---

## Part 6: Nginx header `X-Served-By`

**Maqsad:** Load Balancer ke test mein pata chale ke jawab kaun si VM ne diya.

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

`server_name _;` ke neeche ye line add karein:

```nginx
    add_header X-Served-By $hostname always;
```

Pura final config (sab kuch ke saath):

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

![nginx -t ok](screenshots/27-nginx-t-ok-a.png)

**Nuktay:**

- `always` zaroori hai. Iske bina Nginx **502 par header nahi lagata**, aur app band hone par pata nahi chalta ke kis VM ne jawab diya.
- Header mein hostname **lowercase** aata hai: `Dev` ka `dev`, `Dev2` ka `dev2`.
- Agar `always` lagana reh gaya ho:

```bash
sudo sed -i 's/add_header X-Served-By \$hostname;/add_header X-Served-By $hostname always;/' /etc/nginx/sites-available/psebbatch3
grep -n "X-Served-By" /etc/nginx/sites-available/psebbatch3
sudo nginx -t && sudo systemctl reload nginx
```

### Header ka khali aana (masla) aur sahi hona

Ek VM par curl khali aaya (header gayab), doosri par `dev2` aaya. Khali wali VM par app band thi (502), aur `always` nahi laga tha.

![Header khali (502)](screenshots/29-curl-header-empty-502.png)
![Header `dev2` aa raha hai](screenshots/30-curl-header-dev2.png)
![grep se header line check](screenshots/31-grep-x-served-by.png)

> **Typo se bachein:** config mein `server_name _;i` (extra `i`) likhne se `nginx -t` error deta hai (`unknown directive`). Config paste karne ke baad `sudo nginx -t` zaroor chalayein.
> ![nginx -t successful](screenshots/28-nginx-t-ok-b.png)

---

## Part 7: Dev ki Image (Capture)

> **Pehle ye sab final karein, phir image lein.** Image mein sirf VM ki disk jati hai (apps, PM2, Nginx config, PM2 startup service). **NSG rules image mein nahi jate.**

### 7.1 Image se pehle `Dev` par

```bash
pm2 status                       # dono online
pm2 save
systemctl is-enabled pm2-azureuser      # enabled aana chahiye
grep -n "X-Served-By" /etc/nginx/sites-available/psebbatch3
```

Agar image bina `pm2 startup` ke li to clone par service nahi hogi aur apps band milengi (hamari Dev9/Dev2 par yahi hua, phir `pm2 resurrect` aur `pm2 startup` chalani padi).

### 7.2 Capture (Portal)

1. VM **`Dev`** kholein, upar **Capture**.
2. **Share image to Azure compute gallery** select karein.
3. **Automatically delete this virtual machine after creating the image:** **tick na karein** (Dev ko chalta rakhna hai).
4. **Target Azure compute gallery:** naya banayein (hamare case mein `test`).
5. **Operating system state:** **Specialized** (exact clone, `waagent` command ki zaroorat nahi).
6. **Target VM image definition:** naya (hamare case mein `new`, `x64 Gen2`). Publisher, Offer, SKU apne hisab se.
7. **Version number:** `1.0.0` (ya aise hi).
8. **Replication:** default (1 replica), region wahi.
9. **Review + create**, **Create**. 5 se 15 minute lagte hain.

Specialized image se bana VM **Dev ka user, password aur SSH settings** wahi rakhta hai, aur **hostname bhi wahi `Dev`** aata hai (isay Part 9 mein badalna hai).

> Dobara `sudo waagent -deprovision+user -force` **na chalayein** Specialized image ke liye. Isse Dev ka login hat jata hai. Ye command sirf Generalized image ke liye hai.

### 7.3 Image kahan dekhein

Portal search bar mein **Azure compute galleries** -> `test` -> **Definitions** (`new`) -> **Versions**. Wahan **Provisioning state: Succeeded** hona chahiye.

---

## Part 8: Image se `Dev2` banana (Zone, Size, VNet)

Gallery -> `test` -> `new` -> version -> **Create VM**.

### 8.1 Basics tab

| Field | Value |
|---|---|
| Resource group | `ONE` |
| Virtual machine name | **`Dev2`** |
| Region | East US 2 |
| Availability options | Availability zone |
| **Availability zone** | **Zone 3** (Dev Zone 1 mein hai) |
| Security type | Trusted launch (jaisa default hai) |
| Image | `new - x64 Gen2` |
| Size | `Standard_D2alds_v6` (Dev wali) |

![Create VM Basics (Dev2)](screenshots/17-create-vm-basics-dev2.png)

`Dev` kis zone mein hai ye uske Overview mein dekhein: **East US 2 (Zone 1)**.

![Dev overview: Zone 1](screenshots/18-dev-overview-zone1.png)

> **Dikkat (size zone 2 mein nahi):** Zone 2 chunne par error aaya: `This size is not available in zone 2. Zones '1, 3' are supported.` Isliye **Zone 3** chuna (alag zone, aur size bhi available).
>
> ![Zone 2 select hua](screenshots/19-dev2-zone2-selected.png)
> ![Size zone 2 mein nahi](screenshots/20-size-not-available-zone2.png)

Alag zone ka faida: ek data center mein masla aaye to doosri VM chalti rahe. LB ke liye same zone zaroori nahi.

### 8.2 Networking tab (sab se zaroori)

| Field | Value |
|---|---|
| **Virtual network** | **`vnet-eastus2-2`** (Dev wala, **existing**, naya nahi) |
| Subnet | `snet-eastus2-1` |
| Public IP | Create new |
| NIC network security group | Basic |
| Public inbound ports | Allow selected ports |
| Select inbound ports | **HTTP (80)** aur **SSH (22)** |

![Networking tab: vnet-eastus2-2](screenshots/23-create-vm-networking-vnet2.png)

**Create dabane se pehle Review page par** confirm karein: Virtual network `vnet-eastus2-2`, Subnet `snet-eastus2-1`.

![Review: vnet-eastus2-2](screenshots/24-review-networking-vnet2.png)

### 8.3 Dikkat: alag VNet ban gaya tha

Image se VM banate waqt Azure default mein **naya VNet** bana deta hai. Do baar aisa hua:

| VM | VNet | Nateeja |
|---|---|---|
| `Dev` | `vnet-eastus2-2` | theek |
| `Dev9` (pehla clone) | `vnet-eastus2-3` | **galat** |
| `Dev2` (pehli koshish) | `vnet-eastus2-4` | **galat** |
| `Dev2` (final) | `vnet-eastus2-2` | **theek** |

`Dev9` Portal mein (pehla clone, East US 2, Running):

![Dev9 VM Portal list mein](screenshots/09-dev9-first-clone-portal.png)

![Dev ka VNet: vnet-eastus2-2](screenshots/15-dev-network-settings-vnet2.png)
![Dev9 ka VNet: vnet-eastus2-3 (galat)](screenshots/16-dev9-network-settings-vnet3-wrong.png)
![Dev2 pehli koshish: vnet-eastus2-4 (galat)](screenshots/22-dev2-wrong-vnet4.png)

**Isko theek kyun nahi kar sakte:**

- Standard Load Balancer ke backend pool mein sirf wahi VMs aati hain jo LB ke **apne VNet** mein hon.
- **VM ka VNet baad mein badla nahi ja sakta**, aur **VNet peering se bhi LB pool ka masla hal nahi hota**.
- Is liye galat VNet wali VM **delete karke dobara banani** parti hai (image se, is baar VNet haath se chun kar).

**Banne ke baad check:**

![Dev ka Network settings](screenshots/21-dev-network-settings-vnet2.png)

Dono VMs ke **Overview** mein ye hona chahiye:

| | `Dev` | `Dev2` |
|---|---|---|
| Status | Running | Running |
| Zone | 1 | 3 |
| Virtual network/subnet | `vnet-eastus2-2/snet-eastus2-1` | `vnet-eastus2-2/snet-eastus2-1` |
| Size | Standard D2alds v6 | Standard D2alds v6 |

![Dev overview](screenshots/25-dev-overview-final.png)
![Dev2 overview](screenshots/26-dev2-overview-zone3.png)

---

## Part 9: Dev2 par setup aur NSG

### 9.1 SSH karein

Dev2 ki Public IP Portal mein Dev2 ke **Overview** par hai:

```bash
ssh azureuser@<Dev2-public-IP>
```

**Password wahi hai jo `Dev` ka hai** (Specialized image mein user aur password clone ho jate hain).

> **Dhyan:** Dono VMs ka prompt milta julta hota hai. Har command se pehle `hostname` se confirm karein ke aap kis VM par hain. Naye SSH session mein prompt `azureuser@dev2` dikhega.

### 9.2 Hostname badlein

Clone ka hostname `Dev` hi aata hai:

```bash
hostname
sudo hostnamectl set-hostname dev2
hostname
```

`dev2` aana chahiye. Naya naam prompt mein dekhne ke liye SSH dobara karein. `/etc/hosts` ko haath na lagayein (is VM mein `127.0.1.1` wali line hai hi nahi, aur is se koi masla nahi hota):

![/etc/hosts mein 127.0.1.1 nahi (theek hai)](screenshots/11-etc-hosts-grep-empty.png)

### 9.3 Apps check karein

```bash
pm2 status
```

Agar table khali ho ("Spawning PM2 daemon"):

![PM2 khali (Dev par bhi aisa hi hua tha)](screenshots/32-dev-pm2-empty-hostname.png)

```bash
pm2 resurrect
sleep 5
pm2 status
curl http://localhost/
curl http://localhost/app2/
```

> `resurrect` ke **foran baad** curl chalane par 502 aata hai (apps abhi `0s` uptime par hoti hain). `sleep 5` ya 5 se 10 second ruk kar dobara chalayein.

### 9.4 Startup service (agar nahi hai)

```bash
systemctl is-enabled pm2-azureuser
```

`enabled` aaye to theek. Warna:

```bash
pm2 save
pm2 startup
# jo "sudo env PATH=..." line aaye usay sudo ke saath chalayein
pm2 save
```

### 9.5 Header aur reboot test

```bash
grep -n "X-Served-By" /etc/nginx/sites-available/psebbatch3
```

Line `... $hostname always;` honi chahiye. Phir:

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sI http://localhost/ | grep -iE "HTTP|x-served-by"
```

`X-Served-By: dev2` aana chahiye. Phir `sudo reboot` aur Part 5.3 wala test (ye Dev2 par bhi pass hona chahiye).

### 9.6 **Dev2-nsg mein port 80 ki rule (bohat zaroori)**

Image mein NSG rules nahi jate. Dev2 banate waqt HTTP (80) select hone se reh gaya, aur `Dev2-nsg` mein sirf SSH aur default rules thi. Nateeja:

![Dev2-nsg: port 80 ki rule gayab](screenshots/44-dev2-nsg-missing-port80.png)

- LB ki health probe `65001 AllowAzureLoadBalancerInBound` se guzar jati hai, is liye Dev2 probe mein **Up** dikhti hai.
- Lekin asal user ka internet traffic `65500 DenyAllInBound` par **block** ho jata hai.
- Is liye LB ke test mein **sirf `dev` ke jawab aaye, `dev2` ka koi nahi** aur baqi requests timeout hui.

**Fix:** `Dev2` -> **Network settings** -> **Create port rule** -> **Inbound port rule**:

| Field | Value |
|---|---|
| Source | Any |
| Source port ranges | `*` |
| Destination | Any |
| Service | HTTP (ya Custom) |
| Destination port ranges | `80` |
| Protocol | TCP |
| Action | Allow |
| Priority | `310` |
| Name | `allow-http-80` |

**Add** dabayein, 1 minute ruken. Test (laptop se):

```bash
curl -sI -m 5 http://<Dev2-public-IP>/ | grep -iE "HTTP|x-served-by"
```

`HTTP/1.1 200 OK` aur `X-Served-By: dev2` aana chahiye.

Misaal ke liye, `Dev9-nsg` mein (jo VM banate waqt HTTP select karke bana tha) `allow-80` rule maujood thi:

![Dev9-nsg: SSH 300 aur allow-80 (310)](screenshots/13-dev9-nsg-rules.png)

Dono NSG ek jaise honi chahiye:

| Rule | Dev-nsg | Dev2-nsg |
|---|---|---|
| 22 SSH | Allow | Allow |
| 80 HTTP | Allow (`allow-Http`, 310) | Allow (`allow-http-80`, 310) |
| 65000 / 65001 / 65500 default | hain | hain |

---

## Part 10: Standard Load Balancer banana

### 10.1 Sahi type chunein

Portal -> **Load balancers** -> **Create** -> **Standard Load balancer**.

> **Dikkat:** **Gateway Load balancer nahi.** Gateway LB firewall jaise appliances ke liye hota hai, normal web traffic ke liye nahi.

![Create menu: Standard chunein, Gateway nahi](screenshots/34-create-standard-lb.png)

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
| Public IP address | **Create new** -> naam `psebb-lb-ip`, SKU **Standard**, Assignment **Static** |
| Gateway Load balancer | None |

![Frontend IP configuration](screenshots/35-add-frontend-ip.png)

Public IP banane ke baad **Save** dabayein. Ye IP (hamare case mein `20.7.109.147`) **Static** hai, VMs stop/start hone par bhi nahi badalti.

### 10.4 Backend pools

Pehle ye banayein (rule ke liye pool pehle chahiye):

| Field | Value |
|---|---|
| Name | `psebb-pool` |
| Virtual network | `vnet-eastus2-2` |
| Backend Pool Configuration | **NIC** |
| IP configurations | **`Dev` aur `Dev2` dono tick karein** |

Agar `Dev2` list mein nazar na aaye to wo **alag VNet mein hai** (Part 8.3 dekhein).

### 10.5 Inbound rules (Load balancing rule)

> **Tabs ka order:** Basics -> Frontend IP configuration -> Backend pools -> **Inbound rules** -> Outbound rules -> Tags -> Review + create. Agar aap side panel (jaise Add frontend IP) mein hon to tabs nazar nahi aate, pehle panel ko **Save** karein.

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
| **Health probe** | **Create new**: naam `http-probe`, Protocol **HTTP**, Port `80`, **Path `/`**, Interval `5` |
| Session persistence | None |
| Idle timeout | 4 minutes |
| Enable TCP Reset | unchecked |
| Enable Floating IP | **unchecked** (Disabled) |
| Outbound SNAT | **(Recommended) Use outbound rules** (jaisa default hai) |

![Rule ke neeche wale options](screenshots/36-lb-rule-snat-options.png)

**SNAT ke baare mein:** ye VMs ke bahar (internet) jane wale traffic ke liye hai (`apt`, `npm`). Dono VMs ki apni public IP hai, is liye outbound ka masla nahi hoga. Agar baad mein VMs se public IP hata dein, to LB mein alag **Outbound rule** banana parega.

### 10.6 Review + create

**Review + create** -> "Validation passed" -> **Create**. Review page par ye dikhna chahiye: Standard, Public, Regional, East US 2, `psebb-frontend`, `psebb-pool`, `http-rule`, `http-probe`, Outbound rules `None`.

### 10.7 **Health probe: HTTP hona zaroori hai (TCP nahi)**

LB banne ke baad probe check karein. Wizard ne probe **TCP** bana diya tha:

![Probe TCP tha (galat)](screenshots/37-health-probe-tcp-list.png)

**TCP probe kyun theek nahi:** TCP probe sirf ye dekhta hai ke port 80 khula hai. Port 80 par **Nginx** hota hai, jo Node app crash hone ke baad bhi chalta rehta hai. LB phir bhi VM ko `Up` samajh kar traffic bhejta rahega aur user ko `502` milega. **HTTP probe `/` par `200 OK` mangta hai**, is liye app band hone par VM khud LB se hat jati hai (yahi failover ka maqsad hai).

**Fix:** LB -> **Health probes** -> `http-probe` par click:

![Probe edit: protocol TCP](screenshots/38-health-probe-edit-tcp.png)

- **Protocol** -> **HTTP**
- **Path** (naya field aayega) -> `/`
- Port `80`, Interval `5`
- **Save**

![Probe ab HTTP hai](screenshots/40-health-probe-http-final.png)
![Probes ki list: Http, 80, /](screenshots/39-health-probe-http-list.png)

Agar protocol edit na ho sake: naya probe `http-probe-2` banayein (HTTP, 80, `/`, 5), **Load balancing rules** -> `http-rule` mein ye probe chunein, purana delete karein.

### 10.8 Banne ke baad verify

**1. Backend pool:** LB -> **Backend pools** -> `psebb-pool` mein `Dev` aur `Dev2` dono hon.

**2. Resource visualizer** (left menu): topology aisi honi chahiye:

```
psebb-frontend -> http-rule -> psebb-pool -> Dev
                                          -> Dev2
```

![LB topology: Dev aur Dev2 dono pool mein](screenshots/41-lb-resource-visualizer.png)

(Dev/Dev2 par `?` ka matlab "health abhi maloom nahi" hai, error nahi.)

**3. Load balancing rules** page:

![LB rules: http-rule, psebb-pool, http-probe](screenshots/43-lb-rules-page.png)

**Health status** column mein **View details** par click karein, dono VMs `Up` dikhni chahiye.

**4. Metrics** (optional): LB -> **Monitoring** -> **Metrics**, Metric `Health Probe Status`, Aggregation `Avg`, Apply splitting `Backend IP Address` (100 = Up, 0 = Down). Naye LB par metric dropdown mein kai minute "No results found" aa sakta hai, ye normal hai:

![Metrics: No results found (shuru mein normal)](screenshots/42-metrics-no-results.png)

Is ke bajaye seedha curl test (Part 11) behtar hai.

---

## Part 11: Test aur Failover

### 11.1 Load Balancer test (laptop se)

LB ki public IP (hamare case mein `20.7.109.147`):

**Git Bash / WSL:**

```bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
```

**PowerShell:**

```powershell
1..10 | ForEach-Object { curl.exe -sI -m 5 http://20.7.109.147/ | Select-String -Pattern "x-served-by" }
```

**Expected:** `dev` aur `dev2` baari baari:

![LB test: dev aur dev2 alternate](screenshots/45-lb-curl-dev-dev2-alternating.png)

Browser mein: `http://20.7.109.147/` aur `http://20.7.109.147/app2/` (dono khulni chahiye).

> Ek browser se refresh karne par aksar ek hi VM jawab deti hai (LB connection ke hisab se baantta hai). Test ke liye `curl` loop use karein, kyunke har curl naya connection kholta hai.

Har request ka status dekhne ke liye:

```bash
for i in {1..10}; do curl -sI -m 5 -w "code=%{http_code}\n" http://20.7.109.147/ | grep -iE "x-served-by|code="; done
```

`code=000` ka matlab timeout.

### 11.2 Failover test

**1.** `Dev` par:

```bash
pm2 stop psebbatch3
```

**2.** 10 se 15 second ruken (health probe ko `Down` marne mein itna time lagta hai), phir laptop se loop dobara chalayein. Ab **sirf `dev2`** aana chahiye.

**3.** Wapas chalayein:

```bash
pm2 start psebbatch3
```

10 se 15 second baad `dev` aur `dev2` dono phir aane chahiye.

> **Dhyan:** health probe sirf `/` (App 1) check karta hai. Agar sirf `app2` band ho jaye to LB ko pata nahi chalega aur `/app2/` par errors aa sakte hain.

### 11.3 Seedha VM test (LB ke bina)

```bash
curl -sI -m 5 http://<Dev-public-IP>/  | grep -iE "HTTP|x-served-by"
curl -sI -m 5 http://<Dev2-public-IP>/ | grep -iE "HTTP|x-served-by"
```

Dono `200 OK` aur apna apna header dein (`dev` / `dev2`). Agar ek VM seedha timeout de to uska NSG (port 80) check karein (Part 9.6).

---

## Part 12: VMs stop/start, Cost, Safai

### 12.1 VMs stop karke dobara start karein

Portal -> VM -> **Stop** (deallocate) ... baad mein **Start**.

Start ke baad:

1. 1 se 2 minute ruken.
2. Har VM ka **Public IP** Overview mein dobara dekhein (**badal sakti hai**).
3. SSH karke:

```bash
hostname
systemctl status pm2-azureuser --no-pager
pm2 status
curl -sI http://localhost/ | grep -iE "HTTP|x-served-by"
curl -sI http://localhost/app2/ | head -1
```

Agar Part 5 theek hua hai to apps khud `online` hongi aur kuch karna nahi padega. LB ki IP (`20.7.109.147`) wahi rahegi.

### 12.2 Cost

VMs **Stop (deallocated)** hon to **compute ka bill ruk jata hai**, lekin ye chalte rehte hain: **Standard Load Balancer, Public IPs, Disks, Compute gallery ki image**. Kaam nahi kar rahe to LB aur extra resources delete karein.

### 12.3 Safai (jab LB test pass ho jaye)

Ye resources ab zaroori nahi, delete kar dein:

| Resource | Wajah |
|---|---|
| VM `Dev9` (NIC, public IP, OS disk samet) | galat VNet wala pehla clone |
| `Dev9-nsg` | Dev9 ka NSG |
| `vnet-eastus2-3`, `vnet-eastus2-4` | galat VNets (jab unpar koi resource na ho) |
| Pehle wale galat `Dev2` ke bache hue NIC / public IP / disk | agar baqi hon |

**Dev aur Dev2 ko delete na karein.** Pehle LB test pass hone dein, phir safai karein.

---

## Part 13: Errors aur Solutions (Troubleshooting)

### PM2 / apps

| # | Error / Alamat | Wajah | Solution |
|---|---|---|---|
| 1 | `[PM2][ERROR] Script already launched, add -f option` | Is naam ka process PM2 mein pehle se hai | `pm2 restart <naam>` ya `pm2 delete <naam>` phir dobara `pm2 start`. `-f` na lagayein |
| 2 | `pm2 status` khali, `Spawning PM2 daemon` likha | PM2 ki list khali hai (VM reboot / stop-start ke baad `pm2 startup` na hone ki wajah se) | `pm2 resurrect` (ya haath se `pm2 start ...`), phir Part 5 (startup + save) |
| 3 | `pm2 resurrect` ke foran baad bhi 502 | Apps abhi `0s` uptime par, port par nahi aayin | `sleep 5` ya 10 second ruk kar curl dobara |
| 4 | `pm2 startup` ke baad service install nahi hui, sirf instruction print hui | `sudo env PATH=...` wali line `sudo` ke bina chali | Puri line `sudo` ke saath chalayein, `Command successfully executed` aana chahiye |
| 5 | `sudo` par `Sorry, try again` | Password galat | Password wahi hai jo `Dev` ka hai (Specialized clone). Type karte waqt kuch nazar nahi aata |
| 6 | `systemctl status pm2-azureuser` mein `inactive (dead)` | PM2 haath se start hua tha, service ne nahi | Theek hai agar `enabled` ho. Asal test reboot ke baad (`active (running)`) |
| 7 | `pm2-azureuser` `inactive (dead)` aur `up 2 hours` | Reboot hua hi nahi | `sudo reboot`, phir `uptime -p` chhota aana chahiye |
| 8 | `lines 1-24/24 (END)` pe screen atak gayi | `systemctl status` pager mein khula | `q` dabayein; aage `--no-pager` lagayein |
| 9 | `ss -tlnp \| grep node` khali | Koi node process nahi chal raha | `pm2 status`, `pm2 logs`, `pm2 resurrect` |
| 10 | `Error: listen EADDRINUSE` | Port pehle se kisi process ke paas | `sudo ss -tlnp \| grep <port>`, `pm2 status`, duplicate delete karein |
| 11 | `Command 'url' not found` | `curl` ka `c` kat gaya (typing) | `curl` likhein |

### Nginx

| # | Error / Alamat | Wajah | Solution |
|---|---|---|---|
| 12 | `502 Bad Gateway` | Nginx theek, lekin port par app nahi | Part 13 #2/#9. Yaad rakhein: `/` -> port 3000, `/app2/` -> port 3001 |
| 13 | `nginx -t` error, `unknown directive "i"` | Config mein `server_name _;i` jaisa extra character | Extra character hata kar `sudo nginx -t` |
| 14 | `nginx -t` mein `syntax is ok` lekin header nahi | Reload nahi hua ya line `server { }` ke bahar hai | `grep -n "X-Served-By" ...`, `sudo systemctl reload nginx` |
| 15 | Header sirf kabhi aata hai | `always` nahi lagaya, 502 par header nahi lagta | `add_header X-Served-By $hostname always;` |
| 16 | Header `dev` aata hai, `Dev` nahi | Nginx hostname lowercase karta hai | Normal hai |
| 17 | `ln: File exists` | Symlink pehle se hai | Koi masla nahi, `sudo nginx -t` |
| 18 | Nginx ka default "Welcome" page | Default site enabled hai | `sudo rm /etc/nginx/sites-enabled/default`, reload |
| 19 | `/app2/` par `Cannot GET` / 404 | `proxy_pass ...3001/;` ka aakhri `/` nahi, ya location order galat | Config Part 3.4 se milayein |
| 20 | `/app2/` khulta hai lekin CSS/links toot gaye | App mein absolute paths (`/style.css`) | Relative links, ya alag subdomain/port |

### Azure VM / Network

| # | Error / Alamat | Wajah | Solution |
|---|---|---|---|
| 21 | `This size is not available in zone 2. Zones '1, 3' are supported` | `Standard_D2alds_v6` zone 2 mein nahi | Zone 3 (ya 1) chunein |
| 22 | Image se VM naye VNet mein ban gayi (`vnet-eastus2-3/-4`) | Create VM mein default "new VNet" | VM delete, dobara banayein, Networking mein **existing `vnet-eastus2-2`** chunein. VNet baad mein badla nahi ja sakta, peering se LB pool ka masla hal nahi hota |
| 23 | LB backend pool mein `Dev2` nazar nahi aata | Dev2 alag VNet mein hai | Upar #22 |
| 24 | Dev aur Dev2 dono ka hostname `Dev` | Specialized clone ka hostname wahi hota hai | `sudo hostnamectl set-hostname dev2` |
| 25 | NSG mein `8080` kholi, lekin kuch nahi hua | Nginx `80` par hai | `80` ki rule banayein, `8080` hata dein |
| 26 | Bahar se Dev2 par timeout, lekin VM ke andar `curl` theek | `Dev2-nsg` mein `80` ki Allow rule nahi (image mein NSG nahi jata) | Part 9.6 |
| 27 | SSH par peela warning ⚠ | Port 22 ka Source `Any` hai | Source ko apni public IP tak mehdood karein |
| 28 | `grep "127.0.1.1" /etc/hosts` khali | Azure image mein ye line nahi hoti | Kuch karna nahi |

### Load Balancer

| # | Error / Alamat | Wajah | Solution |
|---|---|---|---|
| 29 | Create menu mein 2 options | Gateway LB alag cheez hai | **Standard Load balancer** chunein |
| 30 | LB test mein sirf `dev` aata hai, `dev2` kabhi nahi, baqi requests timeout | `Dev2-nsg` mein port 80 nahi (#26) | Part 9.6 ki rule add karein |
| 31 | Probe `Tcp` dikha raha hai | Wizard ne TCP probe bana diya | HTTP, port 80, path `/` karein (Part 10.7) |
| 32 | App band hone par bhi LB us VM ko traffic bhejta hai | TCP probe (Nginx chalta rehta hai) | HTTP probe (Part 10.7) |
| 33 | Metrics mein `No results found` | Naye LB par metrics kuch minute baad aate hain | Intezar karein ya seedha curl test karein |
| 34 | Resource visualizer mein VMs par `?` | Health abhi maloom nahi | Error nahi; curl test ya rules page ke **View details** se health dekhein |
| 35 | LB IP par timeout | Backend VMs `Down`, ya NSG mein 80 band | `Health status` -> View details; dono VMs par `curl -I http://localhost/` aur NSG 80 check karein |
| 36 | Default rule `AllowAzureLoadBalancerInBound` hata di | Probe VM tak nahi pahunchti | Ye rule delete nahi hoti; koi Deny rule jis ki priority 65001 se kam ho, na banayein |

---

## Part 14: Commands Cheat Sheet

### PM2

```bash
pm2 status                       # dono apps ka status
pm2 logs                         # saare logs (Ctrl+C se nikalein)
pm2 logs app2 --lines 50
pm2 restart psebbatch3
pm2 restart app2
pm2 stop psebbatch3              # failover test ke liye
pm2 start psebbatch3
pm2 resurrect                    # save ki hui list wapas
pm2 save                         # list save (nayi app add/delete ke baad)
pm2 startup                      # phir sudo env PATH=... wali line sudo ke saath
```

### Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/nginx/access.log
```

### Ports aur test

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

### Load Balancer test (laptop se)

```bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
```

---

## Part 15: Final Checklist

### Har VM par (Dev aur Dev2, dono)

- [ ] `hostname` sahi (`Dev` / `dev2`)
- [ ] `pm2 status`: `psebbatch3` aur `app2` dono `online`
- [ ] `sudo ss -tlnp | grep node`: `127.0.0.1:3000` aur `127.0.0.1:3001`
- [ ] `sudo nginx -t`: `syntax is ok`
- [ ] `curl -sI http://localhost/`: `200 OK` aur header `dev` / `dev2`
- [ ] `curl -sI http://localhost/app2/`: `200 OK`
- [ ] `systemctl is-enabled pm2-azureuser`: `enabled`
- [ ] Reboot test pass (`pm2-azureuser` `active (running)`, apps khud `online`)

### Azure (Portal)

- [ ] `Dev` aur `Dev2` dono **same VNet** `vnet-eastus2-2`, subnet `snet-eastus2-1`
- [ ] `Dev` Zone 1, `Dev2` Zone 3
- [ ] Dono NSG mein `22` aur `80` Allow; `3000`, `3001`, `8080` koi nahi
- [ ] Default rule `65001 AllowAzureLoadBalancerInBound` maujood
- [ ] LB `psebb-lb`: Standard, Public, frontend IP **Static**
- [ ] Backend pool `psebb-pool` mein `Dev` aur `Dev2` dono
- [ ] Rule `http-rule`: TCP 80 -> 80, Floating IP Disabled
- [ ] Health probe **HTTP**, port 80, path `/`, interval 5 (TCP nahi)

### Test

- [ ] `curl` loop LB IP par: `dev` aur `dev2` dono aate hain, `code=000` nahi
- [ ] Browser mein `http://<LB-IP>/` aur `http://<LB-IP>/app2/` khulte hain
- [ ] Failover: `Dev` par `pm2 stop psebbatch3` ke baad sirf `dev2` aata hai
- [ ] Failback: `pm2 start psebbatch3` ke baad dono phir aate hain
- [ ] `:3000` aur `:3001` bahar se **nahi** khulte

### Safai

- [ ] `Dev9`, `Dev9-nsg`, `vnet-eastus2-3`, `vnet-eastus2-4` aur bache hue galat Dev2 ke resources delete

---

## Part 16: Security aur aage ke kaam

1. **SSH mehdood karein:** dono NSG mein port 22 ka Source `Any` hai (peela warning). **Source: IP Addresses** aur apni public IP likhein.
2. **Code update dono VMs par karna hoga.** `git pull` / copy, phir `pm2 restart <naam>`, warna dono VMs mein alag versions chalenge.
3. **Apps stateless honi chahiye.** Local files, uploads ya memory mein session sirf ek VM par hoga. Shared database ya storage use karein. Agar login/session zaroori hai to LB mein Session persistence `Source IP` par karein.
4. **App 2 ki health:** LB sirf `/` check karta hai. Agar app2 ki bhi nigrani chahiye to alag probe/rule ya monitoring lagayein.
5. **HTTPS:** Let's Encrypt sirf **domain** par certificate deta hai, sirf IP par nahi. Domain ka A record LB ki IP par point karein, NSG mein `443` kholein, dono VMs par certbot lagayein (ya Application Gateway use karein).
6. **Backup:** Disks ke **snapshots** ya Azure Backup lagayein. Naya version aaye to nayi image version (`1.0.1`) lein (pehle `pm2 save`).
7. **Naye VM ki image lete waqt:** pehle sab kuch final karein (Part 7.1), warna clone par `pm2 startup` / Nginx header / config purane rahenge.
8. **Cost:** Standard LB, public IPs aur disks VMs stop hone par bhi bill banate hain.

---

*Guide ke saath ke screenshots `screenshots/` folder mein hain. Har image ka naam us step ke mutabiq hai.*
