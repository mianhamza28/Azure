# Azure Monitor: CPU Alert with Email Notification (Complete Beginner Guide)

A step-by-step guide to create a CPU utilization alert on an Azure Virtual Machine, get an email notification when the threshold is reached, and test it using the `stress` tool.

---

## 📑 Table of Contents

1. [Why We Use This in Real Time](#1-why-we-use-this-in-real-time)
2. [What We Will Build](#2-what-we-will-build)
3. [Prerequisites](#3-prerequisites)
4. [Step 1: Open Azure Monitor](#step-1-open-azure-monitor)
5. [Step 2: Check the CPU Metric](#step-2-check-the-cpu-metric)
6. [Step 3: Create the Alert Rule](#step-3-create-the-alert-rule)
7. [Step 4: Create the Action Group (Email Notification)](#step-4-create-the-action-group-email-notification)
8. [Step 5: Finish the Alert Rule](#step-5-finish-the-alert-rule)
9. [Step 6: Verify the Alert Rule and Email](#step-6-verify-the-alert-rule-and-email)
10. [Step 7: Run the Stress Test on the VM](#step-7-run-the-stress-test-on-the-vm)
11. [Step 8: Verify the Final Result](#step-8-verify-the-final-result)
12. [Step 9: Cleanup](#step-9-cleanup)
13. [Errors and Solutions](#errors-and-solutions)
14. [Final Configuration Summary](#final-configuration-summary)

---

## 1. Why We Use This in Real Time

- **Detect problems early:** A VM with very high CPU can slow down or crash an application. An alert tells you before users are affected.
- **Reduce downtime:** The team is notified immediately and can fix the issue faster.
- **Capacity planning:** Repeated CPU alerts show that the VM size is too small and needs scaling.
- **Autoscaling and automation:** The same metric is used to scale resources or trigger automated actions.
- **Cost control:** Helps find overused or wrongly sized VMs.
- **No manual checking:** Nobody needs to watch the dashboard all day.

---

## 2. What We Will Build

| # | Task |
|---|------|
| 1 | Open Azure Monitor in the Azure Portal |
| 2 | View the **Percentage CPU** metric of a VM |
| 3 | Create an alert rule: **CPU > 70%** |
| 4 | Send an **email notification** using an Action Group |
| 5 | Generate CPU load with the `stress` tool on the VM |
| 6 | Verify the alert and the email |

---

## 3. Prerequisites

- An Azure account with an active subscription
- A **running** Linux VM (Ubuntu) with SSH access
- The VM's public IP address and username
- A valid email address to receive alerts

> **Note:** Azure Monitor is built into Azure. You do not create it separately. You only create an **Alert Rule** and an **Action Group**.

---

## Step 1: Open Azure Monitor

1. Open the Azure Portal: https://portal.azure.com
2. In the top search bar, type **Monitor**.
3. Click **Monitor**.

✅ **Check:** The left menu shows **Overview, Alerts, Metrics, Logs**.

---

## Step 2: Check the CPU Metric

Before creating an alert, confirm that the VM is sending CPU data.

1. In Monitor, click **Metrics**.
2. Click **Select a scope**.
3. Set **Resource type** to **Virtual machines**.
4. Set **Location** to the region of your VM.
5. Expand your Resource Group and tick your **VM** (not the Resource Group).
6. Click **Apply**.
7. Choose these values:
   - **Metric Namespace:** Virtual machine standard metrics
   - **Metric:** Percentage CPU
   - **Aggregation:** Avg
8. Set the time range to **Last 1 hour**.

✅ **Check:** The legend shows your VM name with a number (for example `1.3%`). An idle VM normally shows 1% to 5%.

> **How to read the graph:** The solid line is real data. A dotted line means no data was available for that time, so ignore it.

---

## Step 3: Create the Alert Rule

1. On the Metrics page, click **New alert rule** (or go to **Monitor > Alerts > + Create > Alert rule**).

### 3.1 Scope tab

1. Click **Select scope**.
2. Expand your Resource Group and tick your **VM**.
3. Click **Apply**.

✅ **Check:** "Selected resources: 1 virtual machine" is shown.

4. Click **Next: Condition >**.

### 3.2 Condition tab

1. Click **Select a signal** and choose **Percentage CPU**.
2. Enter these values:

| Setting | Value |
|---------|-------|
| Operator | Greater than |
| Aggregation type | Average |
| Threshold value | 70 |
| Check every | 1 minute |
| Lookback period | 5 minutes |

✅ **Check:** The preview graph shows the 70 threshold line with no red error.

3. Click **Next: Actions >**.

---

## Step 4: Create the Action Group (Email Notification)

An **Action Group** defines who gets notified when the alert fires.

1. In the **Actions** tab, click **Create action group**.

### 4.1 Basics tab

| Setting | Value |
|---------|-------|
| Subscription | Your subscription |
| Resource group | Your Resource Group |
| Region | Keep the default |
| Action group name | `cpu-alert-ag` |
| Display name | `cpuag` (maximum 12 characters) |

### 4.2 Notifications tab

1. **Notification type:** choose **Email/SMS message/Push/Voice**.
2. **Name:** `email-me`
3. Click the **pencil (Edit) icon**.
4. Tick **Email** and enter your email address.
5. Leave SMS, Azure mobile app, and Voice **unticked**.
6. Keep **Enable the common alert schema** set to **No**.
7. Click **OK**.

> ⚠️ Do **not** choose **Email Azure Resource Manager Role**. That option emails all users of an Azure role, not your own email address.

### 4.3 Actions tab

- Leave it **empty**. Email is already configured in the Notifications tab. This tab is only for items like Azure Function, Logic App, or Webhook.

### 4.4 Review + create

1. Confirm the values:
   - Action group name: `cpu-alert-ag`
   - Notification type: Email/SMS message/Push/Voice
   - Name: `email-me` (Selected: Email)
   - Actions: None
2. Click **Create**.

✅ **Check:** You return to the alert rule page and `cpu-alert-ag` appears under Actions.

### 4.5 Verify your email

Azure sends a mail such as *"You've been added to an action group"*.

1. Open your inbox.
2. Also check **Spam/Junk**.
3. Click the verify link if one is present.

> Emails must be verified before the action group can send notifications.

---

## Step 5: Finish the Alert Rule

### Details tab

| Setting | Value |
|---------|-------|
| Severity | 2 - Warning |
| Alert rule name | `high-cpu-alert` |
| Resource group | Your Resource Group |

Click **Review + create** and check:

| Item | Expected value |
|------|----------------|
| Signal | Percentage CPU |
| Operator | Greater than |
| Aggregation | Average |
| Threshold | 70 |
| Lookback / Check every | 5 minutes / 1 minute |
| Action group | cpu-alert-ag (1 Email) |
| Severity | 2 - Warning |

Click **Create**.

---

## Step 6: Verify the Alert Rule and Email

1. Go to **Monitor > Alerts > Alert rules**.
2. Find `high-cpu-alert`.

✅ **Check:** Status is **Enabled** (green tick), Condition is **Percentage CPU > 70**, and Target scope is your VM.

> If the status is **Disabled**, select the rule and click **Enable**.

---

## Step 7: Run the Stress Test on the VM

### 7.1 Connect to the VM

```bash
ssh <username>@<VM-public-IP>
```

✅ **Check:** The prompt looks like `username@vm-name:~$`.

### 7.2 Install the stress tool

```bash
sudo apt update
sudo apt install stress -y
```

Verify the installation:

```bash
stress --version
```

### 7.3 Check the number of CPU cores

```bash
nproc
```

> Use this number as the value for `--cpu`. Example: `2` cores means `--cpu 2`.

### 7.4 Open a second terminal for monitoring

Open a **new** terminal, connect with SSH again, and run:

```bash
top
```

> Press `q` to exit `top`.

### 7.5 Start the stress test (in the first terminal)

```bash
stress --cpu 2 --timeout 600
```

| Part | Meaning |
|------|---------|
| `--cpu 2` | Run 2 workers that load 2 CPU cores |
| `--timeout 600` | Stop automatically after 600 seconds (10 minutes) |

✅ **Check:** In `top`, the `stress` processes show about 100% CPU.

---

## Step 8: Verify the Final Result

Wait **5 to 10 minutes** after starting the stress test. The alert needs the 5-minute average to be above 70%.

| # | What to check | Where | Expected result |
|---|---------------|-------|-----------------|
| 1 | CPU graph | Monitor > Metrics | CPU rises above 70% |
| 2 | Fired alert | Monitor > Alerts | An alert with status **Fired** |
| 3 | Email | Your inbox (and Spam) | Subject like `Fired:Sev2 Azure Monitor Alert high-cpu-alert` |

After the stress test ends, CPU returns to normal and Azure sends a **Resolved** email.

---

## Step 9: Cleanup

- **Stop (Deallocate)** the VM to avoid extra cost.
- Delete the alert rule if it is no longer needed. The rule costs about **0.10 USD/month**.

---

## Errors and Solutions

| # | Error / Problem | Cause | Solution |
|---|-----------------|-------|----------|
| 1 | *"Custom Metric Usage has not enabled selection on resource groups. Please deselect the resource group and select a subscription to continue."* | Resource type was set to **Custom Metric Usage**, and a Resource Group was ticked. | Click **Clear all selections**. Set **Resource type** to **Virtual machines**, set the correct **Location**, then tick the **VM** itself and click **Apply**. |
| 2 | Graph is empty, flat at 0%, legend shows `--` | No metric data reached the graph. Possible causes: VM is stopped, wrong scope, filter mismatch, or the VM just started. | Confirm VM status is **Running**. Select the **VM directly** as scope (not the whole subscription with a filter). Set time range to **Last 1 hour**. Wait 3 to 5 minutes and click **Refresh**. |
| 3 | Dotted line on the graph | Azure had no data for that period. | Ignore the dotted part. The solid line is the real data. |
| 4 | Selected **Email Azure Resource Manager Role** by mistake (OK button disabled, asks to select a role) | Wrong notification type. It emails all users of an Azure role. | Cancel the panel. Choose **Email/SMS message/Push/Voice**, tick **Email**, and enter your email address. |
| 5 | Red message: *"Please configure the notification by clicking the edit button"* | Notification type was selected but details were not saved. | Click the **pencil (Edit) icon**, tick **Email**, enter the address, and click **OK**. |
| 6 | Not sure what to select in the **Actions** tab (Automation Runbook, Azure Function, Event Hub, ITSM, Logic App, Webhook) | This tab is for automated actions, not for email. | Leave it **empty**. Email is configured in the **Notifications** tab. |
| 7 | Alert email not received | Email not verified, mail went to Spam, or wrong address. | Check Inbox and **Spam/Junk**. Click the verification link. Re-check the email in the Action Group. Confirm the alert rule has `cpu-alert-ag` attached. |
| 8 | Alert rule status shows **Disabled** | Rule was not enabled. | Select the rule in **Monitor > Alerts > Alert rules** and click **Enable**. |
| 9 | Alert does not fire | Stress ran for too short a time, or the threshold is too high. | Let `stress` run at least **5 to 10 minutes**. Confirm Aggregation is **Average**. Temporarily lower the threshold (for example to 50). Confirm `--cpu` equals the `nproc` value. |
| 10 | `stress: command not found` | The `stress` package is not installed. | Run `sudo apt update` and `sudo apt install stress -y`. |
| 11 | `ssh: connection timed out` | Port 22 is blocked or the VM is not running. | Confirm the VM is **Running**. Allow inbound **port 22** in the Network Security Group. Confirm the public IP is correct. |

---

## Final Configuration Summary

| Component | Value |
|-----------|-------|
| Metric | Percentage CPU |
| Aggregation | Average |
| Operator | Greater than |
| Threshold | 70% |
| Check every | 1 minute |
| Lookback period | 5 minutes |
| Severity | 2 - Warning |
| Alert rule name | `high-cpu-alert` |
| Action group name | `cpu-alert-ag` |
| Display name | `cpuag` |
| Notification type | Email/SMS message/Push/Voice |
| Notification name | `email-me` |
| Stress command | `stress --cpu 2 --timeout 600` |

---

**Tags:** `#Azure` `#AzureMonitor` `#DevOps` `#CloudComputing` `#Monitoring` `#Alerts` `#Learning`
