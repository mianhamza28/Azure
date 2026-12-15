
## yai abhi likhna



Theek hai, pehle Private Subnet, phir us mein VM. Pehli VM (public-subnet wali) ban jaye to ye shuru karo.

## Part 1: Private Subnet banao
1. Search bar mein **Virtual networks** likho, phir `my-vnet` kholo.
2. Left menu mein **Settings → Subnets** par jao.
3. **+ Subnet** dabao.
4. Ye bharo:
   - **Subnet purpose:** Default
   - **Name:** `private-subnet`
   - **Starting address:** `10.0.2.0`
   - **Size:** `/24 (256 addresses)`
   - **NAT Gateway / NSG / Route table:** None
5. **Add** (ya Save) dabao.

Ab Subnets list mein 2 subnets dikhenge: `public-subnet 10.0.1.0/24` aur `private-subnet 10.0.2.0/24`. Dhyan rakho ke dono ke range overlap na karein, isliye `10.0.2.0` rakha hai.

## Part 2: Private VM banao (bina Public IP)
**Virtual machines → + Create → Azure virtual machine** par jao.

**Basics tab:**
- **Resource group:** `New-For-Vnet-Hamza`
- **VM name:** `private-vm`
- **Region:** East US
- **Image:** Ubuntu Server 22.04 LTS
- **Size:** `Standard_B1s` ya `B2s`
- **Authentication type:** Password
- **Username:** `azureuser`
- **Password:** strong password (note kar lo)
- **Public inbound ports:** **None**

**Disks tab:** default rehne do.

## Part 3: Networking tab (sabse important)
- **Virtual network:** `my-vnet`
- **Subnet:** **`private-subnet (10.0.2.0/24)`** select karo. Pehle jaisi galti nahi karni, **(new)** wali mat lena.
- **Public IP:** dropdown kholo aur **None** select karo. Yehi public IP disable karta hai.
- **NIC network security group:** Basic
- **Public inbound ports:** None
- **Delete NIC when VM is deleted:** tick

Phir **Review + create**, aur Networking section mein `my-vnet / private-subnet` aur Public IP `None` confirm karke **Create** dabao.

## Part 4: Private VM se connect kaise karenge?
Is VM ka public IP nahi hai, to seedha internet se SSH nahi hogi. Public VM ko **jump host** bana ke connect karenge:

1. Portal mein `private-vm` kholo aur Overview se **Private IP** note karo (jaise `10.0.2.4`).
2. Pehle public VM mein SSH karo:
```bash
ssh azureuser@<PUBLIC-VM-IP>
```
3. Wahan se private VM mein SSH karo:
```bash
ssh azureuser@10.0.2.4
```
4. Password dalo. Login ho gaya to confirm ho gaya ke private VM sirf VNet ke andar se accessible hai.

Check ke liye private VM mein `ip a` chalao, `10.0.2.x` IP dikhna chahiye.

## Zaroori baatein
- Private VM se internet (jaise `apt update`) shayad na chale, kyunke na public IP hai na NAT Gateway. Is lab ke liye theek hai. Baad mein zaroorat ho to NAT Gateway private-subnet se attach kar sakte ho.
- Dono VMs ek hi VNet mein hain, to aapas mein private IP se baat kar sakti hain (ping ke liye NSG mein ICMP allow karna pad sakta hai, SSH default chalegi).
- Kaam ke baad **Resource group delete** kar do taake bill na chale.

Kisi step par atko to screenshot bhej do.
