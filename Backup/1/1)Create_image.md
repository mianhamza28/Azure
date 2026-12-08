Azure mein VM ki image (backup/clone ke liye) lene ke do tareeqe hain. Aap ka maqsad "baad mein isi jaisi VM banana" hai to **Image** use karein, aur sirf backup chahiye to **Snapshot**.

## Option 1: VM ki Image (Capture)

Is se aap naye VMs isi image se bana sakte hain (jis mein aap ka Nginx, PM2, app sab hoga).

**Portal se:**
1. Azure portal mein apni VM kholein.
2. Upar **Capture** par click karein.
3. **Share image to Azure Compute Gallery** select karein (ye ab recommended tareeqa hai).
4. Target gallery select karein ya naya banayein, **Image definition** naya banayein (naam, publisher, offer, SKU), aur version number dein (maslan `1.0.0`).
5. **Review + create** karein.

**Zaroori baat:** Agar aap is image se naye VMs banana chahte hain to pehle VM ko **generalize** karna behtar hai:
```bash
sudo waagent -deprovision+user -force
```
Phir portal mein VM ko **Stop (deallocate)** karein aur capture karein.

**Warning:** `deprovision+user` ke baad ye VM dobara use nahi hoti (login users aur SSH keys hat jati hain). Agar aap ko ye wali VM bhi chalani hai to capture se pehle **VM ka snapshot** le lein, ya Capture mein option "Automatically delete this virtual machine after creating the image" band rakhein aur generalize na karein (specialized image banayein).

## Option 2: Disk Snapshot (sab se aasan backup)

Sirf backup chahiye to ye behtar hai, VM par koi asar nahi parta:
1. VM kholein, left menu mein **Disks** par jayein.
2. **OS disk** ke naam par click karein.
3. Upar **Create snapshot** dabayein.
4. Naam dein, **Snapshot type: Full** select karein, **Review + create**.

Baad mein is snapshot se naya disk bana kar naya VM bana sakte hain.

## Option 3: Azure Backup (automatic, regular)

VM ke menu mein **Backup** par jayein, Recovery Services vault banayein, daily policy select karein aur **Enable backup** karein. Ye automatic daily backup leta rahega.

## Mashwara

- **Abhi sirf safety chahiye:** Snapshot lein (2 minute ka kaam).
- **Aage isi jaisi VMs banani hain:** Image (Compute Gallery) lein.
- **Production mein:** Azure Backup enable karein.

Snapshot/image lene se pehle `pm2 save` zaroor chala lein, taake app ka process list save rahe.

Aap ka maqsad kya hai, backup ya naye VMs clone karna? Us hisab se main exact steps bata dunga.
