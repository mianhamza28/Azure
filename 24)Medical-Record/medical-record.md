# Secure Medical Records Vault on Microsoft Azure

A step-by-step, portal-based lab (AZ-104 / AZ-305 level) using a fictional hospital, **CareWell Hospitals**.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Why This Is Used in Real Life](#2-why-this-is-used-in-real-life)
3. [Architecture](#3-architecture)
4. [Prerequisites and Resource Names](#4-prerequisites-and-resource-names)
5. [Phase 1: Network, Bastion and VM](#5-phase-1-network-bastion-and-vm)
6. [Phase 2: Managed Identity and Key Vault](#6-phase-2-managed-identity-and-key-vault)
7. [Phase 3: Hardened Storage Account](#7-phase-3-hardened-storage-account)
8. [Phase 4: Private Access and File Upload](#8-phase-4-private-access-and-file-upload)
9. [Phase 5: Immutability, Lifecycle and Recovery](#9-phase-5-immutability-lifecycle-and-recovery)
10. [Phase 6: Read-Only Access with RBAC](#10-phase-6-read-only-access-with-rbac)
11. [Phase 7: Threat Protection and Audit (Optional)](#11-phase-7-threat-protection-and-audit-optional)
12. [Errors and Solutions](#12-errors-and-solutions)
13. [Cleanup](#13-cleanup)

---

## 1. Project Overview

CareWell Hospitals stored lab reports, discharge summaries and X-ray images on a file server. A ransomware attack encrypted it, and doctors lost access to patient history for three days.

**Requirements**

- No public network access to the storage account
- Encryption with a key the hospital controls (customer-managed key)
- Final reports cannot be changed or deleted during a retention period
- Deleted or overwritten files can be recovered
- Older files move to cheaper storage automatically
- Applications get access through Azure RBAC, not account keys

## 2. Why This Is Used in Real Life

| Feature | Real-life reason |
|---|---|
| Private endpoint and private DNS | Patient data is reached over a private IP, not the public internet |
| Azure Bastion | Admins reach a VM without giving it a public IP |
| Customer-managed key | The organization controls its encryption key |
| Purge protection | A deleted key cannot be permanently destroyed early, so data stays decryptable |
| Managed identity | The storage account reads the key without any password |
| Immutability (WORM) | Final records cannot be altered or deleted, including by ransomware using stolen access |
| Soft delete and versioning | Recovery from accidental deletion or overwrite |
| Lifecycle management | Lower storage cost for old records |
| RBAC | Each user or app gets only the access it needs |
| Logs and threat protection | Evidence of who accessed data, and alerts on threats |

The same pattern suits healthcare, banking, legal and government records.

## 3. Architecture

```text
Admin browser --HTTPS--> Azure Bastion --RDP--> VM (no public IP)
                                                  |
                                                  | 443
                                                  v
                          Private Endpoint + Private DNS Zone
                                                  |
                                                  v
   Key Vault <--key-- Managed Identity <---- Storage Account
                                                  |
                                 Immutability, Versioning, Lifecycle
```

## 4. Prerequisites and Resource Names

- An Azure subscription where you are **Owner** (or Contributor plus User Access Administrator)
- One region for all resources (this guide uses **East US**)
- Bastion, VM, NAT gateway, public IPs, private endpoint and Defender cost money. Run the cleanup when you finish.

| Resource | Name |
|---|---|
| Resource group | `rg-carewell-records` |
| Virtual network | `vnet-carewell` (`10.10.0.0/16`) |
| Subnets | `snet-workstations` (`10.10.1.0/24`), `snet-private` (`10.10.2.0/24`), `AzureBastionSubnet` (`10.10.3.0/26`) |
| Virtual machine | `vm-doctor01` |
| Managed identity | `id-st-cmk` |
| Key Vault | `kv-carewell-<initials>` |
| Key | `key-records` |
| Storage account | `stcarewell<initials><digits>` |
| Private endpoint | `pe-st-blob` |
| NAT gateway | `nat-carewell` |
| Log Analytics workspace | `log-carewell` |

Replace `<...>` placeholders with your own values.

---

## 5. Phase 1: Network, Bastion and VM

### Step 1: Resource group
**Resource groups > Create** > `rg-carewell-records`.

### Step 2: Virtual network and Bastion
1. **Virtual networks > Create** > `vnet-carewell`.
2. **IP addresses** tab: set `10.10.0.0/16`, delete the `default` subnet, and add `snet-workstations` and `snet-private`.
3. **Security** tab: enable **Azure Bastion** (Basic). Confirm `AzureBastionSubnet` is `10.10.3.0/26`.
4. **Review + create**.

> New subnets are private by default, so VMs in them have no outbound internet unless you add it (Phase 4).

### Step 3: Virtual machine

| Setting | Value |
|---|---|
| Image | Windows Server 2022 or 2025 Datacenter |
| Size | `Standard_B2s` or `B2s_v2` |
| Authentication | Username and strong password |
| OS disk | Standard SSD |
| VNet / Subnet | `vnet-carewell` / `snet-workstations` |
| Public IP | **None** |
| NIC network security group | Basic |
| Public inbound ports | **None** |
| Auto-shutdown | On |

Only **one VM** is needed.

**Check:** `vm-doctor01 > Connect > Bastion` opens the Windows desktop.

## 6. Phase 2: Managed Identity and Key Vault

### Step 1: Managed identity
**Managed Identities > Create** > `id-st-cmk`.

### Step 2: Key Vault
1. **Key vaults > Create** > `kv-carewell-<initials>`, pricing tier **Standard**.
2. Keep soft delete on and set **Purge protection** to **Enable**.
3. **Access configuration**: **Azure role-based access control**.
4. Keep the default networking and create.

> Purge protection cannot be turned off once enabled.

### Step 3: Role assignments
In the vault, open **Access control (IAM) > Add role assignment**.

| Role | Assign to | Purpose |
|---|---|---|
| Key Vault Crypto Officer | Your user | Create and manage keys |
| Key Vault Crypto Service Encryption User | `id-st-cmk` | Storage uses the key |

### Step 4: Key
Wait a few minutes, then **Keys > Generate/Import** > `key-records`, **RSA 2048**. Optionally set a 1-year rotation policy.

**Check:** the key is **Enabled**.

## 7. Phase 3: Hardened Storage Account

**Storage accounts > Create**

| Tab | Setting |
|---|---|
| Basics | Standard performance, **GRS** redundancy |
| Advanced | Hierarchical namespace, SFTP and NFS off; access tier Hot |
| Security | Secure transfer on; TLS 1.2; anonymous access off; **account key access off**; **Default to Microsoft Entra authorization** on |
| Networking | Public network access **Disabled** |
| Data protection | Blob and container soft delete **14 days**; **versioning** on; version-level immutability off |
| Encryption | **Customer-managed keys**, Blobs and files only, `key-records`, user-assigned identity `id-st-cmk` |

Some portal versions show the Security settings under the Advanced tab.

> **Do not choose ZRS for this lab.** ZRS does not support the Archive tier, which Phase 5 needs.

**Private endpoint** (Networking tab):

| Setting | Value |
|---|---|
| Name | `pe-st-blob` |
| Sub-resource | `blob` |
| VNet / Subnet | `vnet-carewell` / `snet-private` |
| Private DNS integration | Yes (`privatelink.blob.core.windows.net`) |

**Checks after deployment**

- Private endpoint status is **Approved**
- Encryption shows `key-records`, with automatic key version updating
- Public access and account key access are disabled

**DNS test (inside the VM, through Bastion):**

```powershell
hostname
nslookup <storageaccount>.blob.core.windows.net
```

`hostname` confirms you are on the VM. `nslookup` shows which IP the storage name resolves to.

**Expected:** a private address such as `10.10.2.4`.

## 8. Phase 4: Private Access and File Upload

### Step 1: Outbound internet for the VM
The VM needs outbound access to open `portal.azure.com`.

1. **NAT gateways > Create** > `nat-carewell`.
2. **Outbound IP:** create a new public IP.
3. **Networking:** `vnet-carewell`, subnet `snet-workstations` only.

The public IP belongs to the NAT gateway, not the VM. It does not allow inbound connections from the internet.

### Step 2: Data access for your account
Storage account > **Access control (IAM)** > assign **Storage Blob Data Contributor** to your user. Wait 5 to 10 minutes.

> Being Owner does not by itself let you read or upload blobs with Microsoft Entra authorization.

### Step 3: Containers and files
1. In the **VM's browser**, sign in to `portal.azure.com`.
2. Storage account > **Containers**: create `lab-reports` and `final-reports` (private).
3. In Notepad, create `report1.txt` and `report2.txt`.
4. Upload both to `lab-reports`. Authentication method: **Microsoft Entra user account**.

**Check:** both files are listed.

## 9. Phase 5: Immutability, Lifecycle and Recovery

### Step 1: Immutability policy
1. `final-reports` > **Access policy** > **Add policy** under Immutable blob storage.
2. **Time-based retention**, **1 day**, then **Save**.
3. Leave it **Unlocked**.

> A locked policy cannot be removed. Production compliance usually requires a locked policy with a long retention period, after careful testing.

### Step 2: Test WORM
Upload a file to `final-reports`, then try to delete it.

**Expected:**

```text
This operation is not permitted as the blob is immutable due to a policy.
```

### Step 3: Lifecycle rule
**Data management > Lifecycle management > Add a rule** > `tier-old-records`, all block blobs, base blobs.

| Last modified more than | Action |
|---|---|
| 30 days | Move to Cool |
| 180 days | Move to Archive |
| 2555 days (about 7 years) | Delete |

- New files do not move immediately. The age condition must be met first.
- Archived files must be rehydrated before they can be read, which can take hours.
- With versioning on, a lifecycle delete of a current blob keeps it as a previous version.

### Step 4: Recover a deleted file
1. In `lab-reports`, delete `report2.txt`.
2. Select **Show active and deleted blobs**. The file shows as **Previous version**.
3. Open it > **Versions** > **...** > **Make current version**.

> With versioning on, **Undelete** alone does not bring back a current version. Use **Make current version**.

### Step 5: Restore an older version
1. Edit `report1.txt` in Notepad and save.
2. Upload it to `lab-reports` with **Overwrite if files already exist** ticked.
3. Open the blob > **Versions**. You see two versions.
4. On the older one: **...** > **Make current version**.
5. Check the **Edit** tab for the original text.

A third version appears. This is normal.

## 10. Phase 6: Read-Only Access with RBAC

Here the VM's identity stands in for the doctors' application.

1. `vm-doctor01 > Identity > System assigned > On > Save`.
2. Storage account > **IAM** > assign **Storage Blob Data Reader** to the VM's managed identity.
3. Make sure the VM identity has no other data role. Wait 5 to 10 minutes.
4. In PowerShell on the VM:

```powershell
$acc  = "<storageaccount>"
$base = "https://$acc.blob.core.windows.net"

# Get a token for the VM's managed identity
$token = (Invoke-RestMethod -Headers @{Metadata="true"} -Uri "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://storage.azure.com/").access_token
$h = @{ Authorization = "Bearer $token"; "x-ms-version" = "2023-11-03" }

# Read test: should succeed
Invoke-RestMethod -Headers $h -Uri "$base/lab-reports/report1.txt"

# Write test: should fail with 403
Invoke-RestMethod -Method Put -Headers ($h + @{"x-ms-blob-type"="BlockBlob"}) -Uri "$base/lab-reports/test.txt" -Body "test"
```

**Expected:** the file text is shown, and the upload returns **403 Forbidden**.

## 11. Phase 7: Threat Protection and Audit (Optional)

### Part A: Defender for Storage
1. **Defender for Cloud > Environment settings** > your subscription > **Storage: On** > **Save**.
2. Under **Settings**, check **On-upload malware scanning**.

> **Cost:** the portal showed $10 per storage account per month and $0.15 per GB scanned at the time of this lab. Malware scanning is **not** included in the free trial. The plan covers all storage accounts in the subscription, so turn it off after testing.

### Part B: Diagnostic logs
1. **Log Analytics workspaces > Create** > `log-carewell`.
2. Storage account > **Diagnostic settings** > **blob** > **Add diagnostic setting**.
3. Select **StorageRead**, **StorageWrite**, **StorageDelete**, and send to `log-carewell`.

### Part C: Verify
From the VM's portal session, upload `audit-test.txt` to `lab-reports` and download it. Wait 10 to 15 minutes, then run in `log-carewell > Logs`:

```kusto
StorageBlobLogs
| where Uri contains "audit-test"
| project TimeGenerated, OperationName, AuthenticationType, RequesterUpn, CallerIpAddress, StatusText
| order by TimeGenerated desc
```

This lists who did what with the test file.

**Expected:** `PutBlob` and `GetBlob`, authentication type `OAuth` (not an account key), your user, and a private IP.

## 12. Errors and Solutions

| Error or problem | Cause | Solution |
|---|---|---|
| `KeyVaultPolicyError`: policy is not set to recoverable | Purge protection is off | Key Vault > **Properties** > enable purge protection, wait, deploy again |
| Blank required fields after **Redeploy** | The template asks for values again | Set public access, shared key access, IPv6 endpoint and infrastructure encryption to `false`, or create the account again. Then verify all settings |
| `nslookup` returns a public IP, server is `192.168.x.x` | Command ran on your own computer | Run it inside the VM. Azure DNS shows `168.63.129.16` |
| `nslookup` returns a public IP inside the VM | DNS zone not configured or linked | Check the endpoint's DNS configuration and the zone's VNet link |
| `Non-existent domain` | Typing mistake in the name | Check the account name and `blob.core.windows.net` |
| Portal does not open in the VM | No outbound internet | Attach the NAT gateway to `snet-workstations` |
| Not authorized to list or upload | Data role missing or not yet applied | Assign the data role, wait, sign in again |
| Delete fails: blob is immutable due to a policy | WORM policy is working | Expected. No fix needed |
| Only one version after editing | File was not uploaded again | Upload with **Overwrite** ticked, then refresh |
| `B2s` size not listed | Zone or region limits | Choose no infrastructure redundancy, or use `B2s_v2` |
| VM summary shows Ubuntu or a new public IP | Wrong defaults selected | Choose Windows Server and set Public IP to **None** |

## 13. Cleanup

1. Turn **Defender for Storage** off and **Save**.
2. Delete the storage **diagnostic setting**.
3. Delete the **unlocked immutability policy** on `final-reports`.
4. Delete the resource group `rg-carewell-records`.

With purge protection, the deleted Key Vault stays soft-deleted until its retention period ends. This is expected.
