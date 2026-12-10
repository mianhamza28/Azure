# Azure VMSS + Load Balancer + Autoscale: Complete Guide (Roman Urdu)

Is guide mein wohi sab kuch hai jo hum ne step by step kiya: standalone VM `Dev` se image banana, us image se **VM Scale Set (VMSS)** banana, purane `psebb-lb` ke peeche lagana, **autoscale** rules lagana, load test karna, aur har error ka hal.

---

## Fehrist (Contents)

1. [Setup ka khulasa](#1-setup-ka-khulasa)
2. [Zaroori concepts](#2-zaroori-concepts)
3. [Shuru karne se pehle checks](#3-shuru-karne-se-pehle-checks)
4. [Step 1: Dev VM tayyar karein](#4-step-1-dev-vm-tayyar-karein)
5. [Step 2: Compute Gallery image version banayein](#5-step-2-compute-gallery-image-version-banayein)
6. [Step 3: Microsoft.Insights register karein](#6-step-3-microsoftinsights-register-karein)
7. [Step 4: VMSS banayein (Basics)](#7-step-4-vmss-banayein-basics)
8. [Step 5: Autoscale condition set karein](#8-step-5-autoscale-condition-set-karein)
9. [Step 6: Networking aur Load Balancer](#9-step-6-networking-aur-load-balancer)
10. [Step 7: Review + Create](#10-step-7-review--create)
11. [Step 8: Verify karein](#11-step-8-verify-karein)
12. [Step 9: Autoscale ka load test](#12-step-9-autoscale-ka-load-test)
13. [Step 10: Scale-in (instances wapas kam hona)](#13-step-10-scale-in-instances-wapas-kam-hona)
14. [Quota ka masla aur uske raaste](#14-quota-ka-masla-aur-uske-raaste)
15. [Errors aur unke hal (Troubleshooting)](#15-errors-aur-unke-hal-troubleshooting)
16. [Cost aur cleanup](#16-cost-aur-cleanup)
17. [Final checklist](#17-final-checklist)
18. [Commands ka quick reference](#18-commands-ka-quick-reference)

---

## 1. Setup ka khulasa

| Cheez | Value |
|---|---|
| Region | East US 2 |
| Resource group | `ONE` (portal par `one` dikhta hai) |
| Source VM (image ka source) | `Dev` |
| Compute Gallery | `test` |
| Image definition | `new` |
| Image version (jo hum ne banayi) | `0.0.2` |
| VMSS name | `psebb-vmss` |
| VMSS mode | Flexible |
| Size | `Standard_D2alds_v6` (2 vCPU, 4 GiB) |
| Zones | 1 aur 3 |
| VNet / Subnet | `vnet-eastus2-2` / `snet-eastus2-1` (172.16.0.0/24) |
| Load balancer | `psebb-lb` (public IP `20.7.109.147`) |
| Backend pool | `psebb-pool` |
| Apps (pm2 se chalti hain) | `app2`, `psebbatch3` |
| Web server | nginx, site file `/etc/nginx/sites-available/psebbatch3` |
| Final autoscale | Min 1 / Max 2, scale-out CPU > 70%, scale-in CPU < 30% |

**Traffic ka raasta:**

```
Internet -> psebb-lb (20.7.109.147:80) -> psebb-pool -> VMSS instances (nginx -> pm2 apps)
```

---

## 2. Zaroori concepts

- **Autoscale sirf VMSS se hota hai.** Standalone VMs (`Dev`, `Dev2`) autoscale nahi ho sakti.
- **Specialized image:** `Dev` se capture ki hui image mein `Dev` ka poora state (username, hostname, `~/project`, services) aata hai. Dobara generalize karne ki zaroorat nahi, aur `waagent -deprovision` se `~/project` mitne ka risk bhi nahi.
- **Specialized image ki do khaasiyatein:**
  - Har instance ka **hostname/computer name `Dev`** hota hai (Instances list mein sab `Dev` dikhenge, ye normal hai).
  - Login username/password wohi rehte hain jo `Dev` ke the (VMSS wizard ki SSH key ignore ho jati hai).
- **pm2 startup service image mein honi chahiye.** Pehli image `1.0.0` mein `pm2 startup` service nahi thi, is liye naye instance par apps boot ke baad start nahi hoti, 502 aata, health probe `Down` rehta. Is liye `Dev` par pehle `pm2 startup` + `pm2 save` verify kiya aur **nayi image version** li.
- **Flexible VMSS** instances ko normal VMs ki tarah dikhata hai (VM list mein bhi `psebb-vmss_xxxx` naam se aate hain).
- **Autoscale ka decision window:** "Query duration" jitne minute ka average CPU dekh kar scale-out/in hota hai.

---

## 3. Shuru karne se pehle checks

| Check | Kyun zaroori hai |
|---|---|
| Subscription type (Free trial ya Pay-as-you-go) | **Free trial par quota increase nahi hota** ("Ineligible for quota adjustments"). Is se tay hota hai ke max kitni instances banengi |
| Portal -> Subscriptions -> **Usage + quotas**, region East US 2, `Standard Daldv6 Family vCPUs` | Hamare case mein limit **4 vCPU** thi (= 2 instances of 2 vCPU) |
| Chalti (allocated) VMs ka hisaab | Running VMs vCPU quota istemal karti hain. Deallocated (Stopped (deallocated)) VM quota nahi rokti. VM sirf "Stopped" (deallocated nahi) ho to compute aur quota dono chalte rehte hain |
| Image version `1.0.0` nahi, nayi (`0.0.2`) use ho | Purani mein pm2 startup nahi tha |
| Zones 1 aur 3 | `Standard_D2alds_v6` Zone 2 mein nahi milta |
| NSG mein port 80 allow | Standard LB ke saath NSG ke bina traffic block hota hai |
| Microsoft.Insights provider registered | Iske bina Autoscaling option grey rehta hai |

---

## 4. Step 1: Dev VM tayyar karein

Sirf `Dev` start karein (agar `Dev2` abhi chalti hai to usay band rakhein).

1. Portal -> `Dev` -> **Start**, 1 se 2 minute ruken
2. Overview se public IP dobara dekhein (start ke baad badal sakti hai)
3. SSH karein aur check karein:

```bash
hostname
systemctl is-enabled pm2-azureuser
pm2 status
```

**Expected output:**

```text
Dev
enabled
(app2 aur psebbatch3 dono: online)
```

4. nginx header badlein taake LB test mein har instance alag nazar aaye:

```bash
sudo nano /etc/nginx/sites-available/psebbatch3
```

`add_header X-Served-By ...` wali line ko ye kar dein:

```nginx
    add_header X-Served-By "$hostname-$server_addr" always;
```

5. Test, reload aur pm2 save:

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sI http://localhost/ | grep -i x-served-by
pm2 save
```

**Notes:**
- Localhost par `X-Served-By: dev-127.0.0.1` aana normal hai. LB ke zariye `dev-172.16.x.x` aayega.
- Agar reload ke foran baad purani value (jaise sirf `dev`) aaye, to command dobara chalayein, naya header aa jayega.
- `pm2 save` zaroori hai taake reboot ke baad wahi apps wapas start hon.

---

## 5. Step 2: Compute Gallery image version banayein

1. Portal -> `Dev` -> **Capture** -> **Share image to Azure compute gallery**
2. Target gallery: `test`
3. Target VM image definition: **Select existing** -> `new`
   - **"Create new" na chunein.** Warna error aata hai: *"The publisher, offer, sku combination must be unique in the gallery"*, kyunke `new` pehle se maujood hai
4. Version number daalein (hamare case mein **`0.0.2`**; `1.1.0` bhi chalta, bas pehle se maujood version se bara/alag hona chahiye)
5. **"Exclude from latest" tick na karein**
6. **"Automatically delete this VM" tick na karein**
7. **Create**
8. Gallery `test` -> `new` -> **Versions** mein version kholein. Jab tak ye na ho:
   - **Status: Succeeded**
   - **Replication status: Completed**
   
   tab tak `Dev` ko Stop na karein

Phir `Dev` ko **Stop** karein aur dekhein ke status **Stopped (deallocated)** ho.

---

## 6. Step 3: Microsoft.Insights register karein

Agar VMSS wizard mein **Autoscaling** radio grey ho aur likha ho *"Subscription needs Microsoft.Insights registration to use autoscaling"*:

1. Portal -> **Subscriptions** -> apni subscription
2. **Settings** -> **Resource providers**
3. `Microsoft.Insights` search karein, select karein, **Register** dabayein
4. Status **Registered** hone tak ruken (1 se 3 minute), **Refresh** karte rahein
5. VMSS wizard wala tab refresh karein (values reset hon to dobara bharein)

---

## 7. Step 4: VMSS banayein (Basics)

Shuruat is tarah karein: Gallery -> `test` -> `new` -> version `0.0.2` -> **Create VMSS**. Isse image khud select ho kar aati hai (breadcrumb mein `new (test/new) > 0.0.2 (test/new/0.0.2)` dikhega).

| Field | Value |
|---|---|
| Subscription | My Subscription |
| Resource group | `ONE` |
| Name | `psebb-vmss` |
| Region | East US 2 |
| Orchestration mode | **Flexible** |
| Availability zone | **Sirf Zone 1 aur Zone 3** (Zone 2 aur 4 ka tick hata dein) |
| Image | `test/new/0.0.2 - x64 Gen2` (exact version, `latest` nahi) |
| VM architecture | x64 |
| Size | `Standard_D2alds_v6` |
| Security type | Trusted launch (image ke mutabiq) |

**Agar size ke neeche ye error aaye:**

> Standard_D2alds_v6: This size is not available in zone 1,2,3,4. Zones '1,3' are supported

Hal: Availability zone mein se **2 aur 4** hata dein, sirf **1 aur 3** rakhein.

Aam tor par ye cheezein Review mein dikhengi (sab theek hain): Authentication type *SSH public key* aur `psebb-vmss_key` (specialized image mein ignore hota hai), Upgrade mode *Manual*, Security *Trusted launch*, Disk controller *NVMe*.

---

## 8. Step 5: Autoscale condition set karein

Basics tab mein **Scaling** section: **Scaling mode = Autoscaling** chunein, phir **Scaling configuration -> Configure**.

### Final settings (jo hum ne rakhi)

| Setting | Value | Wajah |
|---|---|---|
| Condition | **Default condition** (sirf yehi rakhein) | Wizard khud banati hai |
| Default instance count | **1** | Quota sirf 4 vCPU |
| Minimum | **1** | |
| Maximum | **2** | 2 x 2 vCPU = 4 vCPU quota |
| Scale out: CPU greater than | **70** | |
| Increase instance count by | **1** | |
| Scale in: CPU less than | **30** | Scale-out se kaafi neeche, taake instances baar baar na chadhein/utrein |
| Decrease instance count by | **1** | |
| Query duration | **10** minutes | Default 60 bohat der laga deta hai |
| Schedule | **Koi schedule na lagayein** (Default condition ka Schedule = *No*) | Neeche dekhein |

> Agar aap ke paas bara quota hai (pay-as-you-go) to **2 / 2 / 4** ya **1 / 1 / 3** rakh sakte hain. Rule ye hai: **Maximum x 2 vCPU <= quota**.

### Wizard mein jo galtiyan hui thin (taake dobara na hon)

| Galti | Sahi tareeqa |
|---|---|
| **Default instance count mein `70`** likh diya (CPU threshold wali value) | Default count `1` (ya `2`) rakhein |
| **Maximum khali** chora, error: *"maximum count must be greater than the minimum count..."* | Maximum bharna lazmi hai, aur Default <= Maximum honi chahiye |
| Alag condition (`pseb-lb`) banayi **"Specify start/end dates"** aur timezone **UTC-12:00** ke saath | Is se condition ghalat waqt par shuru ya end ho jati hai. Alag condition **delete** karein, sirf Default condition rakhein |
| "Repeat specific days" mein *"At least one day must be selected"* | Agar schedule wali condition rakhni ho to Monday se Sunday sab din select karein, timezone `(UTC+05:00) Islamabad, Karachi`. Lekin aasan raasta: schedule na lagayein |
| Default condition mein **Max 20** aur **(80%, 20%)** thay | Is condition ko edit karke hamari values (70/30, Max 2) karein, warna 20 instances ka risk |
| Scale-in threshold **20** reh gaya | **30** kar dein |

Wizard ki table mein sahi row aisi dikhni chahiye: **Instance Count (1, 2, 1)** aur **CPU Threshold (70%, 30%)**, Schedule **No**.

---

## 9. Step 6: Networking aur Load Balancer

Networking tab par ye settings:

### 9.1 Virtual network aur subnet

Wizard by default **"(New) vnet-eastus2"** aur **"(New) snet-eastus2-1" (172.17.0.0/24)** bana raha hota hai. Ye **galat** hai (naya alag network). LB ke peeche lagane ke liye:

| Field | Value |
|---|---|
| Virtual network | **`vnet-eastus2-2`** (jis ke saath "(New)" na ho) |
| Subnet | **`snet-eastus2-1` (172.16.0.0/24)** |

VMSS ka VNet baad mein badla nahi ja sakta, is liye pehle hi sahi chunein.

### 9.2 NIC edit karein (pencil icon, `vnet-eastus2-2-nic01`)

| Field | Value |
|---|---|
| NIC network security group | **Basic** |
| Public inbound ports | **Allow selected ports** |
| Select inbound ports | **HTTP (80)** |
| Public IP address | **Disabled** (LB hi front hai) |
| Accelerated networking | Enabled (size ki wajah se zaroori, badal nahi sakte) |

Phir **OK**. Table mein *Create public IP = No* aur *Network security = Basic* dikhna chahiye.

> SSH (22) is liye nahi kholi ke instances par public IP nahi hai (neeche "Instances tak pohanchna" dekhein).

### 9.3 Load balancing

| Field | Value |
|---|---|
| Load balancing options | **Azure load balancer** |
| Select a load balancer | **`psebb-lb`** |
| Select a backend pool | **`psebb-pool`** |

Narangi warning ("update NSG port configuration") sirf yaad dihani hai. Port 80 NIC NSG mein pehle hi allow kiya hua hai.

### 9.4 Outbound connectivity ka laal error

> The virtual machine scale set with Flexible orchestration mode does not have outbound connectivity...

Ye tab dikhta hai jab tak load balancer select nahi hota. `psebb-lb` aur pool select karne ke baad hamare case mein **error chala gaya**.

Agar phir bhi rahe: Review + create dabayein. Validation pass ho jaye to aage barhein (apps image mein pehle se hain, instances ko apt/npm ki zaroorat nahi). Agar validation fail kare to `psebb-lb` -> **Outbound rules** -> **Add**: backend pool `psebb-pool`, protocol All, idle timeout 4 min, ports per instance 1000 (manual).

---

## 10. Step 7: Review + Create

1. **Review + create** dabayein
2. **Validation passed** (hara tick) dikhe
3. Dobara check: Scaling configuration mein **(1, 2, 1)** aur **(70%, 30%)**
4. **Create** dabayein (sirf validation pass se VMSS nahi banta, **Create** zaroor dabana hai; hum se ek baar ye reh gaya tha aur VMSS list khali thi)
5. Agar *"Download private key and create resources"* popup aaye to key download kar lein
6. Deployment 3 se 8 minute leti hai. Ghanti (bell) icon par status dekhein

**Success ki nishani:** VMSS list mein `psebb-vmss`, Provisioning state **Succeeded**, Status **All succeeded**.

Agar list khali ho: bell icon ya Resource groups -> `ONE` -> **Deployments** mein error dekhein.

---

## 11. Step 8: Verify karein

### 11.1 Instance dekhein

VMSS -> **Instances** ya Virtual machines list: `psebb-vmss_xxxxxxxx`, Status **Running**, Computer name **`Dev`** (normal).

### 11.2 Backend pool

Portal -> `psebb-lb` -> **Settings -> Backend pools** -> `psebb-pool`.
Hamare case mein page par `psebb-pool (1)` aur Resource name/IP mein `-` dikha, magar traffic phir bhi sahi chal raha tha. Is page ka display der se update ho sakta hai, isliye asli test curl hai.

### 11.3 Curl test (apne computer ke terminal se)

```bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
```

**Hamara result (1 instance par):**

```text
X-Served-By: dev-172.16.0.4
X-Served-By: dev-172.16.0.4
... (8 lines)
```

- Ye sahi hai: instance LB ke peeche `Up` hai, apps boot par khud start ho gayi (pm2 startup kaam kar gaya).
- 10 mein se 8 lines aayi, yani 2 requests 5 second (`-m 5`) mein jawab nahi de saki. Ek hi instance ke saath kabhi kabhi hota hai. Zyada ho to `-m 10` try karein ya LB Health probe dekhein.
- Browser mein bhi `http://20.7.109.147/` khol kar app check karein.

**Nateeje ka matlab:**

| Result | Matlab |
|---|---|
| `dev-172.16.x.x` | Sab theek |
| Timeout / kuch nahi | 2 se 3 minute ruken (health probe). Phir pool aur health probe (HTTP, 80, `/`) check karein |
| 502 Bad Gateway | nginx chal raha hai magar apps nahi: pm2 startup service image mein nahi thi (purani image use hui) |

---

## 12. Step 9: Autoscale ka load test

### 12.1 Instances tak pohanchna (SSH ke baghair)

Instances par public IP nahi hai, is liye VM page ka **Connect** (`ssh azureuser@172.16.0.4`) laptop se kaam nahi karega. Iski jagah **Run command** use karein:

VMSS -> **Instances** -> instance -> left menu mein `Run command` search karein -> **RunShellScript**.

### 12.2 CPU load lagayein

Instance 2 vCPU ka hai, is liye 2 processes:

```bash
systemd-run --unit=burn1 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
systemd-run --unit=burn2 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
```

Ye 20 minute (1200 sec) baad khud ruk jate hain.

**Output mein ye aana chahiye:** `Running as unit: burn1.service` aur `burn2.service`.

**Agar ye error aaye:**

```text
Failed to start transient service unit: Unit burn1.service was already loaded or has a fragment file.
```

Matlab units pehle se load hain (command pehle chal chuki). Check karein:

```bash
systemctl list-units 'burn*' --all --no-pager
uptime
top -bn1 | head -15
```

Agar `top` mein do `sh` processes 90 se 100% CPU par hain aur `%Cpu(s)` mein idle ~0, to load lag raha hai, kuch aur nahi karna. Agar chal nahi rahe to naye naam se:

```bash
systemctl stop burn1 burn2 2>/dev/null
systemctl reset-failed 2>/dev/null
systemd-run --unit=loadtest1 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
systemd-run --unit=loadtest2 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
```

**Hamare case mein** `top` mein 100% aur 90.9% CPU, load average 2.23 tha, yani load sahi laga.

### 12.3 Scale-out dekhna

- VMSS -> **Instances** refresh karte rahein
- Naya instance `Creating` -> `Running` hoga

**Hamara result:** 2 instances `Running` ho gaye: `psebb-vmss_f08cc881` (purana) aur `psebb-vmss_755650ac` (naya), dono ka Computer name `Dev`. Yani **autoscale scale-out kamyab raha.**

### 12.4 Scale-out mein kitna waqt lagta hai (andazan)

| Marhala | Lagbhag waqt |
|---|---|
| 10 minute window ka average CPU 70% se upar jana | 5 se 10 min |
| Autoscale check aur trigger | ~1 min |
| Naya instance create aur boot | 3 se 5 min |
| LB health probe se `Up` hona | 1 se 2 min |
| **Kul** | **lagbhag 10 se 20 minute** |

Ye andaza hai. **Asal waqt** VMSS -> **Scaling -> Run history** mein scale-out event ke timestamp se dekhein.

### 12.5 Dobara curl

```bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
```

Ab do alag IPs aani chahiye (`dev-172.16.0.4` aur naye instance ki IP). Sirf ek IP aaye to 2 se 3 minute ruken, naye instance ka health probe `Up` ho raha hota hai.

### 12.6 Run history kahan hai

1. VMSS `psebb-vmss` -> left menu **Settings -> Scaling**
2. Upar tab **Run history** (instance count ka chart, time range badal sakte hain, jaise Last 6 hours)
3. Chart ke upar **Operations log / Show more details** se event ka exact waqt
4. Alternate: VMSS -> **Activity log**, search `Autoscale` (scale up/down actions)

---

## 13. Step 10: Scale-in (instances wapas kam hona)

Load jaldi band karna ho to Run command mein:

```bash
systemctl stop burn1 burn2
```

(Agar naye naam se chalaya tha: `systemctl stop loadtest1 loadtest2`.)

**Kab down hoga:**

| Marhala | Lagbhag waqt |
|---|---|
| Load khatam, 10 minute window ka average CPU 30% se neeche aana | ~10 min |
| Cool down | ~5 min |
| Instance delete hona | 1 se 2 min |
| **Kul** | **load band hone ke baad lagbhag 12 se 20 minute** |

Burn units agar band na karein to 20 minute baad khud ruk jate hain, phir ye waqt shuru hota hai. Run history mein **scale in** event aur Instances mein 2 se 1 hona dekhein. Is mein andaza hai, exact waqt Run history se lein.

---

## 14. Quota ka masla aur uske raaste

**Hamara masla:** VMSS wizard mein ye error aaya:

> Standard_D2alds_v6: 4 vCPUs are needed for this configuration, but only 0 vCPUs (of 4) remain for the standard Daldv6 Family vCPUs.

Quota 4 vCPU tha aur wo `Dev` / `Dev2` jaisi chalti VMs ne bhar rakha tha. **Request quota** dabaya to likha aaya: *"Ineligible for quota adjustments. Free trials are not eligible for quota adjustment."*

**Raaste:**

| Raasta | Kya karna hai | Dhyan |
|---|---|---|
| A. Quota free karein | Zaroorat se baahar VMs (`Dev2`) **delete** karein (ya deallocate karein), phir wizard mein **Refresh quota** | Hamare case mein `Dev2` delete kiya aur error chala gaya |
| B. Doosri size/family | **Select up to 5 sizes** mein aisi size chunein jis ki family ka quota khali ho | Image Gen2 + Trusted launch hai, har size compatible nahi hoti |
| C. Subscription upgrade | Pay-as-you-go karne par quota increase request ho sakti hai | Kharcha shuru ho jata hai, soch kar |

**Hisaab ka rule:** `max instances x vCPU per instance <= family quota`. Is liye 4 vCPU quota par 2 vCPU wali size ke saath **Max 2** rakha.

**`Dev` ko delete karne se pehle:** image version `0.0.2` alag resource hai (gallery `test`), `Dev` delete karne se wo nahi mitti. Lekin `Dev` delete karne ke baad dobara image banane ka option nahi rahega, is liye pehle VMSS ko test kar lein, phir delete karein (zaroorat ho to).

> Note: Agar `Dev` sirf Stopped (deallocated) ho to wo quota nahi rokti. Is liye quota free karne ke liye sirf Stop karna kaafi ho sakta hai, delete lazmi nahi. Subscription ke **Usage + quotas** page par asal vCPU usage dekh kar faisla karein.

---

## 15. Errors aur unke hal (Troubleshooting)

| Error / Masla | Wajah | Hal |
|---|---|---|
| *The publisher, offer, sku combination must be unique in the gallery* | Capture wizard mein **Create new definition** select ho gaya | Wizard mein **Select existing** -> `new`, naya version number daalein |
| Autoscaling radio grey: *Subscription needs Microsoft.Insights registration* | Provider registered nahi | Subscriptions -> Resource providers -> `Microsoft.Insights` -> Register |
| *Standard_D2alds_v6: not available in zone 1,2,3,4. Zones '1,3' are supported* | Sab zones select hain | Sirf Zone 1 aur 3 |
| *4 vCPUs needed ... 0 vCPUs (of 4) remain* | Family quota bhara hua | Section 14 |
| *Ineligible for quota adjustments. Free trials are not eligible* | Free trial subscription | Quota free karein ya upgrade |
| *Default instance count 70*, *Maximum cannot be empty* | Fields galat bhare | Default 1 (ya 2), Min, Max bharein |
| Default condition mein Max 20, (80%, 20%) | Wizard ki default values | Edit karke hamari values |
| Do conditions (`pseb-lb` schedule wali + Default) | Extra condition ban gayi | Extra wali delete, sirf Default |
| Schedule: UTC-12 aur "Specify start/end dates" | Schedule ghalat | Schedule na lagayein |
| VNet **(New) vnet-eastus2** | Wizard naya network bana raha tha | `vnet-eastus2-2` / `snet-eastus2-1` chunein |
| NIC: Create public IP = Yes, Public inbound ports = None | Defaults | Public IP Disabled, Allow selected ports -> HTTP (80) |
| *VMSS with Flexible mode does not have outbound connectivity* | LB abhi select nahi tha | `psebb-lb` / `psebb-pool` select karein, warna Outbound rule |
| VMSS list khali (*No virtual machine scale sets to display*) | **Create** nahi dabaya (sirf Validation passed tha) | **Create** dabayein |
| Backend pool mein `-` aur sirf `(1)` | Display delay | Curl test karein, instance Running ho to chal raha hota hai |
| Connect page par SSH `172.16.0.4` | Private IP, public IP nahi | SSH nahi, **Run command** use karein |
| *Unit burn1.service was already loaded* | Command pehle chal chuki | `systemctl list-units 'burn*'`, `top`; ya naye naam |
| Instance par apt/npm nahi chalta | Public IP nahi, outbound nahi | Apps image mein pehle se hain, zaroorat nahi |
| 502 Bad Gateway | pm2 apps start nahi (purani image) | Nayi image jis mein `pm2 startup` + `pm2 save` ho |
| 10 mein se kuch requests timeout | Ek instance, `-m 5` timeout | `-m 10` ya thori der baad dobara |

---

## 16. Cost aur cleanup

- `Standard_D2alds_v6` portal par lagbhag **$69.50/month** dikha tha.
- Aksar do instances 24x7 chalne par lagbhag **$139/month** (LB aur IPs alag).
- Seekhne ke liye Min 1 / Max 2 behtar hai.
- Compute ka bill sirf **Running** instances ka aata hai. Deallocated VM ka compute bill nahi aata (disk aur image ka storage bill aata hai).

**Kaam khatam hone par:**

1. Pehle load band karein: `systemctl stop burn1 burn2`
2. VMSS delete karein: VMSS `psebb-vmss` -> **Delete** (sab instances saath hatt jati hain)
3. `Dev` ko **Stopped (deallocated)** rakhein (image ka source, zaroorat par dobara image ban sakti hai)
4. Gallery image version `0.0.2` rehne dein jab tak zaroorat ho
5. Agar `psebb-lb` aur uski public IP bhi nahi chahiye to wo bhi delete karein, warna unka kharcha chalta rahega

---

## 17. Final checklist

- [ ] `Dev` par `pm2-azureuser` **enabled**, `app2` aur `psebbatch3` **online**, `pm2 save` ho chuka
- [ ] nginx header `X-Served-By "$hostname-$server_addr"` laga, `nginx -t` OK
- [ ] Image version (jaise `0.0.2`): **Succeeded** aur **Replication Completed**
- [ ] `Microsoft.Insights` **Registered**
- [ ] VMSS: Flexible, East US 2, Zone **1 aur 3**, size `Standard_D2alds_v6`, image exact version
- [ ] VNet `vnet-eastus2-2`, subnet `snet-eastus2-1`
- [ ] NIC: Basic NSG, **HTTP (80)** allow, Public IP **Disabled**
- [ ] LB `psebb-lb`, pool `psebb-pool`
- [ ] Autoscale: sirf Default condition, **(1, 2, 1)** aur **(70%, 30%)**, query duration 10
- [ ] Validation passed **aur Create dabaya**
- [ ] Curl test: `X-Served-By: dev-172.16.x.x`
- [ ] Load test ke baad 2 instances (scale-out)
- [ ] Load band karne ke baad 1 instance (scale-in)
- [ ] Kaam khatam: VMSS delete, `Dev` deallocated

---

## 18. Commands ka quick reference

**Dev par (SSH):**

```bash
hostname
systemctl is-enabled pm2-azureuser
pm2 status
pm2 save
sudo nano /etc/nginx/sites-available/psebbatch3
sudo nginx -t && sudo systemctl reload nginx
curl -sI http://localhost/ | grep -i x-served-by
```

nginx line:

```nginx
add_header X-Served-By "$hostname-$server_addr" always;
```

**LB test (apne computer se):**

```bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
```

**Load lagana (Run command -> RunShellScript):**

```bash
systemd-run --unit=burn1 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
systemd-run --unit=burn2 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
```

**Load check karna:**

```bash
systemctl list-units 'burn*' --all --no-pager
uptime
top -bn1 | head -15
```

**Load band karna:**

```bash
systemctl stop burn1 burn2
```

**Naye naam se load (agar "already loaded" aaye):**

```bash
systemctl stop burn1 burn2 2>/dev/null
systemctl reset-failed 2>/dev/null
systemd-run --unit=loadtest1 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
systemd-run --unit=loadtest2 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
```

**Portal ke raaste (yaad rakhne ke liye):**

| Kaam | Jagah |
|---|---|
| Image version dekhna | Gallery `test` -> `new` -> Versions |
| Quota dekhna | Subscriptions -> Usage + quotas -> East US 2 -> `Daldv6` |
| Provider register | Subscriptions -> Resource providers -> `Microsoft.Insights` |
| Autoscale rules | VMSS -> Settings -> **Scaling** -> Configure |
| Scale events | VMSS -> Scaling -> **Run history** (ya Activity log) |
| Instances | VMSS -> **Instances** |
| LB pool | `psebb-lb` -> Settings -> **Backend pools** |
| Health probe | `psebb-lb` -> Settings -> **Health probes** |
| Deployment errors | Resource groups -> `ONE` -> **Deployments** (ya bell icon) |
