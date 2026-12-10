Auto SCALIng

Ab Step 2: image version 1.1.0
Portal -> Dev -> Capture -> Share image to Azure compute gallery:
•	Gallery test, image definition new (existing select karein)
•	Version 1.1.0
•	"Exclude from latest" tick na karein
•	"Automatically delete this VM" tick na karein
•	Create
Phir gallery test -> new -> Versions mein jaa kar 1.1.0 ka status Succeeded hone tak ruken. Replication mein kuch minute lag sakte hain.
Zaroori: image ka status Succeeded hone se pehle Dev ko stop na karein. Jab Succeeded ho jaye tab Dev ko Stop kar dein (portal par deallocated hona chahiye taake compute ka bill band ho).


Image ban gayi. Ye test/new/0.0.2 hai (maine 1.1.0 kaha tha, lekin aap ne 0.0.2 rakha, koi masla nahi), Status Succeeded, Replication Completed. Ab VMSS mein version 0.0.2 hi select karna hai.
Ab Dev ko Stop karein
Portal -> Dev -> Stop. Status Stopped (deallocated) hona chahiye, warna compute ka bill chalta rahega.
Step 3: VMSS banayein
Is page par upar Create VMSS ka button hai, usay dabayein. Isse image test/new/0.0.2 khud select ho kar aati hai. Phir ye values bharein:
Field	Value
Resource group / Region	ONE / East US 2
Name	psebb-vmss
Orchestration mode	Flexible
Availability zone	Zone 1 aur Zone 3 (Zone 2 nahi)
 

Image sahi hai (test/new/0.0.2 - x64 Gen2). Masla sirf Autoscaling option ka hai: wo grey hai, kyunke aap ki subscription mein Microsoft.Insights provider registered nahi hai. Iske bina autoscale rules nahi ban sakte.
Fix: Microsoft.Insights register karein
Abhi is wizard ko band na karein, naye browser tab mein:
1.	Portal -> search Subscriptions -> My Subscription kholein
2.	Left menu mein Settings -> Resource providers
3.	Search box mein Microsoft.Insights likhein
4.	Usay select karke upar Register dabayein
5.	Status Registered hone tak ruken (1 se 3 minute), beech mein Refresh karte rahein
Phir is wizard wale tab par wapas aayein aur page refresh karein (wizard ki values reset ho sakti hain, to Basics se dobara bharna pare to bharein). Ab Autoscaling radio clickable hona chahiye.
 


 
Scaling section
Ab Autoscaling radio clickable hona chahiye, usay select karein. Phir Configure scaling options (ya "Scaling configIncrease instance count by	1
Default condition ko theek karna zaroori hai
Table mein Default condition bhi hai: instances (2, 20, 2) aur CPU (80%, 20%), Schedule No. Ye wizard ne khud banayi hai. Agar ye aise hi rahi to max 20 instances tak ja sakta hai (quota aur bill ka risk), aur threshold bhi aap ke 70/30 se alag hai.
Wizard ke andar ye karein:
1.	Default condition par click karein
2.	Maximum 20 ko 4 kar dein
3.	CPU thresholds ko 70 (scale out) aur 30 (scale in) kar dein, Query duration 10
4.	Save

 

Ye wohi zone wala masla hai jo pehle bataya tha. Size Standard_D2alds_v6 sirf Zone 1 aur Zone 3 mein milta hai, lekin wizard mein Availability zone abhi 1, 2, 3, 4 sab select hain.
Fix
Wizard mein upar scroll karke Availability zones dropdown kholein:
•	Zone 2 aur Zone 4 ka tick hata dein
•	Sirf Zone 1 aur Zone 3 select rakhein
Error khud chala jayega, aur Size ke neeche wali laal line gayab ho jayegi.

 
Raasta A: Dev2 aur Dev delete karke quota free karein (mera mashwara)
Daldv6 family ka quota 4 vCPU hai, aur Dev + Dev2 (2 + 2) wahi use kar rahe hain. Deallocated VM bhi family quota nahi chhorti, sirf delete karne se free hota hai. Image 0.0.2 already Succeeded / Replication Completed hai, is liye VMSS Dev ke baghair bhi isi image se ban jayega.
1.	Pehle confirm karein ke gallery test -> new -> Versions mein 0.0.2 Succeeded hai (screenshot mein tha)
2.	Portal -> Dev2 -> Delete, aur Dev -> Delete (disks aur NICs bhi delete karne ka option aaye to tick karein)
3.	VMSS wizard mein Refresh quota dabayein. Ab 4 vCPU free dikhne chahiye, to 2 instances chal jayenge
4.	Autoscale ka max 4 se 2 kar dein, kyunke quota sirf 4 vCPU = 2 instances ka hai. Min 2, Max 2 rakhne se autoscale ka matlab khatam ho jata hai, isliye next raasta dekhein
Raasta B: Chhoti family chunein, autoscale chalane ke liye
Autoscale tabhi dikhega jab min se zyada instances ban sakein. Iske liye 1 vCPU wali size chahiye taake quota mein zyada instances aayein, ya doosri family jis ka quota khali ho:
1.	Size ke saamne Select up to 5 sizes kholein
2.	Aisi size dekhein jis ka quota khali dikhe (list mein quota status hota hai), jaise Standard_B2s_v2, Standard_B2ats_v2 ya Standard_D2as_v5
3.	Min 1 / Max 3 rakhein, taake 2 vCPU x 3 = 6 vCPU tak kisi khali family mein ban sake
Dhyan: specialized image Gen2 aur Trusted launch ke saath bani hai, is liye har size compatible nahi hoti. Agar wizard size reject kare to usay chhor kar agli try karein.
Meri sifarish
Pehle Raasta B try karein (Dev/Dev2 bachay rahenge). Size dialog mein jo sizes quota ke saath "available" dikhein, un ka screenshot bhej dein, phir main bata dunga kaunsi chunni hai. Agar koi bhi na chale, to Raasta A karein aur autoscale ko Min 1 / Max 2 par test karein (1 instance = 2 vCPU).


Haan, delete karne se application chalti rahegi, lekin sirf agar ye cheezein sahi hon. Samajh lein ke kya jata hai aur kya bachta hai.
Kya bachega (image mein)
Image test/new/0.0.2 ek alag resource hai (gallery test mein). Is mein Dev ka poora disk copy ho chuka hai: Ubuntu, nginx, dono apps (app2, psebbatch3), ~/project, aur pm2 startup service. Dev delete karne se image nahi mitti. Aap ke screenshot mein image Succeeded / Replication Completed thi, yani wo mukammal copy ban chuki hai.
VMSS isi image se naye instances banayega, to wahi apps wapas chalenge.
Kya jayega
•	Dev aur Dev2 VMs khud, aur un ki disks (agar tick karein)
•	Un par jo files image ke baad badli hon (aap ne image ke baad kuch change nahi kiya, sirf pm2 save aur nginx header image se pehle kiya tha, to wo image mein shamil hain)
•	Dev2 ka purana setup: ye purani image 1.0.0 wala hai, uski zaroorat nahi
Delete karne se pehle 3 checks (zaroori)
1.	Gallery test -> new -> Versions mein 0.0.2 ka status Succeeded aur replication Completed dikhe (ye ho chuka hai)
2.	0.0.2 Dev se bani thi, jis par pm2 service enabled thi (aap ne systemctl is-enabled pm2-azureuser se confirm kiya tha). Ye theek hai
3.	Delete karte waqt "Delete with VM" mein sirf disk aur NIC chunein, gallery ya image resource ko haath na lagayein
Ek aur baat
Delete ke baad agar kuch gadbad ho (image mein masla nikle), to wapas Dev nahi milega. Isliye mera mashwara ye hai:
•	Dev2 pehle delete karein (ye safe hai, ab kaam ka nahi)
•	Phir wizard mein Refresh quota dabayein. Agar Dev2 delete karne se sirf 2 vCPU free hue to 1 instance banega. 2 instances ke liye Dev bhi delete karna padega
•	Dev ko tab delete karein jab aap ne image ka test kar liya ho. Test ka aasan tareeqa: Min 1 / Max 1 se VMSS banaein, check karein ke apps chal rahe hain (LB ke zariye X-Served-By header aaye), phir Dev delete karein.
Sab se safe order
1.	Dev2 delete
2.	VMSS banaein: Min 1, Max 2, size Standard_D2alds_v6 (quota 2 vCPU free hoga)
3.	VMSS chalne ke baad LB se test karein, apps chal rahe hon
4.	Tab Dev delete karein, quota free ho jayega, aur VMSS mein Max 2 tak scale-out chal sakta hai
Is tarah autoscale ka test bhi ho jayega (1 se 2 instances) aur Dev image ke source ke tor par tab tak bacha rahega jab tak aap ko yakeen na ho jaye.

                                                   Phir Networking tab
•	VNet / Subnet: vnet-eastus2-2 / snet-eastus2-1
•	NIC NSG: Basic, HTTP (80) allow
•	Public IP per instance: Disabled
•	Load balancing options: Azure load balancer -> psebb-lb -> pool psebb-pool
 
 

 
 
Ab check karein
1.	Upar scroll karke dekhein ke wo laal "does not have outbound connectivity" wala error chala gaya ya nahi. LB select hone ke baad aksar chala jata hai.
2.	Scaling wale section mein Min 1 / Max 2, Default 1 hai ya nahi (quota abhi sirf 2 vCPU free hai).

Scaling wizard mein Basics tab par hai.
Kahan dekhein
1.	Upar tabs mein Basics par click karein (Basics, Spot, Disks, Networking, ...)
2.	Neeche scroll karein, Scaling section milega (jahan "Scaling mode" aur "Autoscaling" radio hai)
3.	Us ke neeche Scaling configuration box hai, us mein Configure link dabayein
4.	Default condition par click karein

heek karein
Is row ke pencil (edit) icon ko dabayein aur ye set karein:
Field	Value
Default instance count	1
Minimum	1
Maximum	2
Scale out: CPU greater than	70
Increase by	1
Scale in: CPU less than	30
Decrease by	1
Query duration	10
Phir neeche Save (ya OK) dabayein. Table mein ab (1, 2, 1) aur (70%, 30%) dikhna chahiye.
Phir
Basics tab par Instance count bhi dekh lein (agar alag se dikhe to 1), phir Review + create dabayein. Agar validation pass ho jaye to Create dabayein.
 

 

1. Instance dekhein
psebb-vmss kholein -> Instances. Ek instance Running hona chahiye. Uska naam kuch psebb-vmss_xxxx hoga, aur hostname Dev hoga (specialized image ki wajah se, ye normal hai).




Raasta 1: Search se psebb-lb kholein
1.	Portal ke upar search bar mein psebb-lb likhein
2.	Result mein Load balancers ke neeche psebb-lb par click karein
3.	Left menu mein Settings ke andar Backend pools dhoondein (agar menu chhota ho to scroll karein)
4.	psebb-pool par click karein
Agar search mein psebb-lb na aaye to Load balancers likh kar search karein, list mein psebb-lb milega.
Raasta 2: Seedha VMSS se dekhein
Agar LB ka page nahi mil raha, to VMSS se bhi check ho jata hai:
1.	Virtual machine scale sets -> psebb-vmss
2.	Left menu mein Networking (ya Settings -> Networking)
3.	Wahan Load balancing tab/section mein psebb-lb aur psebb-pool dikhna chahiye
instance ban gaya hai: psebb-vmss_f08cc881, Status Running. Is list mein ab sirf yehi VM dikh rahi hai, yani Dev aur Dev2 is list mein nahi hain (Dev2 aap ne delete kar di thi, Dev ka filter ya status dekh lein, lekin ye abhi zaroori nahi).
Ab asli sawal ye hai ke ye LB ke peeche Up hai ya nahi. Terminal se test chalayein:
bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
Nateeja kya matlab hai
•	X-Served-By: dev-172.16.x.x aaye: sab theek hai. Instance LB ke peeche chal raha hai, apps boot par khud start ho gayi (pm2 startup kaam kar gaya). Backend pool ka display bas der se update hota hai.



 

 
SSH ki zaroorat nahi hai. Ye Connect page SSH ke liye hai, lekin is instance par public IP nahi hai (172.16.0.4 private hai), isliye aap ke laptop se SSH ho hi nahi sakta. Ise chhor dein.
Load dalne ke liye Run command use karein, jo Azure ke andar se chalta hai:
Run command kahan hai
Isi VM page (psebb-vmss_f08cc881) par left menu mein neeche scroll karein:
1.	Operations ke andar Run command dhoondein (search box mein run command likhein to seedha mil jata hai)
2.	RunShellScript par click karein
3.	Box mein ye paste karein:


systemd-run --unit=burn1 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
systemd-run --unit=burn2 --property=RuntimeMaxSec=1200 /bin/sh -c 'while :; do :; done'
 

 
Autoscale kaam kar gaya: ab 2 instances Running hain (psebb-vmss_f08cc881 purana, psebb-vmss_755650ac naya). Dono ka Computer name Dev hai, jo specialized image ki wajah se normal hai.
Kitni der baad Up hua
Load lagne ke baad lagbhag 15 se 20 minute mein naya instance aaya. Is mein ye sab waqt shamil hai:
Marhala	Lagbhag waqt
CPU ka average 10 minute window mein 70% se upar jana	5 se 10 min
Autoscale ka check (har 1 min) aur scale-out trigger	1 min
Naya instance create hona aur boot (specialized image)	3 se 5 min
LB health probe ka instance ko Up karna	1 se 2 min
Exact waqt Scaling -> Run history mein scale-out event ke timestamp se dekh sakte hain.
Kitni der baad Down hoga (scale-in)
Scale-in tab hota hai jab CPU 30% se neeche aaye. Is ke liye:
1.	Load khatam hona: burn units 20 minute (1200 sec) baad khud ruk jate hain. Agar jaldi chahiye to Run command mein systemctl stop burn1 burn2 chalayein
2.	Query duration 10 min: autoscale pichle 10 minute ka average dekhta hai, to CPU gir kar average 30% se neeche aane mein lagbhag 10 minute lagte hain
3.	Cool down 5 min (aur instance delete hone mein 1 se 2 min)
Yani load band hone ke baad total lagbhag 12 se 20 minute mein instance 2 se 1 ho jayega. Scale-in mein hamesha sab se naya ya default policy ke mutabiq ek instance delete hota hai.
Dekhne ke liye VMSS -> Instances refresh karte rahein, aur Scaling -> Run history mein "scale in" event dikhega.
Ab verify karein
Terminal se:
bash
for i in {1..10}; do curl -sI -m 5 http://20.7.109.147/ | grep -i x-served-by; done
Do alag IPs aani chahiye (dev-172.16.0.4 aur naye instance ka IP, jaise dev-172.16.0.5). Agar sirf ek IP aaye to 2 se 3 minute ruken, naye instance ka health probe abhi Up ho raha hoga.
Ek baat: ye 2 instances Dev delete na hone ki surat mein quota ki hadd par hain (4 vCPU). Test ke baad cost bachane ke liye psebb-vmss delete kar dein, ya Min 1 par rehne dein jab load nahi hai.


