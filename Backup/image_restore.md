Image kahan dikhegi, ye is par depend karta hai ke aap ne kaunsa tareeqa use kiya.

## Compute Gallery wali Image (Capture se bani)

1. Azure portal ke upar search bar mein **Azure compute galleries** likhein aur kholein.
2. Apni gallery par click karein.
3. Left menu mein **Definitions** (ya **VM image definitions**) par jayein, wahan aap ki image definition nazar aayegi.
4. Definition par click karein, phir **Versions** mein aap ka version (maslan `1.0.0`) dikhega.

Wahan se aap **Create VM** bhi kar sakte hain.

## Managed Image (agar Capture mein ye option select kiya tha)

1. Search bar mein **Images** likhein aur kholein.
2. List mein aap ki image nazar aayegi (us resource group mein jo aap ne select kiya tha).
3. Image par click karein, upar **Create VM** se naya VM bana sakte hain.

## Snapshot

1. Search bar mein **Snapshots** likhein aur kholein.
2. List mein aap ka snapshot dikhega.
3. Us par click karke **Create disk** se disk bana sakte hain, phir us disk se VM.

## Azure Backup

1. Search bar mein **Backup center** ya **Recovery Services vaults** likhein.
2. Apni vault kholein, phir **Backup items** mein aap ki VM dikhegi.
3. **Restore points** mein purane backups nazar aayenge.

## Tips

- Agar image nahi mil rahi, to portal mein upar **Subscription** filter check karein, aur dekhein ke sahi **Resource group** select hai.
- Image banne mein kuch minute lag sakte hain. Upar **Notifications** (ghanti ka icon) mein status dekh sakte hain. Gallery image ke version mein **Provisioning state** `Succeeded` hona chahiye.

Aap ne kaunsa tareeqa use kiya tha, Capture, Snapshot ya Backup? Agar list mein kuch na dikhe to bata dein, main aage madad karta hoon.
