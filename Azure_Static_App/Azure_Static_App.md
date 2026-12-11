Do alag masle hain. Dono ka fix neeche hai.

## Masla kya tha

1. **`npm create vite@latest` fail hua**, kyunke tumhari VM par **Node v18.19.1** hai aur naya Vite/create-vite ko **Node 20+** chahiye. Isi wajah se `cva my-react-app ...` ne `code 1` diya aur `my-react-app` folder bana hi nahi.
2. Folder na hone ki wajah se `cd my-react-app` fail hua, aur phir `npm install react-router-dom` **home folder (`/home/azureuser`) mein hi chal gaya**. Usne wahan faltu `package.json` aur `node_modules` bana diye. Warning mein bhi yahi likha tha: `react-router-dom` ko Node >=20 chahiye.

## Fix

### Step A: Home folder ka kachra saaf karo

Pehle check karo ke ye files sirf abhi ki install ne banayi hain:

```bash
cd ~
ls -la package.json package-lock.json node_modules
```

Error log se pata chalta hai ke install se pehle `package.json` maujood nahi tha, to ye safe hain:

```bash
rm -rf ~/node_modules ~/package.json ~/package-lock.json
```

Tumhari doosri apps (`psebbatch3`, `app2`) apne folders mein hain, unhe ye command touch nahi karti.

### Step B: Node 20 ya 22 install karo (nvm se)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 22
nvm use 22
node -v
```

`node -v` mein `v22.x.x` aana chahiye.

**Important:** is VM par PM2 + Nginx se tumhari apps chal rahi hain. Taake system ka purana Node default na badle, ye bhi chala do:

```bash
nvm alias default system
```

Is se nayi terminal sessions purane Node par hi khulengi. Jab React project par kaam karna ho, us session mein bas `nvm use 22` chalao. Pehle se chalti PM2 apps par koi asar nahi padta.

### Step C: Ab project dobara banao

```bash
cd ~
mkdir -p projects && cd projects
npm create vite@latest my-react-app -- --template react
```

Agar Vite kuch poochhe (e.g. "Install with npm and start now?"), to **No** chuno. Phir:

```bash
cd my-react-app
npm install
npm install react-router-dom
```

Is baar warnings nahi aani chahiye. Check karo:

```bash
ls
```

Yahan `package.json`, `src`, `public`, `index.html` dikhna chahiye.

Uske baad pichle message ke mutabiq `src/` ki files, `public/staticwebapp.config.json` wagaira banao.

## Ek zaroori sawal: kya VM par hi kaam karna zaroori hai?

Azure Static Web Apps ko VM ki zaroorat nahi hoti. Build GitHub Actions khud karta hai. Agar tumhare paas apna laptop/PC hai, to wahan Node 20+ install karke project banana **aasaan** hai (nodejs.org se LTS). Phir sirf `git push` karna hota hai.

VM par kaam k


arna hai to upar wala nvm tareeqa theek hai. Ek aur cheez yaad rakho: VM se GitHub par push ke liye `gh auth login` ya Personal Access Token chahiye hoga (password se push nahi hota).



Screenshot ke mutabiq Vite ab sahi chal gaya. Project `/home/azureuser/projects/my-react-app` mein ban raha hai aur dependencies install ho rahi hain. Node upgrade kaam kar gaya.

## Ab kya hoga

Tumne "Install with npm and start now?" par **Yes** rakha hai, to install ke baad Vite dev server khud start ho jayega aur kuch aisa dikhega:

```
VITE v7.x  ready in 300 ms
➜  Local:   http://localhost:5173/
```

**VM par ye server tumhare browser mein nahi khulega.** `localhost` VM ka apna hai, tumhare PC ka nahi. Iski zaroorat bhi nahi, kyunke asli deploy Azure Static Web Apps par hoga. Is liye:

1. Jab server start ho jaye, **`Ctrl + C`** daba kar usay band kar do.
2. Phir ye chalao:

```bash
cd ~/projects/my-react-app
ls
```

Yahan `package.json`, `src`, `public`, `index.html` dikhna chahiye.

## Pehle wala kachra (agar abhi tak saaf nahi kiya)

Tumhara pichla `ls` ka output nahi aaya tha. Ye check kar lo:

```bash
ls -la ~/package.json ~/package-lock.json ~/node_modules
```

Agar ye files `/home/azureuser/` mein maujood hain aur unki date aaj ki hai, to ye us galat `npm install` ki bani hui hain aur delete karna safe hai:

```bash
rm -rf ~/node_modules ~/package.json ~/package-lock.json
```

Agar "No such file" aaye to kuch karne ki zaroorat nahi.

## Agla step

`~/projects/my-react-app` ke andar ye chalao:

```bash
npm install react-router-dom
```

Is baar Node 22 ki wajah se EBADENGINE warnings nahi aani chahiye. Phir main tumhe `src/` ki files banane ke commands ek saath de dunga (VM par editor mein paste karne ke bajaye seedha terminal se). `ls` aur `npm install react-router-dom` ka output bhej do to aage badhte hain.



Project sahi ban gaya hai. Ab ye commands ek ek block mein chalao.

## Step 1: Node version confirm karo

```bash
node -v
```

`v22.x.x` aana chahiye. Agar `v18` dikhe to pehle ye chalao:
```bash
nvm use 22
```

## Step 2: Router install karo

```bash
cd ~/projects/my-react-app
npm install react-router-dom
```

Is baar EBADENGINE warning nahi aani chahiye.

## Step 3: Files banao

Ye poora block ek saath copy-paste kar sakte ho. Ye purani `src/App.jsx`, `src/main.jsx`, `src/App.css` aur `src/index.css` ko overwrite karega.

```bash
mkdir -p src/pages

cat > src/main.jsx << 'EOF'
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
EOF

cat > src/App.jsx << 'EOF'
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
EOF

cat > src/pages/Home.jsx << 'EOF'
import { useState } from "react";

export default function Home() {
  const [count, setCount] = useState(0);
  const appName = import.meta.env.VITE_APP_NAME || "My React App";

  return (
    <div>
      <h1>{appName}</h1>
      <p>Azure Static Web Apps par deploy ho gayi! 🚀</p>
      <button onClick={() => setCount(count + 1)}>Clicked {count} times</button>
    </div>
  );
}
EOF

cat > src/pages/About.jsx << 'EOF'
export default function About() {
  return (
    <div>
      <h1>About</h1>
      <p>Ye page React Router se chal raha hai.</p>
    </div>
  );
}
EOF

cat > src/App.css << 'EOF'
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
EOF

cat > src/index.css << 'EOF'
body {
  margin: 0;
}
EOF

cat > public/staticwebapp.config.json << 'EOF'
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/assets/*", "/*.{png,jpg,gif,svg,ico,css,js}"]
  }
}
EOF

npm pkg set engines.node=">=20"
```

## Step 4: Build test

```bash
npm run build
```

Aakhir mein `dist/` folder ban jana chahiye aur `built in ...` likha aana chahiye. Check:
```bash
ls dist
```

Yahan `index.html` aur `assets` dikhne chahiye. 
**Agar build yahan fail ho to Azure par bhi fail hoga**, to us case mein error mujhe bhej do.

## Step 5: Git ka setup (VM par pehli baar)

```bash
git config --global user.name "Tumhara Naam"
git config --global user.email "tumhari-github-email@example.com"

git init
git branch -M main
git add .
git commit -m "Initial commit"
```

Email wahi daalo jo GitHub account par hai, taake commits tumhare profile se link hon.

Check karo ke `node_modules` aur `dist` track nahi ho rahe:
```bash
git status
```
Output mein "nothing to commit, working tree clean" aana chahiye.

## Agla step

Jab Step 4 (`npm run build` ka output) aur Step 5 (`git commit` ka output) bhej do, to hum **GitHub repo banane aur push karne** par jayenge. VM par uske liye `gh` (GitHub CLI) install karna ya Personal Access Token banana hoga. Wo main agle message mein step by step bata dunga.

Build bilkul sahi hai. `staticwebapp.config.json` bhi `dist/` ke andar copy ho gayi hai, yaani Azure par routing 404 wala masla nahi aayega.

## Step 1: Git commit (agar pehle nahi kiya)

```bash
git config --global user.name "Tumhara Naam"
git config --global user.email "tumhari-github-email@example.com"

git init
git branch -M main
git add .
git commit -m "Initial commit"
git status
```

Email wahi daalo jo GitHub account par hai. `git status` mein `nothing to commit, working tree clean` aana chahiye.

## Step 2: GitHub CLI install karo

```bash
sudo apt update
sudo apt install gh -y
gh --version
```

Agar `gh` package na mile, to ye official method chalao:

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

## Step 3: GitHub login (VM par browser nahi hota, isliye code wala tareeqa)

```bash
gh auth login
```

Ye options chuno:

1. **GitHub.com**
2. Protocol: **HTTPS**
3. Authenticate Git with your GitHub credentials? **Yes**
4. How would you like to authenticate? **Login with a web browser**

Terminal ek **one-time code** dikhayega (jaise `ABCD-1234`). Phir:

1. Apne **PC/phone ke browser** mein `https://github.com/login/device` kholo
2. Wahi code daalo aur authorize karo
3. VM par "Logged in as ..." likha aa jayega

Check:
```bash
gh auth status
```

## Step 4: Repo banao aur push karo

```bash
cd ~/projects/my-react-app
gh repo create my-react-app --public --source=. --remote=origin --push
```

Agar repo private rakhni ho, to `--public` ki jagah `--private` likho. Azure Static Web Apps dono ke saath kaam karta hai.

Check karo:
```bash
git remote -v
git log --oneline
```

Phir browser mein `https://github.com/<tumhara-username>/my-react-app` kholo. Files nazar aani chahiye, aur `node_modules`/`dist` nahi honi chahiye.

## Is step par possible errors

- **`gh: command not found`**: install nahi hua, to official method dobara chalao.
- **`Name already exists on this account`**: is naam ki repo pehle se hai. Alag naam do (e.g. `my-react-app-azure`) ya purani delete karo.
- **`nothing to commit` ya `no commits yet`**: Step 1 ka `git commit` nahi hua, usay dobara chalao.
- **`gh auth login` ke baad bhi push mein password maange**: `gh auth setup-git` chalao aur dobara push karo.

## Agla step

Jab `git remote -v` aur GitHub par repo nazar aa jaye, to Azure portal wala step aayega (Static Web App create karna). Output ya error bhej do, aur agle message mein main portal ke har field ko tumhari repo ke mutabiq (Output location = `dist`) bata dunga.

<img width="822" height="904" alt="image" src="https://github.com/user-attachments/assets/54c88a0d-97d8-49a2-8875-08a44af0c953" />
Ye screen sahi hai, isay authorize kar sakte ho.

## Ye request tumhari VM ki hai

- **Boydton, IP 20.55.242.15** Azure ka datacenter hai, aur ye wahi VM hai jis par tum `gh auth login` chala rahe ho.
- Waqt (16:59 PKT) bhi tumhari abhi ki command ke mutabiq hai.
- Page par account `mianhamza28` likha hai, yaani sahi account hai.

**Ek ehtiyat:** agar tumne khud `gh auth login` nahi chalayi hoti aur ye request achanak aati, to Cancel karna tha. Abhi ye tumhari apni request hai, to Authorize karo.

## Authorize button abhi light green kyun hai

GitHub kuch second ke liye button disabled rakhta hai. Ye normal hai. Do kaam karo:

1. Page ko **neeche tak scroll** karo
2. 2-3 second ruko, button gehra green ho jayega, phir **Authorize github** par click karo

Shayad GitHub password ya 2FA code bhi maange. Wo daal do.

## Uske baad VM par

Terminal mein ye likha aana chahiye:
```
✓ Authentication complete.
✓ Logged in as mianhamza28
```

Phir check karo:
```bash
gh auth status
```

Aur repo banao aur push karo:
```bash
cd ~/projects/my-react-app
gh repo create my-react-app --public --source=. --remote=origin --push
```

Is command ke baad `git remote -v` aur browser mein `https://github.com/mianhamza28/my-react-app` check kar lena. Output bhej do, phir hum Azure portal wale step par jayenge.


<img width="1071" height="673" alt="image" src="https://github.com/user-attachments/assets/0f041641-b413-4131-b430-2c0a752d5f27" />

GitHub login ho gaya, VM ab tumhare account se connected hai. Ab VM ke terminal par wapas jao aur ye chalao.

## Step 1: Login confirm karo

```bash
gh auth status
```

Output mein `Logged in to github.com account mianhamza28` aana chahiye.

## Step 2: Commit check karo

```bash
cd ~/projects/my-react-app
git log --oneline
```

Agar `Initial commit` dikhe to aage badho. Agar "does not have any commits yet" aaye, to pehle ye chalao:

```bash
git config --global user.name "Tumhara Naam"
git config --global user.email "tumhari-github-email@example.com"
git branch -M main
git add .
git commit -m "Initial commit"
```

## Step 3: Repo banao aur push karo

```bash
gh repo create my-react-app --public --source=. --remote=origin --push
```

Is se GitHub par repo ban jayegi, `origin` set ho jayega aur code push ho jayega. Private chahiye to `--public` ki jagah `--private` likho.

## Step 4: Verify karo

```bash
git remote -v
```

Phir browser mein kholo: `https://github.com/mianhamza28/my-react-app`

Wahan `src`, `public`, `package.json`, `index.html` dikhne chahiye. `node_modules` aur `dist` **nahi** dikhne chahiye.

## Errors agar aayen

- **`Name already exists on this account`**: is naam ki repo pehle se hai. Alag naam do (e.g. `my-react-app-azure`).
- **`remote origin already exists`**: pehle `git remote remove origin` chalao, phir command dobara.
- **Push mein password maange**: `gh auth setup-git` chalao aur push dobara karo.

Jab repo GitHub par nazar aa jaye (ya koi error aaye), to output bhej do. Phir hum Azure portal par Static Web App banayenge, wahan Output location `dist` hoga.

<img width="859" height="186" alt="image" src="https://github.com/user-attachments/assets/f507fac6-7f51-4832-9357-b99e30c09b38"/>

Ye screenshot dikhata hai ke VM ka terminal abhi tak **Enter ka intezar** kar raha hai. Browser mein "device connected" aa gaya hai, lekin `gh` tab tak aage nahi badhta jab tak terminal mein Enter na dabao.

## Kya karna hai

1. VM wali terminal window mein jao
2. **Enter** dabao

VM par browser nahi hota, isliye ho sakta hai ke "Failed opening a web browser" jaisa message aaye. **Ye normal hai, ignore karo.** Phir ye likha aana chahiye:

```
✓ Authentication complete.
✓ Logged in as mianhamza28
```

## Agar Enter dabane par error aaye

Agar `expired_token` ya `device code expired` jaisa error aaye, to code ki 15 minute ki limit khatam ho chuki hai. Dobara chalao:

```bash
gh auth login
```

Same options chuno (GitHub.com, HTTPS, Yes, Login with a web browser). Is baar naya code aayega. **Pehle code copy karo, phir Enter dabao**, phir `https://github.com/login/device` par code daal kar authorize karo. Browser mein "Congratulations" aane ke baad terminal mein jaldi Enter dabao.

## Phir verify karo

```bash
gh auth status
```

Jab `Logged in to github.com account mianhamza28` dikh jaye, to repo banao aur push karo:

```bash
cd ~/projects/my-react-app
git log --oneline
gh repo create my-react-app --public --source=. --remote=origin --push
```

Is ka output bhej do, phir Azure portal wale step par chalte hain.
<img width="982" height="489" alt="image" src="https://github.com/user-attachments/assets/25bee007-5f1b-4077-a9bf-6ccb491d9daa" />


Login successful: `✓ Logged in as mianhamza28`. Browser wale errors (`xdg-open ... not found`, `Failed opening a web browser`) normal hain, kyunke VM par browser nahi hota. Unhe ignore karo.

Ek warning thi: `Authentication credentials saved in plain text`. VM par keyring nahi hota, isliye GitHub token `~/.config/gh/hosts.yml` mein save hota hai. Ye is setup mein normal hai. Bas is file ko kisi ke saath share mat karna aur kisi repo mein commit mat karna.

## Ab repo banao aur push karo

```bash
cd ~/projects/my-react-app
git log --oneline
```

Agar `Initial commit` dikhe, to ye chalao:

```bash
gh repo create my-react-app --public --source=. --remote=origin --push
```

Agar `git log` mein "does not have any commits yet" aaye, to pehle ye karo:

```bash
git config --global user.name "Tumhara Naam"
git config --global user.email "tumhari-github-email@example.com"
git branch -M main
git add .
git commit -m "Initial commit"
```

phir upar wali `gh repo create` command chalao.

## Verify

```bash
git remote -v
```

Phir browser mein kholo: `https://github.com/mianhamza28/my-react-app`

Wahan `src`, `public`, `package.json`, `index.html` dikhne chahiye. `node_modules` aur `dist` nahi dikhne chahiye.

## Errors agar aayen

- **`Name already exists on this account`**: alag naam do, jaise `my-react-app-azure`.
- **`remote origin already exists`**: `git remote remove origin` chalao, phir `gh repo create` dobara.
- **Push mein password maange**: `gh auth setup-git` chalao aur dobara push karo.

Output bhej do (ya GitHub repo ka screenshot). Phir Azure portal par Static Web App banayenge, wahan Output location `dist` rakhna hai.
<img width="1252" height="564" alt="image" src="https://github.com/user-attachments/assets/8d195227-3bd5-494b-8b39-9eadf40510a7" />
Repo ban gayi aur code push ho gaya:

- `Created repository mianhamza28/my-react-app`
- `Pushed commits to https://github.com/mianhamza28/my-react-app.git`
- Branch `main` hai, `origin/main` se linked

Browser mein `https://github.com/mianhamza28/my-react-app` khol kar ek baar dekh lo ke `src`, `public`, `package.json` nazar aa rahe hain aur `node_modules`/`dist` nahi hain.

---

## Ab Azure portal par Static Web App banao

(Ye step apne PC ke browser mein hoga, VM par nahi.)

### 1. Create shuru karo
1. https://portal.azure.com par login karo
2. Upar search bar mein **Static Web Apps** likho aur kholo
3. **+ Create** par click karo

### 2. Basics tab

| Field | Value |
|---|---|
| Subscription | apni active subscription |
| Resource Group | **Create new**, naam `rg-react-demo` |
| Name | `my-react-app` |
| Plan type | **Free** |
| Region for Azure Functions API and staging environments | apne qareeb wala (e.g. West Europe ya East Asia). Ye sirf API/staging ke liye hai, tumhari site global serve hoti hai |

### 3. Deployment details (isi tab mein neeche)

1. Source: **GitHub**
2. **Sign in with GitHub** par click karo aur authorize karo (Azure Static Web Apps ko repo access dena hota hai)
3. Organization: `mianhamza28`
4. Repository: `my-react-app`
5. Branch: `main`

### 4. Build Details

| Field | Value |
|---|---|
| Build Presets | **React** |
| App location | `/` |
| Api location | **khali chhodo** |
| Output location | **`dist`** |

Preset **React** chunne par Output location khud `build` bhar sakta hai. **Usay zaroor `dist` mein badlo**, kyunke tumhara app Vite hai.

### 5. Create karo
**Review + create**, phir **Create**. Deployment complete hone par **Go to resource** par click karo.

---

## Uske baad kya hoga

1. Azure tumhari GitHub repo mein khud ek workflow file add karega: `.github/workflows/azure-static-web-apps-<naam>.yml`, aur GitHub secret bhi set karega
2. GitHub ke **Actions** tab mein build chalega (1 se 3 minute)
3. Green tick aane par Azure portal ke **Overview** mein **URL** hoga (jaise `https://xyz.azurestaticapps.net`). Usay kholo

VM par workflow file lene ke liye:
```bash
cd ~/projects/my-react-app
git pull
ls .github/workflows
```

---

## Is step par possible errors

- **Subscription ya "Microsoft.Web not registered" error**: Subscriptions, phir Resource providers, `Microsoft.Web` search karke **Register** karo, phir Create dobara.
- **GitHub repo list mein nahi dikh rahi**: GitHub par Settings, phir Applications, phir Authorized OAuth Apps mein Azure Static Web Apps ko access do, ya portal mein dobara sign in karo.
- **Actions mein build fail**: failed run kholo aur error ka text bhej do. Sab se aam wajah galat `output_location` hoti hai. Workflow file mein `output_location: "dist"` hona chahiye.
- **Site khuli lekin blank/white page**: browser mein F12, phir Console dekho aur error bhej do.
- **`/about` par refresh karne se 404**: tumhari `staticwebapp.config.json` `dist` mein pahunch chuki hai, to ye nahi aana chahiye.

Jab Actions mein green tick aa jaye ya koi error aaye, to screenshot ya log bhej do. Phir hum live URL ko test karenge (Home, About, refresh test).
<img width="1099" height="753" alt="image" src="https://github.com/user-attachments/assets/0e42cdf2-58a6-439c-81b1-65ca7ea7b977" />
<img width="1051" height="721" alt="image" src="https://github.com/user-attachments/assets/ad25cdc3-969c-41b4-a3ee-46073de143da" />
<img width="1101" height="757" alt="image" src="https://github.com/user-attachments/assets/b564af5d-e6d3-4415-b8b2-d4b6aca04db8" />
Ye screen bilkul sahi hai:

| Field | Tumhari value | Sahi? |
|---|---|---|
| Build Presets | React (detected) | ✅ Azure ne repo se khud detect kiya |
| App location | `/` | ✅ |
| Api location | khali | ✅ |
| Output location | `dist` | ✅ Vite ke liye yehi chahiye |

## Ab kya karna hai

**Option 1 (seedha):** **Review + create** par click karo.

**Option 2 (pehle check):** **Next: Deployment configuration** par jao. Wahan **Deployment authorization policy** aata hai. Default **Deployment token** rakho, jo is setup ke liye sab se aasaan hai. Phir **Review + create** karo.

## Optional: Preview workflow file

**Preview workflow file** par click karke dekh sakte ho ke Azure kya file banayega. Usmein ye lines honi chahiye:

```yaml
app_location: "/"
api_location: ""
output_location: "dist"
```

## Review + create ke baad

1. Summary page par checks "Validation passed" dikhayen to **Create** dabao
2. Deployment complete hone ka intezar karo (1 se 2 minute), phir **Go to resource**
3. GitHub ke **Actions** tab mein build chalega (1 se 3 minute)
4. Green tick aane par Azure ke **Overview** mein **URL** hoga

## Possible errors

- **Validation failed: subscription / `Microsoft.Web` not registered**: Subscriptions, phir Resource providers, `Microsoft.Web` ko **Register** karo, phir Create dobara.
- **Validation failed: GitHub ya repo ka masla**: Basics tab par wapas ja kar GitHub se dobara sign in karo.
- **Actions mein build fail**: failed run ka error text bhej do.

Create hone ke baad GitHub ke Actions tab ka screenshot ya Azure ka URL bhej do, phir hum live site test karenge (Home, About, aur `/about` par refresh).
<img width="1500" height="645" alt="image" src="https://github.com/user-attachments/assets/bb664e8a-aafa-4eed-be2f-6c2dfd6920fa" />
Azure ne Static Web App ka resource bana diya hai: **"Your deployment is complete"**, resource group `my-react-app_group`.

**Ye sirf Azure ka resource hai, tumhari site abhi live nahi hui.** Site ka asli build aur deploy ab GitHub Actions karega, aur wo alag se chalta hai.

## Step 1: Go to resource

**Go to resource** par click karo. Overview page par ye cheezein dikhengi:
- **URL**: `https://<random-naam>.azurestaticapps.net`
- **Deployment history / GitHub Action runs** ka link

Shuru mein URL kholne par Azure ka default "Your web app is live and waiting for your content" wala page dikh sakta hai. Ye normal hai, kyunke abhi build chal raha hai.

## Step 2: GitHub Actions dekho

Browser mein kholo: `https://github.com/mianhamza28/my-react-app/actions`

Wahan ek workflow run hoga, naam jaisa `Add Azure Static Web Apps workflow file` ya `Azure Static Web Apps CI/CD`:

- 🟡 **Peela circle**: build chal raha hai, 1 se 3 minute ruko
- ✅ **Green tick**: deploy ho gaya
- ❌ **Laal cross**: fail hua, us run par click karke error ka text bhej do

## Step 3: Live site test karo

Green tick aane ke baad (hard refresh `Ctrl + F5` karke):

1. **Home** page: "My React App" aur button dikhna chahiye. Button dabao, count badhna chahiye
2. **About** link par click karo: `/about` khulna chahiye
3. **Refresh test**: `/about` par browser refresh karo (F5). 404 nahi aana chahiye
4. Koi galat URL (jaise `/xyz`) kholo: "404 - Page not found" tumhari React app ka dikhna chahiye

## Step 4: VM par workflow file lo

```bash
cd ~/projects/my-react-app
git pull
ls .github/workflows
```

Azure ne ye file tumhari repo mein khud commit ki hai, isliye `git pull` zaroori hai. Warna aglay `git push` par `rejected (fetch first)` error aayega.

## Possible errors

- **Actions tab mein koi run nahi dikh raha**: 1-2 minute ruko, phir refresh karo. Phir bhi na aaye to repo mein `.github/workflows/` folder check karo.
- **Build fail: `Failed to find a default file in the app artifacts folder`**: `output_location` galat hai. Workflow file mein `output_location: "dist"` hona chahiye.
- **Build fail: Node version / `npm ci` error**: failed run ka error text bhej do.
- **Site khuli lekin blank page**: F12 dabao, phir Console dekho aur error bhej do.
- **Azure ka default page hi dikhta raha**: Actions green hone ka intezar karo aur `Ctrl + F5` karo.

Jab Actions ka result (green tick ya error) aur site ka URL mil jaye, to bhej do. Phir hum final check karenge aur aglay updates ka flow (`git push` se auto deploy) test karenge.

<img width="1702" height="357" alt="image" src="https://github.com/user-attachments/assets/e7c60ba3-f9ab-4276-b5cb-a450ef90b6e3" />
<img width="793" height="480" alt="image" src="https://github.com/user-attachments/assets/d22d6835-2603-45f9-a15f-2736511acef3" />
🎉 Mubarak! Tumhari React app Azure Static Web Apps par **live** hai: `https://blue-ground-06ec76c10.6.azurestaticapps.net`

Screenshot mein navbar, heading, text aur button sab sahi dikh rahe hain. Iska matlab GitHub Actions ka build bhi pass ho gaya.

## Final checks (2 minute)

1. **Button test**: "Clicked 0 times" par click karo, count badhna chahiye
2. **About link**: **About** par click karo, `/about` page khulna chahiye
3. **Refresh test (sab se zaroori)**: `/about` page par hi **F5** dabao. Page wapas khulna chahiye, 404 nahi aana chahiye. Agar yahan 404 aaye to `staticwebapp.config.json` ka masla hai, bata dena
4. **Galat URL**: `.../xyz` kholo, "404 - Page not found" tumhari React app ka dikhna chahiye
5. **GitHub Actions**: `https://github.com/mianhamza28/my-react-app/actions` mein green tick check kar lo

## VM par Azure ki workflow file lo

Azure ne GitHub repo mein khud ek file commit ki hai (`.github/workflows/...yml`). VM par ye abhi nahi hai. Agla push karne se pehle ye chalao, warna `rejected (fetch first)` error aayega:

```bash
cd ~/projects/my-react-app
git pull
ls .github/workflows
```

## Aage update kaise karna hai

Code mein koi tabdeeli karo (e.g. `src/pages/Home.jsx` ka text), phir:

```bash
git add .
git commit -m "update home text"
git push
```

Push ke baad GitHub Actions khud build karke Azure par deploy kar dega. 1 se 3 minute baad `Ctrl + F5` karke dekho.

## Optional: kuch kaam ki cheezein

- **`VITE_APP_NAME`**: abhi heading "My React App" fallback se aa rahi hai. Badalni ho to GitHub repo mein Settings, phir Secrets and variables, phir Actions, phir **Variables** tab mein `VITE_APP_NAME` add karo. Saath hi workflow file ke build step mein `env:` ke andar `VITE_APP_NAME: ${{ vars.VITE_APP_NAME }}` bhi daalna hoga. React env variables build time par bake hote hain, isliye sirf Azure portal mein daalne se kaam nahi chalta.
- **Custom domain**: Azure portal mein Static Web App, phir **Custom domains**, wahan se apna domain jod sakte ho (free SSL milta hai).
- **VM par `gh` token**: ek baar login ho chuka hai, dobara karne ki zaroorat nahi. Bas `~/.config/gh/hosts.yml` kisi ke saath share na karna.

Step 1 se 5 ke checks mein se kisi mein masla aaye (khaas kar refresh wala test), to bata do aur main wahin se fix bata dunga.
