# Azure VM par 2 Node Apps: PM2 + Nginx Reverse Proxy (Complete Guide)

Ye guide app2 banane se le kar final setup tak ke saare steps, test, errors aur unke solutions cover karti hai.

## Final Setup (Aakhir mein aisa hoga)

| Cheez | Value |
|---|---|
| VM | Azure Ubuntu VM (hostname `Dev`, user `azureuser`) |
| App 1 | `~/project/psebbatch3`, port `3000`, PM2 naam `psebbatch3` |
| App 2 | `~/project/app2`, port `3001`, PM2 naam `app2` |
| Web server | Nginx (port `80`) |
| URL 1 | `http://<VM-IP>/` -> App 1 |
| URL 2 | `http://<VM-IP>/app2/` -> App 2 |
| Ports 3000 / 3001 | Sirf `127.0.0.1` par, bahar se band |

```
Browser  ->  :80 Nginx  --/-->      127.0.0.1:3000 (psebbatch3)
                        --/app2/--> 127.0.0.1:3001 (app2)
```

> Saari commands **VM ke andar terminal** (SSH / PuTTY) mein chalti hain, siraf NSG wale steps Azure portal mein hain.

---

## Step 1: App2 banayein

```bash
mkdir -p ~/project/app2
cd ~/project/app2
npm init -y
npm install express
nano app.js
```

`app.js` mein ye paste karein:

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

Save: `Ctrl+O`, Enter, `Ctrl+X`.

**Zaroori:** `listen` mein `'127.0.0.1'` is liye hai ke port 3001 sirf VM ke andar rahe aur bahar sirf Nginx ke zariye khule.

## Step 2: PM2 se start karein

```bash
cd ~/project/app2
pm2 start app.js --name app2
pm2 status
curl http://127.0.0.1:3001
```

Expected: `app2` ka status `online`, aur curl se `App 2 chal rahi hai (port 3001)`.

## Step 3: App 1 (psebbatch3) ko bhi PM2 mein check karein

```bash
pm2 status
```

Agar `psebbatch3` list mein nahi hai:

```bash
cd ~/project/psebbatch3
pm2 start app.js --name psebbatch3
```

Dono `online` hone chahiye.

## Step 4: Dono apps ko sirf localhost par bind karein

**App 2** (agar `0.0.0.0` likha ho):

```bash
cd ~/project/app2
sed -i "s/'0.0.0.0'/'127.0.0.1'/" app.js
grep -n "listen" app.js
pm2 restart app2
```

Expected: `app.listen(PORT, '127.0.0.1', () => {`

**App 1** (agar `app.listen(PORT, () => {` likha ho, yani host nahi diya):

```bash
cd ~/project/psebbatch3
grep -n "listen" app.js
sed -i "s/app.listen(PORT, () => {/app.listen(PORT, '127.0.0.1', () => {/" app.js
grep -n "listen" app.js
pm2 restart psebbatch3
```

Agar `sed` match na kare (spacing alag ho), to `nano app.js` se line haath se badal dein:

```js
app.listen(PORT, '127.0.0.1', () => {
```

**Verify:**

```bash
sudo ss -tlnp | grep node
```

Expected (dono `127.0.0.1` par):

```
LISTEN 0 511 127.0.0.1:3000 ...
LISTEN 0 511 127.0.0.1:3001 ...
```

Agar `*:3000` ya `0.0.0.0:3001` dikhe, to wo app abhi bahar se bhi accessible hai. Us app ka `listen` dobara check karein aur `pm2 restart` karein.

## Step 5: Nginx config (dono apps ke liye)

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

Purana sab hata kar ye paste karein (nano mein sab delete karne ke liye `Ctrl+K` baar baar dabayein):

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

**Is config ki zaroori baatein:**

- `proxy_pass http://127.0.0.1:3001/;` mein aakhir ka `/` **zaroori** hai. Ye `/app2/` ka hissa hata kar app ko request bhejta hai.
- `location = /app2` wala block `/app2` ko `/app2/` par redirect karta hai (warna ye pehli app par chala jata).
- `/app2/` wala location `/` se pehle likha hai (Nginx wese bhi sab se lamba matching prefix chunta hai).

Apply karein:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Expected: `syntax is ok` aur `test is successful`.

> Agar pehli baar Nginx set kar rahe hain to sirf ye bhi chahiye:
> ```bash
> sudo ln -s /etc/nginx/sites-available/psebbatch3 /etc/nginx/sites-enabled/
> sudo rm /etc/nginx/sites-enabled/default
> ```
> Agar `app2` ka alag config pehle bana tha, to usay hata dein: `sudo rm /etc/nginx/sites-enabled/app2`

## Step 6: VM ke andar test

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3001
curl http://localhost/
curl http://localhost/app2/
```

Expected:

| Command | Response |
|---|---|
| `127.0.0.1:3000` | `Welcome to Node.js and Express!` |
| `127.0.0.1:3001` | `App 2 chal rahi hai (port 3001)` |
| `localhost/` | `Welcome to Node.js and Express!` |
| `localhost/app2/` | `App 2 chal rahi hai (port 3001)` |

Chaaron sahi hon to Nginx aur dono apps theek hain.

## Step 7: PM2 ko reboot ke baad ke liye save karein (zaroori)

```bash
pm2 save
pm2 startup
```

`pm2 startup` ek lambi command print karega, aisi:

```
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u azureuser --hp /home/azureuser
```

**Wo apne output wali puri line copy karke run karein** (path alag ho sakta hai), phir:

```bash
pm2 save
systemctl status pm2-azureuser
```

Expected: `active (running)` (bahar niklne ke liye `q`).

> **Rule:** Jab bhi koi nayi app PM2 mein add karein ya hatayein, dobara `pm2 save` chalayein. Warna reboot ke baad process list purani wali load hogi.

## Step 8: Azure NSG (Portal mein)

VM kholein -> **Networking** -> **Inbound port rules**.

| Port | Action |
|---|---|
| `22` (SSH) | Rakhein |
| `80` (HTTP) | Rakhein |
| `443` (HTTPS) | Sirf tab, jab HTTPS lagayein |
| `3000` | **Delete** |
| `3001` | **Delete** |
| `allow-3001-test` | **Delete** (agar banayi thi) |

Rule badalne ke baad 1 minute ruken.

Agar Ubuntu firewall active ho (`sudo ufw status`) aur wahan `3000`/`3001` allow kiye the:

```bash
sudo ufw delete allow 3000
sudo ufw delete allow 3001
```

## Step 9: Bahar se final test (laptop ke browser mein)

| URL | Result |
|---|---|
| `http://<VM-IP>/` | App 1 khulni chahiye |
| `http://<VM-IP>/app2/` | App 2 khulni chahiye |
| `http://<VM-IP>:3000` | **Nahi** khulna chahiye (timeout) |
| `http://<VM-IP>:3001` | **Nahi** khulna chahiye (timeout) |

Last do ka na khulna hi sahi hai.

VM ki Public IP: Portal -> VM -> **Overview** -> *Public IP address*, ya VM ke andar `curl -4 ifconfig.me`.

## Step 10: Reboot test (aakhri confirmation)

```bash
sudo reboot
```

1 minute baad dobara SSH karein:

```bash
pm2 status
curl http://localhost/
curl http://localhost/app2/
```

Dono apps khud `online` hon aur curl chalein, to setup mukammal hai.

---

## Errors aur Solutions

### 1. `502 Bad Gateway`

**Matlab:** Nginx chal raha hai, lekin jis port par forward kar raha hai wahan app nahi chal rahi.

**Dhyan dein:** `curl http://localhost/` **App 1 (port 3000)** ko jata hai. App 2 ka 502 sirf `/app2/` par aata hai.

**Check:**

```bash
pm2 status
sudo ss -tlnp | grep node
curl http://127.0.0.1:3000
curl http://127.0.0.1:3001
```

**Fix:**

- Koi app list mein nahi, to start karein:
  ```bash
  cd ~/project/psebbatch3 && pm2 start app.js --name psebbatch3
  cd ~/project/app2 && pm2 start app.js --name app2
  pm2 save
  ```
- App `errored` ho: `pm2 logs <naam> --lines 50` dekhein.
- App kisi aur port par ho: Nginx ka `proxy_pass` us port par badlein, phir `sudo nginx -t && sudo systemctl reload nginx`.
- App sirf IPv6 (`::1`) par ho: `proxy_pass http://localhost:3000;` use karein.

**Hamare case mein:** `pm2 status` mein sirf `app2` tha, `psebbatch3` list mein tha hi nahi (PM2 daemon dobara start hua tha, list khali thi), isliye port 3000 par koi nahi tha. `pm2 start app.js --name psebbatch3` se theek ho gaya.

### 2. `[PM2][ERROR] Script already launched, add -f option to force re-execution`

**Matlab:** Is naam ka process PM2 mein pehle se hai.

**Fix:**

```bash
pm2 status
pm2 restart psebbatch3
```

Ya fresh start:

```bash
pm2 delete psebbatch3
pm2 start app.js --name psebbatch3
```

`-f` na use karein, isse duplicate process ban jata hai aur port conflict hota hai.

### 3. Reboot / PM2 restart ke baad apps gayab (list khali)

**Matlab:** `pm2 save` aur `pm2 startup` nahi hue the.

**Fix:**

```bash
cd ~/project/psebbatch3 && pm2 start app.js --name psebbatch3
cd ~/project/app2 && pm2 start app.js --name app2
pm2 save
pm2 startup      # print hui sudo env PATH=... command run karein
pm2 save
```

Agar `pm2 startup` ke baad bhi apps na aayein:

```bash
pm2 resurrect
systemctl status pm2-azureuser
```

### 4. `Command 'url' not found`

**Matlab:** Typing mein `curl` ka `c` kat gaya.

**Fix:** `curl http://localhost/` likhein (`url` nahi).

### 5. `nginx: configuration file ... test failed`

**Check:** Error message mein line number hoti hai. Aam wajhein: `;` reh gaya, `}` kam hai, ya config mein extra text paste ho gaya.

```bash
sudo nginx -t
sudo nano /etc/nginx/sites-available/psebbatch3
```

Config theek karke dobara `sudo nginx -t`, phir `sudo systemctl reload nginx`.

### 6. `ln: failed to create symbolic link ... File exists`

**Matlab:** Link pehle se bana hua hai. Ye masla nahi hai. Aage badhein: `sudo nginx -t`.

### 7. `Permission denied` (nano ya file edit par)

**Fix:** `sudo` laga kar chalayein: `sudo nano /etc/nginx/sites-available/psebbatch3`.

### 8. Nginx ka default "Welcome to nginx" page dikhe

**Matlab:** Default site abhi enabled hai.

**Fix:**

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

### 9. `/app2/` par `Cannot GET /app2/` ya 404 (App 2 ka apna error)

**Wajah 1:** Nginx config mein `proxy_pass http://127.0.0.1:3001/;` ka aakhri `/` reh gaya hai. Lagayein.
**Wajah 2:** Request pehli app tak ja rahi hai. Check karein ke `location /app2/` block `location /` ke andar nahi, balkay alag block hai.

```bash
curl http://127.0.0.1:3001/
curl http://localhost/app2/
```

### 10. `/app2/` khulta hai lekin CSS/images/links toot jate hain

**Matlab:** App ke HTML mein absolute paths hain (jaise `/style.css`, `/login`), jo `/app2/` ke bajaye root (App 1) par chale jate hain.

**Fix (koi ek):**
- App mein relative links use karein (`style.css`, `login`).
- Ya app mein base path set karein (Express mein routes ko `/app2` router ke andar rakhein).
- Ya App 2 ke liye alag subdomain (`app2.yourdomain.com`) ya alag port (`listen 8080;`) wala Nginx server block banayein.

### 11. Bahar se `http://<VM-IP>` timeout ho, lekin VM ke andar curl chalta ho

**Matlab:** Azure NSG ya firewall port 80 block kar raha hai.

**Fix:**
- NSG -> Inbound rules mein `80` allow karein.
- `sudo ufw status` active ho to `sudo ufw allow 80`.
- Nginx chal raha hai? `sudo systemctl status nginx`.

### 12. `Error: listen EADDRINUSE: address already in use :::3001`

**Matlab:** Is port par pehle se koi process hai (purana ya duplicate).

**Fix:**

```bash
sudo ss -tlnp | grep 3001
pm2 status
pm2 delete app2
pm2 start app.js --name app2
```

Agar PM2 ke bahar koi process pakda hua hai, `ss` ke output ka `pid` dekh kar `kill <pid>`.

### 13. `ss` mein `*:3000` ya `0.0.0.0:3001` dikhe (bahar se khula)

**Fix:** Step 4 dobara karein (`listen(PORT, '127.0.0.1', ...)`), phir `pm2 restart <naam>` aur `pm2 save`.

### 14. Code badalne ke baad nayi cheez nahi dikhti

**Fix:** `pm2 restart <naam>`. (`pm2 restart` ke baad `pm2 save` zaroori nahi hota, sirf naye apps add/delete par chahiye.)

---

## Roz ki kaam ki commands

```bash
pm2 status                       # dono apps ka status
pm2 logs                         # dono apps ke logs (Ctrl+C se nikalein)
pm2 logs app2 --lines 50         # sirf app2
pm2 restart app2                 # restart
pm2 stop app2                    # roknay ke liye
pm2 delete app2                  # PM2 se hatane ke liye
pm2 save                         # list save

sudo nginx -t                    # config test
sudo systemctl reload nginx      # config apply
sudo systemctl status nginx      # nginx status
sudo tail -n 50 /var/log/nginx/error.log    # nginx errors
sudo tail -n 50 /var/log/nginx/access.log   # nginx requests

sudo ss -tlnp | grep node        # node kin ports par chal raha hai
```

---

## Nayi (teesri) app add karni ho to

1. Nayi app ko `127.0.0.1:3002` par chalayein.
2. `pm2 start app.js --name app3` aur `pm2 save`.
3. Nginx config mein naya block add karein:
   ```nginx
   location = /app3 { return 301 /app3/; }
   location /app3/ {
       proxy_pass http://127.0.0.1:3002/;
       proxy_http_version 1.1;
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto $scheme;
   }
   ```
4. `sudo nginx -t && sudo systemctl reload nginx`
5. NSG mein `3002` **na** kholein.

---

## Optional: HTTPS (sirf domain ho to)

Let's Encrypt sirf domain par certificate deta hai, sirf IP par nahi.

1. Domain ka **A record** VM ki public IP par point karein.
2. Nginx config mein `server_name _;` ki jagah `server_name yourdomain.com;` likhein.
3. NSG mein `443` allow karein.
4. Chalayein:
   ```bash
   sudo apt install certbot python3-certbot-nginx -y
   sudo certbot --nginx -d yourdomain.com
   ```
5. Test: `https://yourdomain.com/` aur `https://yourdomain.com/app2/`.

---

## Final Checklist

- [ ] `pm2 status`: `psebbatch3` aur `app2` dono `online`
- [ ] `sudo ss -tlnp | grep node`: dono `127.0.0.1` par (3000, 3001)
- [ ] `sudo nginx -t`: syntax ok
- [ ] `curl http://localhost/` aur `curl http://localhost/app2/` dono sahi
- [ ] `pm2 save` aur `pm2 startup` ho chuke (`systemctl status pm2-azureuser` = active)
- [ ] NSG: sirf `22` aur `80` (aur HTTPS ho to `443`) open
- [ ] Laptop se `http://<VM-IP>/` aur `/app2/` khulte hain
- [ ] `:3000` aur `:3001` bahar se **nahi** khulte
- [ ] Reboot ke baad dono apps khud `online` aati hain
