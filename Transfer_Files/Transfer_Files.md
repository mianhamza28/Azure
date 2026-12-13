# How to Transfer Files from Windows 11 to an Azure Linux VM Using SCP (Password Login, No .pem Key)

> A complete step-by-step guide with commands, real errors I hit, and their solutions.

**Tags:** `azure` `linux` `ssh` `scp` `windows` `devops` `cloud` `beginners`

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Prerequisites](#2-prerequisites)
3. [The Most Important Concept: Where to Run the Command](#3-the-most-important-concept-where-to-run-the-command)
4. [Step-by-Step Guide](#4-step-by-step-guide)
5. [Path Conversion Cheat Sheet](#5-path-conversion-cheat-sheet)
6. [Useful SCP Variations](#6-useful-scp-variations)
7. [Common Errors and Solutions](#7-common-errors-and-solutions)
8. [Security Best Practices](#8-security-best-practices)
9. [Quick Command Cheat Sheet](#9-quick-command-cheat-sheet)
10. [Conclusion](#10-conclusion)

---

## 1. Introduction

When you work with a Linux Virtual Machine on Microsoft Azure, you often need to move files from your local Windows computer to the VM: config files, scripts, app code, or documents.

The simplest built-in tool for this is **SCP (Secure Copy Protocol)**. It works over SSH, so if you can log in to your VM with SSH, you can copy files with SCP.

In this guide I use a real setup:

| Item | Value |
|------|-------|
| Local OS | Windows 11 |
| Local terminal | Bash (MSYS2 UCRT64, works the same in Git Bash) |
| Remote server | Azure Linux VM |
| VM username | `azureuser` |
| VM public IP | `<VM_PUBLIC_IP>` (replace with your own) |
| Login method | **Password** (no `.pem` key) |
| File to transfer | `C:\Users\Humza\Downloads\great.txt` |
| Destination | `/home/azureuser/psebbatch3/` |

> **Note:** Never publish your real VM IP address in public posts. Use a placeholder like `<VM_PUBLIC_IP>` or `20.x.x.x`.

---

## 2. Prerequisites

Before you start, make sure you have:

- [ ] An Azure Linux VM that is **running**
- [ ] The VM's **public IP address** (Azure Portal → Virtual Machines → your VM → Overview)
- [ ] **Port 22 (SSH)** allowed in the VM's Network Security Group (NSG)
- [ ] The VM username and **password**
- [ ] A Bash terminal on Windows 11 (Git Bash, MSYS2, or WSL)
- [ ] `ssh` and `scp` installed in that terminal

Check that SCP is available:

```bash
scp
```

If you see a usage message, you are ready. If you get `command not found`, see [Error 3](#error-3-scp-command-not-found).

---

## 3. The Most Important Concept: Where to Run the Command

This is where most beginners get stuck, including me.

**`scp` must be run from the machine that HAS the file** (your Windows computer), not from inside the VM.

| Terminal prompt looks like | Where you are | Can you run this scp? |
|---|---|---|
| `Humza@DESKTOP-XXXX UCRT64 ~ $` | Your Windows PC | ✅ Yes |
| `azureuser@Dev:~$` | Inside the Azure VM | ❌ No |

If your prompt shows `azureuser@...`, you are already inside the VM. Type `exit` to come back to your local terminal.

```bash
exit
```

---

## 4. Step-by-Step Guide

### Step 1: Open your local Bash terminal

Open Git Bash, MSYS2 UCRT64, or WSL on your Windows 11 machine. Confirm the prompt shows your **Windows username and PC name**, not `azureuser`.

---

### Step 2: Confirm the file exists locally

Windows drive `C:` is mounted as `/c/` in Git Bash and MSYS2.

```bash
ls /c/Users/Humza/Downloads/great.txt
```

Expected output:

```
/c/Users/Humza/Downloads/great.txt
```

If the file is not found, list the folder and search by name:

```bash
ls /c/Users/Humza/Downloads/ | grep -i great
```

> Windows hides file extensions by default. Your file might actually be named `great.txt.txt`.

---

### Step 3: Test the SSH connection to the VM

```bash
ssh azureuser@<VM_PUBLIC_IP>
```

- The first time, you will see:

  ```
  Are you sure you want to continue connecting (yes/no/[fingerprint])?
  ```

  Type `yes` and press Enter.

- Enter your VM password. **The cursor will not move while you type. This is normal in Linux.**

If you log in successfully, your prompt changes to `azureuser@<vm-name>:~$`. Type `exit` to return to your local terminal.

---

### Step 4: Create the destination folder on the VM

`scp` **does not create folders**. If the destination folder is missing, the copy fails (see [Error 2](#error-2-scp-dest-open--failure)).

Create it remotely without logging in:

```bash
ssh azureuser@<VM_PUBLIC_IP> "mkdir -p ~/psebbatch3"
```

Enter your password when asked. `mkdir -p` is safe to run even if the folder already exists.

---

### Step 5: Copy the file with SCP

From your **local** terminal:

```bash
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:/home/azureuser/psebbatch3/
```

Enter your password. A successful transfer shows progress like:

```
great.txt                100%   25     0.2KB/s   00:00
```

**Command breakdown:**

| Part | Meaning |
|------|---------|
| `scp` | Secure copy command |
| `/c/Users/Humza/Downloads/great.txt` | Source file on your Windows PC |
| `azureuser@<VM_PUBLIC_IP>` | VM username and public IP |
| `:` | Separator between host and remote path (required) |
| `/home/azureuser/psebbatch3/` | Destination folder on the VM |

**Shortcut:** Send to the home folder directly (no folder creation needed):

```bash
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/
```

---

### Step 6: Verify the file on the VM

Log in:

```bash
ssh azureuser@<VM_PUBLIC_IP>
```

Check the file:

```bash
ls -l ~/psebbatch3/great.txt
```

View its content:

```bash
cat ~/psebbatch3/great.txt
```

Or verify without logging in:

```bash
ssh azureuser@<VM_PUBLIC_IP> "ls -l ~/psebbatch3/great.txt"
```

🎉 Done. Your file is on the Azure VM.

---

## 5. Path Conversion Cheat Sheet

The same Windows file needs a different path depending on your terminal.

| Terminal | Path format for `C:\Users\Humza\Downloads\great.txt` |
|---|---|
| Git Bash | `/c/Users/Humza/Downloads/great.txt` |
| MSYS2 (UCRT64 / MINGW64) | `/c/Users/Humza/Downloads/great.txt` |
| WSL (Ubuntu on Windows) | `/mnt/c/Users/Humza/Downloads/great.txt` |
| PowerShell / CMD | `C:\Users\Humza\Downloads\great.txt` |

**Tip:** If your path contains spaces, wrap it in quotes:

```bash
scp "/c/Users/Humza/My Files/great.txt" azureuser@<VM_PUBLIC_IP>:~/
```

---

## 6. Useful SCP Variations

**Copy and rename at the same time**

```bash
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/psebbatch3/new-name.txt
```

**Copy multiple files**

```bash
scp /c/Users/Humza/Downloads/a.txt /c/Users/Humza/Downloads/b.txt azureuser@<VM_PUBLIC_IP>:~/psebbatch3/
```

**Copy an entire folder (recursive)**

```bash
scp -r /c/Users/Humza/Downloads/myfolder azureuser@<VM_PUBLIC_IP>:~/
```

**Download a file from the VM to Windows**

Run this on your local terminal:

```bash
scp azureuser@<VM_PUBLIC_IP>:~/psebbatch3/great.txt /c/Users/Humza/Downloads/
```

**Use a custom SSH port**

SCP uses a capital `-P` for the port (SSH uses lowercase `-p`):

```bash
scp -P 2222 /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/
```

**Show detailed debug output (great for troubleshooting)**

```bash
scp -v /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/
```

---

## 7. Common Errors and Solutions

### Error 1: `scp: stat local "...": No such file or directory`

**Full example:**

```
azureuser@Dev:~$ scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:/home/azureuser/psebbatch3/
scp: stat local "/c/Users/Humza/Downloads/great.txt": No such file or directory
```

**Cause:** You ran the command **inside the VM** (prompt `azureuser@Dev:~$`). The VM has no `/c/Users/...` path because the file lives on your Windows PC.

**Solution:**

1. Type `exit` to leave the VM.
2. Confirm your prompt shows your Windows username (e.g. `Humza@DESKTOP-XXXX`).
3. Run the `scp` command again from there.

**Other possible causes:** wrong file name, a hidden `.txt.txt` extension, or a different Windows username folder. Check with:

```bash
ls /c/Users/
ls /c/Users/Humza/Downloads/
```

---

### Error 2: `scp: dest open "...": Failure`

**Full example:**

```
azureuser@<VM_PUBLIC_IP>'s password:
scp: dest open "/home/azureuser/psebbatch3/": Failure
scp: failed to upload file /c/Users/Humza/Downloads/great.txt to /home/azureuser/psebbatch3/
```

**Cause:** The destination folder `psebbatch3` **does not exist** on the VM. SCP never creates folders. (Note that the password step passed, so your login is fine.)

**Solution:** Create the folder first, then copy again.

```bash
ssh azureuser@<VM_PUBLIC_IP> "mkdir -p ~/psebbatch3"
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:/home/azureuser/psebbatch3/
```

Or send to the home directory, which always exists:

```bash
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/
```

**Also check:** if the folder exists but you still get this error, you may not have write permission to it (see Error 9).

---

### Error 3: `scp: command not found`

**Cause:** The OpenSSH client is not installed in your Bash environment.

**Solution for MSYS2:**

```bash
pacman -S openssh
```

**Solution for Git Bash:** Reinstall Git for Windows. `ssh` and `scp` are bundled with it.

**Solution for WSL (Ubuntu):**

```bash
sudo apt update
sudo apt install openssh-client
```

**Solution for Windows built-in OpenSSH:** Settings → System → Optional features → Add a feature → **OpenSSH Client**.

---

### Error 4: `Permission denied (publickey)`

**Cause:** The VM has **password authentication disabled** and only accepts SSH keys.

**Solution:** Log in to the VM using another method (for example the Azure Portal **Serial console** or **Run command**), then enable password login.

Open the SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Make sure this line is set:

```
PasswordAuthentication yes
```

On many Ubuntu images, a file inside `/etc/ssh/sshd_config.d/` can override this value. Check it:

```bash
sudo grep -ri "PasswordAuthentication" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

Change any `PasswordAuthentication no` to `yes`, then restart SSH:

```bash
sudo systemctl restart ssh
```

> On RHEL, CentOS, or Rocky Linux the service name is `sshd`: `sudo systemctl restart sshd`

---

### Error 5: `Permission denied, please try again.`

**Cause:** Wrong username or password.

**Solution:**

- Confirm the username (`azureuser` is the default only if you chose it when creating the VM).
- Re-type the password carefully. Remember **nothing appears on screen while typing**.
- If you forgot the password, reset it in the Azure Portal: VM → **Reset password** (under *Help*).

---

### Error 6: `ssh: connect to host ... port 22: Connection timed out`

**Cause:** Your computer cannot reach the VM on port 22.

**Solution checklist:**

1. **VM is running?** Azure Portal → VM → status must be *Running*.
2. **Public IP changed?** If the VM was stopped (deallocated), a dynamic public IP can change. Check the current IP in the portal.
3. **NSG rule:** VM → **Networking** → make sure an inbound rule allows **TCP port 22**.
4. **Firewall/VPN:** Some corporate or public networks block port 22. Try another network.

---

### Error 7: `ssh: connect to host ... port 22: Connection refused`

**Cause:** The VM is reachable, but the SSH service is not running.

**Solution:** Use the Azure Serial console or Run command and execute:

```bash
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable ssh
```

---

### Error 8: `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`

**Cause:** You recreated the VM or got a new server on the same IP, so the saved host fingerprint no longer matches.

**Solution:** Remove the old fingerprint and reconnect:

```bash
ssh-keygen -R <VM_PUBLIC_IP>
ssh azureuser@<VM_PUBLIC_IP>
```

Type `yes` when asked to trust the new fingerprint.

---

### Error 9: `scp: ...: Permission denied` when writing to system folders

**Example:** copying directly to `/var/www/html/` or `/etc/`.

**Cause:** `azureuser` is a normal user and cannot write to protected directories.

**Solution:** Copy to your home folder first, then move with `sudo` on the VM.

```bash
# On Windows (local)
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/

# On the VM
sudo mv ~/great.txt /var/www/html/
```

If the folder is your own but has wrong ownership:

```bash
sudo chown -R azureuser:azureuser ~/psebbatch3
```

---

### Error 10: `ssh: Could not resolve hostname c: Name or service not known`

**Cause:** You used a Windows-style path such as `C:\Users\...` in the Bash terminal. SCP reads `C:` as a **hostname** because a colon separates host and path.

**Solution:** Use the Unix-style path instead:

```bash
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:~/
```

---

### Error 11: `scp: /path: No such file or directory` (remote side)

**Cause:** A typo in the remote path, or a missing parent folder.

**Solution:** Check the VM's actual folders:

```bash
ssh azureuser@<VM_PUBLIC_IP> "ls ~"
```

Then correct the destination path.

---

### Error 12: Password typing shows nothing

**This is not an error.** Linux hides password input for security. Type the password and press **Enter**.

---

## 8. Security Best Practices

Password login works, but SSH keys are safer.

1. **Prefer SSH keys over passwords.** Passwords can be brute-forced.
2. **Use strong passwords** if you must use them.
3. **Restrict port 22 in your NSG** to your own IP address instead of "Any".
4. **Never share your VM's public IP or credentials** in screenshots or posts. Blur or replace them.
5. **Keep the VM updated:**

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

Optional: set up key-based login from Windows.

```bash
ssh-keygen -t ed25519
ssh-copy-id azureuser@<VM_PUBLIC_IP>
```

After that, `ssh` and `scp` will not ask for a password.

---

## 9. Quick Command Cheat Sheet

```bash
# 1. Check the file locally
ls /c/Users/Humza/Downloads/great.txt

# 2. Create the destination folder on the VM
ssh azureuser@<VM_PUBLIC_IP> "mkdir -p ~/psebbatch3"

# 3. Copy the file
scp /c/Users/Humza/Downloads/great.txt azureuser@<VM_PUBLIC_IP>:/home/azureuser/psebbatch3/

# 4. Verify on the VM
ssh azureuser@<VM_PUBLIC_IP> "ls -l ~/psebbatch3/great.txt"
```

**Error quick-reference:**

| Error message | Quick fix |
|---|---|
| `stat local ... No such file or directory` | Run `scp` from Windows, not inside the VM |
| `dest open ... Failure` | Create the folder on the VM first |
| `scp: command not found` | Install OpenSSH (`pacman -S openssh` on MSYS2) |
| `Permission denied (publickey)` | Set `PasswordAuthentication yes` and restart SSH |
| `Permission denied, please try again` | Check username and password |
| `Connection timed out` | Check VM status, public IP, and NSG port 22 |
| `Connection refused` | Start the SSH service on the VM |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | `ssh-keygen -R <VM_PUBLIC_IP>` |
| `Could not resolve hostname c` | Use `/c/Users/...` instead of `C:\Users\...` |

---

## 10. Conclusion

Transferring a file from Windows 11 to an Azure Linux VM with SCP comes down to three rules:

1. **Run `scp` from your local machine**, not from inside the VM.
2. **Use the right path format** for your terminal (`/c/...` for Git Bash and MSYS2, `/mnt/c/...` for WSL).
3. **Create the destination folder first**, because SCP will not do it for you.

Once you understand these, copying files to any Linux server becomes quick and easy.
## 1st Command  is used in in Linux For make Folder
## 2nd is used in Windows or other OS

 ```bash
    ssh azureuser@20.55.242.15 "mkdir -p ~/psebbatch3"
     scp /c/Users/Humza/Downloads/great.txt azureuser@20.55.242.15:/home/azureuser/psebbatch3/

  ```

If this guide helped you, share it with someone who is starting their cloud journey. Questions are welcome in the comments. 🚀

---

*Written from a real troubleshooting session. All errors above were encountered and solved in practice.*

