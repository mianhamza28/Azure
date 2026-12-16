# Azure VNet Peering & Transitive Routing: Complete Step-by-Step Guide

A hands-on beginner lab: connect three Virtual Networks across three Azure regions, test private connectivity with ping, prove that peering is **non-transitive**, and fix it.

---

## 1. What Is VNet Peering?

VNet peering connects two Azure Virtual Networks so that resources in both can talk to each other over **private IP addresses**. Traffic travels on Microsoft's private backbone network, not over the public internet.

- **Regional peering:** both VNets are in the same region.
- **Global VNet peering:** the VNets are in different regions (this lab).

## 2. Why We Use It in Real Time

| Real-world need | How peering helps |
|---|---|
| Multi-region applications | App servers in one region reach databases in another over private IPs |
| Hub-and-spoke architecture | Shared services (firewall, DNS, monitoring, jump host) sit in a hub VNet; workloads sit in spoke VNets |
| Environment separation | Dev, Test and Prod in separate VNets, connected only where needed |
| Security | No public IPs required on backend VMs; traffic never touches the internet |
| Disaster recovery | Primary and DR regions are connected privately for replication |
| Mergers / team separation | Different teams or subscriptions keep their own networks but can still communicate |
| Performance | Low latency, high bandwidth over the Microsoft backbone |

## 3. Lab Architecture

| Item | Vnet-A | Vnet-B | Vnet-C |
|---|---|---|---|
| Region | East US | Central US | West US 2 |
| Address space | 10.1.0.0/16 | 10.2.0.0/16 | 10.3.0.0/16 |
| Subnet | subnet-a: 10.1.1.0/24 | default: 10.2.1.0/24 | subnet-c: 10.3.1.0/24 |
| VM | HM-A | HM-B | HM-C |
| Private IP (example) | 10.1.1.4 | 10.2.1.4 | 10.3.1.4 |

- Resource group: `Hm-peering-lab`
- All VMs: Ubuntu Server, **no public IP** (fully private)
- Peerings: A↔B, B↔C, then A↔C (to fix transitivity)

```
Vnet-A (East US) <----> Vnet-B (Central US) <----> Vnet-C (West US 2)
   10.1.0.0/16              10.2.0.0/16                10.3.0.0/16
```

## 4. Rules to Know Before Starting

1. **Address spaces must not overlap.** Overlapping VNets cannot be peered.
2. **A VM must be in the same region as the VNet it uses.**
3. **A subnet must be inside its VNet's address space.** Azure reserves 5 IP addresses in every subnet, so the first VM usually gets `.4`.
4. **Peering must exist on both sides** and show **Connected** on both.
5. **Peering is not transitive.** If A↔B and B↔C are peered, A and C still cannot talk.
6. **Use Ubuntu for ping tests.** Windows Firewall blocks ICMP by default.
7. **Ping the private IP**, never the public IP.
8. Default NSG rule `AllowVnetInBound` (priority 65000) already allows traffic from peered VNets.
9. Global peering has data transfer charges. Delete the lab when finished.

---

## 5. Step-by-Step Lab

### Step 1: Create the Resource Group

1. Portal > **Resource groups** > **Create**
2. Name: `Hm-peering-lab`, Region: East US
3. **Review + create** > **Create**

### Step 2: Create Vnet-A (East US)

1. **Virtual networks** > **Create**
2. Resource group: `Hm-peering-lab`, Name: `Vnet-A`, Region: **East US**
3. **IP Addresses** tab: address space `10.1.0.0/16`
4. Add subnet: Name `subnet-a`, IPv4 range `10.1.0.0/16`, **Starting address `10.1.1.0`**, Size `/24`
5. **Review + create** > **Create**

### Step 3: Create Vnet-B (Central US)

1. Same process: Name `Vnet-B`, Region **Central US**
2. Address space `10.2.0.0/16`
3. Subnet `default`: `10.2.1.0/24`
4. **Create**

### Step 4: Create VM HM-A (East US)

1. **Virtual machines** > **Create** > Azure virtual machine
2. **Basics:**
   - Name: `HM-A`, Region: **East US**
   - Availability options: **No infrastructure redundancy required** (avoids zone-related size errors)
   - Image: **Ubuntu Server 24.04 LTS** (not Ubuntu Pro, which adds license cost)
   - Size: B1s / B2s / D2s_v3 (any available)
   - Authentication: SSH key or password, Username `azureuser`
   - Public inbound ports: **None**
3. **Networking:**
   - Virtual network: `Vnet-A`, Subnet: `subnet-a`
   - Public IP: **None**
   - NIC network security group: **Basic**
4. **Review + create** > **Create**
5. If you chose SSH key, download and save the `.pem` file safely. It cannot be downloaded again.

### Step 5: Create VM HM-B (Central US)

Same as Step 4, with:
- Name `HM-B`, Region **Central US**
- Virtual network `Vnet-B`, Subnet `default`
- Public IP: **None**

Note the **Private IP** of both VMs from **VM > Overview**.

> If a VM already has a public IP and you want it private: VM > Networking > Network interface > IP configurations > ipconfig1 > **Disassociate** the public IP > Save, then delete the public IP resource so it stops billing.

### Step 6: Create the Peering (Vnet-A ↔ Vnet-B)

Peerings live under the **Virtual network** menu, not the VM menu.

1. **Virtual networks** > **Vnet-A** > **Settings** > **Peerings** > **+ Add**
2. **Remote virtual network summary:**
   - Peering link name: `b-to-a` (this link is created inside Vnet-B)
   - Peering type: **Virtual network**
   - Subscription: your subscription
   - Virtual network: **Vnet-B**
   - Remote settings: **Allow 'Vnet-B' to access 'Vnet-A'** checked; other boxes unchecked
3. **Local virtual network summary:**
   - Peering link name: `a-to-b`
   - **Allow 'Vnet-A' to access 'Vnet-B'** checked; other boxes unchecked
4. Click **Add**

**Verify:**
- Vnet-A > Peerings: `a-to-b` shows **Connected** and **Fully Synchronized**
- Vnet-B > Peerings: `b-to-a` shows **Connected**

### Step 7: Test Connectivity (Private VMs, No SSH Needed)

Use **Run command**, which works without public IPs, SSH keys or Bastion.

**From HM-A:**
1. HM-A > **Operations** > **Run command** > **RunShellScript**
2. Run (use HM-B's real private IP):
```bash
ping -c 4 10.2.1.4
```

**From HM-B (reverse test):**
```bash
ping -c 4 10.1.1.4
```

**Expected output:**
```
64 bytes from 10.2.1.4: icmp_seq=1 ttl=64 time=26.3 ms
...
4 packets transmitted, 4 received, 0% packet loss
```

**Lab result:** both directions returned 4/4 replies, 0% packet loss, with 23 to 37 ms latency (typical for cross-region traffic; same-region is usually 1 to 2 ms).

### Step 8: Add Vnet-C and VM HM-C (West US 2)

1. **Create Vnet-C:** Region **West US 2**, address space `10.3.0.0/16`, subnet `subnet-c` (Starting address `10.3.1.0`, Size `/24`)
2. **Create VM HM-C:**
   - Region **West US 2**, Ubuntu Server 24.04 LTS
   - Public inbound ports: **None**
   - Virtual network `Vnet-C`, Subnet `subnet-c`, Public IP: **None**, NIC NSG: **Basic**
3. Note HM-C's private IP (example `10.3.1.4`).

### Step 9: Peer Vnet-B ↔ Vnet-C

1. **Vnet-B** > **Peerings** > **+ Add**
2. Remote link name: `c-to-b`, Virtual network: **Vnet-C**
3. Local link name: `b-to-c`
4. Keep default access settings > **Add**
5. Verify both `b-to-c` and `c-to-b` show **Connected**

Lab screenshot confirmation: Vnet-B showed `b-to-a` and `b-to-c`, both **Connected / Fully Synchronized**.

### Step 10: Prove Peering Is Non-Transitive

Current peering: A↔B and B↔C. Run these from **Run command**:

| # | From | Command | Result |
|---|---|---|---|
| 1 | HM-B | `ping -c 4 10.3.1.4` | Works |
| 2 | HM-A | `ping -c 4 10.2.1.4` | Works |
| 3 | HM-A | `ping -c 4 10.3.1.4` | **100% packet loss** |
| 4 | HM-C | `ping -c 4 10.1.1.4` | **100% packet loss** |

**Lab result:** tests 3 and 4 both showed `4 packets transmitted, 0 received, 100% packet loss`.

**Meaning:** Vnet-B is in the middle, but Azure does not forward traffic through it from A to C. This is **non-transitive peering**.

---

## 6. Making It Work: Two Solutions

### Method 1: Direct Peering A ↔ C (Full Mesh, Simplest)

1. **Vnet-A** > **Peerings** > **+ Add**
2. Remote link name: `c-to-a`, Virtual network: **Vnet-C**
3. Local link name: `a-to-c`
4. Keep default access settings > **Add**
5. Verify:
   - Vnet-A: `a-to-b` and `a-to-c` are **Connected**
   - Vnet-C: `c-to-b` and `c-to-a` are **Connected**
6. Re-test:
```bash
# From HM-A
ping -c 4 10.3.1.4
# From HM-C
ping -c 4 10.1.1.4
```
Expected: 0% packet loss.

**Trade-off:** simple, but peering count grows quickly as VNets increase (full mesh), and traffic is not inspected centrally.

### Method 2: Hub-and-Spoke with a Router VM (Real-World Pattern)

Vnet-B is the **hub**; Vnet-A and Vnet-C are **spokes**. HM-B acts as the router (Network Virtual Appliance). **Delete the A↔C peering first** (if Method 1 was done), otherwise traffic goes direct and the test is meaningless.

**Step a: Allow forwarded traffic on peerings**
- Vnet-A > Peerings > `a-to-b` > check **Allow forwarded traffic**
- Vnet-B > Peerings > `b-to-a` and `b-to-c` > check **Allow forwarded traffic**
- Vnet-C > Peerings > `c-to-b` > check **Allow forwarded traffic**

**Step b: Turn HM-B into a router**
1. Azure: HM-B > **Networking** > Network interface > **IP configurations** > enable **IP forwarding** > Save
2. Inside the OS: HM-B > **Run command** > **RunShellScript**:
```bash
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
```

**Step c: Create route tables (User Defined Routes)**

| Route table | Region | Route name | Destination | Next hop type | Next hop address | Associate to |
|---|---|---|---|---|---|---|
| `rt-spoke-a` | East US | `to-c` | `10.3.0.0/16` | Virtual appliance | HM-B private IP (e.g. `10.2.1.4`) | Vnet-A / subnet-a |
| `rt-spoke-c` | West US 2 | `to-a` | `10.1.0.0/16` | Virtual appliance | HM-B private IP (e.g. `10.2.1.4`) | Vnet-C / subnet-c |

Steps: **Route tables** > **Create** > open it > **Routes** > **Add** > then **Subnets** > **Associate**.

**Step d: Test**
```bash
# From HM-A
ping -c 4 10.3.1.4
# From HM-C
ping -c 4 10.1.1.4
```
Expected: 0% packet loss, traffic now flows A → B (router) → C.

**Why companies use it:** one central point to inspect, filter and log traffic (usually Azure Firewall or a third-party appliance instead of a plain VM), without creating a mesh of peerings.

---

## 7. Errors Faced and Their Solutions

| # | Error / Symptom | Cause | Solution |
|---|---|---|---|
| 1 | Subnet page: "Starting address cannot be empty" | Starting address field left blank | Enter `10.1.1.0` (inside the VNet range), keep size `/24` |
| 2 | Ping shows **100% packet loss** between VMs in different VNets | Peering was never created (Peerings list showed "0 items") | VNet > Peerings > Add; verify status **Connected** on both sides, then ping again |
| 3 | Cannot find "Peerings" in the VM menu | Peering is a Virtual Network setting | Open the **Virtual network** (e.g. Vnet-A) > Settings > Peerings |
| 4 | Peering form: "The value must not be empty" | Local peering link name is blank | Type a name such as `a-to-b` |
| 5 | Same name used in both Remote and Local sections | Confusing labels | Remote section = link created inside the other VNet (`b-to-a`); Local section = link inside this VNet (`a-to-b`) |
| 6 | Peering status shows **Initiated** or **Disconnected** | Only one side exists or the other side was deleted | Create/recreate the peering on the other VNet, then Refresh |
| 7 | Cannot SSH into a VM | Public inbound ports set to **None** or VM has no public IP | For private VMs, use **Run command**. To allow SSH, set inbound ports to **SSH (22)** and attach a public IP |
| 8 | VNet missing in VM Networking dropdown | VM region differs from VNet region | Create the VM in the same region as its VNet |
| 9 | VM size "not available" or zone error | Capacity or zone restriction in that region | Set availability to "No infrastructure redundancy required", choose another size (B1s, B2s, D2s_v3), or another zone/region |
| 10 | Old VNet (e.g. wrong region) appears in the Remote VNet dropdown | Leftover resource | Delete the unused VNet before creating peering |
| 11 | "Address space overlaps" when peering | Both VNets use the same or overlapping range | Use non-overlapping ranges (10.1.0.0/16, 10.2.0.0/16, 10.3.0.0/16) |
| 12 | Ping fails on a Windows VM | Windows Firewall blocks ICMP by default | Use Ubuntu, or enable the ICMPv4 inbound rule in Windows Firewall |
| 13 | `apt update` or internet access fails on a VM | **Private subnet** was enabled on the VNet, which disables default outbound internet | Not needed for ping tests; add a NAT Gateway or public IP if internet is required |
| 14 | A↔C ping fails even though A↔B and B↔C are Connected | Peering is non-transitive | Use Method 1 (direct peering) or Method 2 (hub-and-spoke) |
| 15 | Hub-and-spoke ping still fails | A missing piece in the router setup | Check: Allow forwarded traffic on all four peering links, IP forwarding enabled on the Azure NIC **and** `net.ipv4.ip_forward=1` in the OS, correct next-hop IP, route table associated with the subnet, and A↔C direct peering deleted |
| 16 | Custom NSG blocks traffic | A Deny rule overrides `AllowVnetInBound` | Remove the Deny rule or add an Allow rule with higher priority (lower number) |

## 8. Final Checklist (Double Check)

- [ ] Three VNets with non-overlapping address spaces
- [ ] Each VM is in the same region as its VNet
- [ ] VMs are running Ubuntu
- [ ] Peering shows **Connected / Fully Synchronized** on both sides
- [ ] Ping uses **private** IPs (check Overview page for each VM)
- [ ] Non-transitive behavior verified (A ↔ C fails before the fix)
- [ ] Fix applied (Method 1 or Method 2) and ping re-tested
- [ ] Resource group deleted after the lab

## 9. Cleanup

To avoid charges, delete everything in one step:

1. **Resource groups** > `Hm-peering-lab`
2. **Delete resource group**
3. Type the resource group name to confirm > **Delete**

This removes all VNets, VMs, disks, NICs, route tables and peerings. Also delete any downloaded `.pem` key files from your computer.

## 10. Key Takeaways

1. VNet peering gives private, low-latency connectivity between VNets, including across regions.
2. Address spaces must never overlap.
3. Both sides of a peering must exist and show **Connected**.
4. Peering is **not transitive**. A↔B plus B↔C does not give A↔C.
5. Fix transitivity with direct peering (simple, mesh) or hub-and-spoke with a router/firewall (scalable, controlled).
6. Private VMs can be tested without public IPs using **Run command**.
