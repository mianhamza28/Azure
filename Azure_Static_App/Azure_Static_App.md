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

Jab Step C chala lo, to output bhej do (ya agla error), phir code files wale step par aage badhte hain.
