# 02 - Trellix ePO Deployment & Endpoint Self-Protection

| Field | Details |
| :--- | :--- |
| **ePO Server** | `cys-epo-16` (`10.1.4.6`) - Trellix ePO 5.10 SP1 Update 7 + MS SQL Server 2019 Express |
| **Target Workstation** | `W10A-16` (`10.1.1.25`) - Windows 10 Enterprise |
| **Deployed Packages** | Trellix Agent `5.8.6.185`, Trellix DXL Client `6.0.3.1683`, Endpoint Security Platform `10.7`, Endpoint Security Threat Prevention `10.7` |
| **MITRE ATT&CK Mapped** | `T1562.001` (Impair Defenses: Disable or Modify Tools) |

---

## Executive Summary

This writeup covers the single-server deployment of **Trellix ePolicy Orchestrator (ePO) 5.10** with SQL Server 2019 Express, upgrading to **SP1 Update 7**, checking in endpoint security packages, deploying the **Trellix Agent** and **Endpoint Security (ENS) 10.7** to a Windows 10 workstation, and hardening client tamper resistance through the **Endpoint Security Common Policy**.

---

## Part 1: All-in-One ePO Server Deployment & Upgrade

### 1. Architecture & Preparation

* **Single-Server Sizing:** In an all-in-one deployment (ePO application server, Agent Handler, and SQL database on one host), Trellix recommends a maximum of **< 10,000 endpoints** before scaling out to dedicated database servers and distributed Agent Handlers.
* **Domain & Service Account Prep:** Created the `EPOServers` Organizational Unit in Active Directory, joined the ePO server to the domain, and provisioned a dedicated administrative service account (`EPOAdmin`).
* **Pre-Install Registry Requirement:** Enabled TLS 1.0 server support under `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server` (`Enabled = 1`, `DisabledByDefault = 0`) to satisfy the installer prerequisite.

### 2. Database Tuning & SP1 Update 7

1. Installed **MS SQL Server 2019 Express** and **Trellix ePO 5.10 SP1**.
2. Installed SQL Server Management Studio (SSMS) and set **`Auto Close = False`** on both the primary ePO database (`ePO_EPO-24`) and Events database (`ePO_EPO-24_Events`) to prevent connection drops and performance degradation.
3. Removed the incompatible `ContentFeed Extension (1.0.0.135)` under **Software -> Extensions** prior to running `ePOUpdater` for **SP1 Update 7**.

![Initial ePO console login showing Product Installation Status](images/01-epo-initial-login.png)

### 3. Software Catalog & Package Check-In

Verified in **Software Catalog** that **Trellix Agent 5.8 (`5.8.6.185`)**, **Trellix Data Exchange Layer 6.0**, and the **Trellix Endpoint Security 10.7 Enterprise Bundle** were checked in and up to date, and confirmed overall package deployment health under **Product Installation Status**.

![Software Catalog showing Trellix Agent 5.8.6.185 checked in and up to date](images/02-trellix-agent-software-catalog.png)

![Product Installation Status showing licensed and installed Trellix packages](images/03-product-installation-status.png)

---

## Part 2: Endpoint Onboarding & ENS Deployment

1. Created a System Tree subgroup (`Non-AD Managed Systems`), added `W10A-16` (`10.1.1.25`), and configured **Server Settings -> Agent Contact Method** to prioritize **IP address** first for reliable wake-up communication.
2. Deployed the Trellix Agent and pushed **Endpoint Security Platform 10.7** and **Endpoint Security Threat Prevention 10.7** via **Product Deployment** (`Run Immediately`).
3. **Managed State Transition:** Upon agent check-in, the workstation's **Managed State** transitioned from **Unmanaged** to **Managed**.
4. **Centralized Inventory Verification:** Under **System Tree -> W10A-16 -> Products**, ePO confirmed installed package versions (`Agent 5.8.6.185`, `Trellix DXL Client 6.0.3.1683`), action type (`Install`), timestamp, and `Successful` status.

![System Tree Products tab verifying installed Trellix components on W10A-16](images/04-endpoint-products-inventory.png)

---

## Part 3: Endpoint Security Common Policy & Tamper Resistance

### 1. Policy Purpose & Configuration

The **Endpoint Security Common Policy** governs core client behavior across all ENS modules, including user interface visibility, diagnostic logging, update controls, and Self Protection. A custom policy (`New Common Policy`) was duplicated from `My Default` and assigned to the `Lab 2` System Tree group with the following hardening settings:

* **Uninstall Protection:** Enabled *Require password to uninstall the client*.
* **Self Protection:** Enabled *Block and report* for Files and folders, Registry keys, and Processes.
* **Logging & Telemetry:** Enabled debug logging and set ePO event reporting to **All**.
* **User Controls:** Disabled the client-side *Update Now* button.

> **Policy Enforcement Behavior:** If no manual Agent Wake-Up Call is sent after assigning a policy in ePO, the endpoint does not update immediately. Instead, it pulls and enforces the new settings on its next scheduled **Agent-Server Communication Interval (ASCI)**, which defaults to **every 60 minutes**.

### 2. Anti-Tampering Validation (`MITRE ATT&CK T1562.001`)

#### Test A: Unauthorized Uninstallation Attempt
Attempting to uninstall **Trellix Endpoint Security Threat Prevention** through Windows Control Panel (`Programs and Features`) was intercepted by an **Uninstall Password Entry** prompt, preventing removal without administrative authorization.

![Uninstall Password Entry prompt blocking unauthorized ENS removal](images/05-uninstall-password-protection.png)

#### Test B: Terminating Services via Task Manager
Attempting to stop Trellix processes (`TA Compat service` / `mfeesp.exe`) from Windows Task Manager failed with **`Unable to stop service: Access is denied.`**

![Task Manager Access Denied error when attempting to stop Trellix service](images/06-self-protection-access-denied.png)

#### Test C: Endpoint Self Protection Event Log Verification
Inspecting the local **Trellix Endpoint Security Event Log** confirmed that every termination attempt was automatically blocked and logged under `T1562.001`:

> `T1562.001 W10A-16\Student ran C:\Windows\System32\Taskmgr.exe, which attempted to access the process mfeesp.exe, violating the rule "Core Protection - Protect Trellix processes from unauthorized access and termination", and was blocked.`

![Trellix Endpoint Security Event Log showing blocked Task Manager tampering attempts](images/07-self-protection-event-log.png)

---

## Key Takeaways

* Disabling SQL `Auto Close` and prioritizing IP-based Agent Contact Methods eliminates common ePO instability and agent wake-up failures.
* Enabling **ENS Common Policy Self Protection** and uninstall passwords directly mitigates `MITRE ATT&CK T1562.001`, preventing both users and post-exploitation malware from blinding endpoint defenses.
