Azure DevOps Organization ki billing is baat par depend karti hai ke aap kitne users add karte hain aur kya use karte hain. Free tier mein zyada tar cheezein mufat hain.

**Free kya hai:**

- Pehle **5 users** (Basic plan) free hain.
- **Stakeholder** users unlimited free hain (sirf work items dekhne aur comment karne ke liye).
- Unlimited private Git repos free hain.
- **Azure Boards** aur **Azure Repos** free hain (5 users tak).
- **Azure Artifacts**: 2 GB storage free hai.
- **Azure Pipelines**: Microsoft-hosted agents par free tier milta hai, lekin naye organizations ko parallel jobs ki grant ke liye request karni padti hoti hai. Self-hosted agent par 1 free parallel job milta hai.

**Billing kab shuru hoti hai:**

- Agar 5 se zyada Basic users add karein.
- Agar extra parallel jobs (Pipelines) ya Artifacts ki free limit se zyada storage use karein.
- Ye charges tabhi lagte hain jab organization ko **Azure subscription se link** kiya ho. Agar link nahi hai, to extra cheezein khareed hi nahi sakte, is liye khud ba khud charge nahi hota.

**Ek zaroori baat:** Azure DevOps ki billing aap ki Azure subscription ke through hoti hai. Agar aap ne organization ko apni subscription se link kiya hai aur paid cheez li hai, to wo bill $200 credit se bhi kat sakta hai (credit ke andar rehte hue), warna card se.

**Kaise check karein:**
1. dev.azure.com par jayen
2. **Organization settings** mein **Billing** kholen
3. Wahan dekhen ke Azure subscription linked hai ya nahi, aur kitne paid users/parallel jobs hain

Aap DevOps ko kis kaam ke liye use karna chahte hain (code repo, pipelines, ya project management)? Us hisab se bata sakta hu ke free tier kaafi hoga ya nahi.

Achi khabar hai: **aapki organization pehle se ek Azure subscription se link hai.** Screenshot mein "Azure Subscription ID" ke neeche ID (62a65a36-...) nazar aa rahi hai, yani billing setup ho chuki hai. Ab "Set up billing" ki zaroorat nahi.

**Is page par jo dikh raha hai:**

- **Change billing:** Agar kisi aur subscription se link karna ho to ye use hota hai. Abhi zaroorat nahi.
- **Configure user billing:** Users (Basic, Basic + Test Plans) ke liye billing settings.
- **MS Hosted CI/CD: Free 1800 minutes:** Har mahine 1800 minutes free pipeline time milta hai (Microsoft-hosted agents par). Paid parallel jobs **0** hain, yani aap kuch kharid nahi rahe.
- **Self-Hosted CI/CD: 1 free:** Apne agent par 1 parallel job free hai. Paid jobs **0** hain.
- **GitHub-hosted agents: Off:** Ye usage-based billing hai. Off hai, to is ka koi charge nahi lagega.

**Matlab aapka bill abhi $0 hai.** Jab tak aap paid parallel jobs ya extra users nahi barhate, kuch charge nahi hoga.

**Ek check zaroor karein:** Ye subscription ID wahi hai jo aapki $200 credit wali subscription ki hai ya nahi. Azure Portal mein **Subscriptions** kholen aur wahan ID compare kar lein. Agar match karti hai to sab theek hai, aur agar kabhi charge lage to credit se katega.

Kya aap yeh check karna chahte hain ke ID match karti hai ya nahi, ya Pipelines chalane mein koi masla aa raha hai?



Ye dono buttons alag cheezon ki billing sambhalte hain:

**1. Change billing**
Ye batata hai ke **organization ka bill kis Azure subscription se jayega.** Abhi aapki organization ek subscription (62a65a36-...) se juri hai. Agar aap kisi dusri subscription se bill dalna chahein, ya link hi hata dena chahein, to **Change billing** use hota hai.

**2. Configure user billing**
Ye batata hai ke **organization ke users ke liye kaun si licenses khareedi jayen.** Yahan aap decide karte hain ke kitne users **Basic** (code, boards, pipelines wagairah) ya **Basic + Test Plans** par hon. Pehle 5 Basic users free hain, us se zyada users add karne par is page par paid licenses set hote hain.

**Aasan misaal:**

- **Change billing** = "Bill kis subscription se katega?"
- **Configure user billing** = "Kitne users ke paise dene hain?"

**Aapke liye:**
Abhi aap dono mein se koi bhi change na karein. Agar aap akele ya 5 se kam log kaam kar rahe hain, to user billing ka kuch karna nahi, aur subscription pehle se linked hai. Is wajah se aap ka bill abhi $0 hai.
