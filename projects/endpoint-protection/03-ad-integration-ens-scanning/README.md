# 03 - Active Directory Integration & ENS Threat Scanning

| Field | Details |
| :--- | :--- |
| **Domain / OU Synced** | `CYBER.lab` -> `OU=Windows-Workstation,DC=CYBER,DC=lab` |
| **ePO Server / Endpoint** | `cys-epo-16` (`10.1.4.6`) / `W10A-16` (`10.1.1.25`) |
| **Policies Created** | `Student16 On Access Scan Policy`, `EICAR deletion` (Right-Click On-Demand Scan), KB74059 Scheduled Scans |
| **References Applied** | Trellix KB66909 (AD Exclusions), Trellix KB74059 (On-Demand Best Practices), Trellix KB87752 (Event Filtering) |

---

## Executive Summary

This writeup documents the integration of **Active Directory** into Trellix ePO for automated endpoint discovery and policy inheritance, followed by the configuration, tuning, and centralized telemetry validation of **Trellix ENS On-Access** and **On-Demand** scanning engines.

---

## Part 1: Active Directory Integration & GPO Prerequisites

### 1. Enterprise Push Preparation

To allow ePO to discover domain systems and push the Trellix Agent remotely across active host firewalls, three Active Directory Group Policy Objects were deployed to the `Windows_Workstations` OU:

1. **Delegated Local Admin Access (`Lab3LocalAdmins`):** Created an `EPO Administrators` domain group (member of Domain Admins with `EPOAdmin` added) and pushed it into the local `Administrators` group on domain workstations.
2. **Firewall & Remote Access (`Remote File Share`):** Enabled File and Printer Sharing rules (excluding print spooler), ICMP Echo, and an inbound rule (`Blue Zone Inbound Allow`) permitting `10.1.4.0/24`.
3. **Disable Remote UAC via Registry GPO:** Deployed a Computer Configuration Registry Preference setting `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\LocalAccountTokenFilterPolicy` (`REG_DWORD = 1`) so remote administrative shares (`ADMIN$`) accept agent push credentials.

### 2. Targeted OU Synchronization

Registered the Domain Controller as an LDAP Registered Server in ePO and configured synchronization strictly against the `Windows-Workstation` Organizational Unit (with duplicate entries disabled).

![ePO Server Task Log and Group Details confirming AD OU synchronization](images/01-ad-sync-epo.png)

### 3. Architectural Design Considerations

* **Why Sync Select OUs Instead of the Entire AD Forest?** Syncing top-to-bottom imports non-endpoint containers (user accounts, printers, stale objects) and creates severe risk of unintentionally pushing workstation policies or software deployments onto Domain Controllers or production databases.
* **Why Domain Controllers Must Never Share Workstation ENS Policies:** Aggressive workstation On-Access scanning, client firewalls, and midday full scans can lock `NTDS.dit`, `SYSVOL`, and DNS database files, spiking authentication latency or causing directory corruption. Per **Trellix KB66909** and Microsoft guidance, Domain Controllers require dedicated server policies with explicit process exclusions (such as `lsass.exe`, `ntfrs.exe`) and database path exclusions.

---

## Part 2: ENS On-Access Scan Hardening & Exclusions

### 1. Custom On-Access Scan Policy (`Student16 On Access Scan Policy`)

Duplicated `My Default` under **Policy Catalog -> Endpoint Security Threat Prevention -> On-Access Scan** and configured:
* Enabled all advanced scanning options except *Detect suspicious email attachments*.
* Enabled behavioral ransomware detection and **AMSI** (Antimalware Scan Interface) for enhanced script inspection.
* Set **Trellix GTI Sensitivity Level** to **High**.
* Configured custom user threat notification: **`NBCC Cybersecurity Team has Detected a Threat!`**

![Student16 On Access Scan Policy configuration part 1](images/02-on-access-scan-policy-1.png)

![Student16 On Access Scan Policy configuration part 2 showing GTI High, AMSI, and custom message](images/03-on-access-scan-policy-2.png)

### 2. Real-Time EICAR Detection & Exclusion Testing

Dropping the standard EICAR test string (`EICARTest.txt`) onto `W10A-16` triggered an immediate On-Access **Delete** action displaying the custom NBCC banner.

![On-Access Scan detecting and deleting EICARTest.txt with custom message](images/04-eicar-on-access-detection.png)

Next, an explicit read/write exclusion (`*EICARTest.txt`) was added to the policy to validate exclusion mechanics. Once enforced, `EICARTest.txt` remained intact on the Windows 10 desktop without triggering real-time deletion.

![On-Access Scan policy showing EICARTest.txt exclusion](images/05-on-access-exclusion-policy.png)

![EICARTest file remaining on W10A-16 desktop after applying exclusion](images/06-eicar-excluded-desktop.png)

### 3. High-Risk vs. Low-Risk Processes & Server Policy Tuning

* **Exchange Server Policy Review (`On-Access Scan for Exchange`):** Comparing the built-in Exchange read-only policy showed pre-populated **Low Risk** process definitions (`store.exe`, `EdgeTransport.exe`, `RPCServ.exe`) and specialized file exclusions (`*.edb`, `*.chk`, `*.config`, `*.dia`, `*.wsb`). Because Exchange performs continuous millisecond disk I/O against large mail databases, excluding database directories prevents file locks and mail outages while mail gateway tools scan payloads separately.
* **High-Risk vs. Low-Risk & "Let McAfee Decide":** High-Risk processes (browsers, script engines) scan aggressively on both read and write, whereas Low-Risk processes (trusted databases, backup agents) scan only on write to avoid I/O bottlenecks. Selecting **Let McAfee decide** always inspects writes/modifications while skipping redundant read scans for unmodified files already cached as clean in the local AMCore scan cache under the current definition set.
* **Temporary End-User Bypass:** Allowing users to pause On-Access Scan should be disabled by default and only permitted temporarily (via admin bypass password) to troubleshoot severe application crashes, performance lag, or file locks during large builds.

![Comparison of On-Access Scan for Exchange Low-Risk processes and exclusions](images/07-exchange-on-access-policy.png)

---

## Part 3: On-Demand Scanning, KB74059 Scheduling & Centralized Telemetry

### 1. Right-Click On-Demand Scan Customization

Running a manual right-click **Scan for threats** against the excluded `EICARTest.txt` under `My Default` detected the file but only took the action **`Continue scanning`**.

![Default right-click scan detecting EICARTest.txt with Continue scanning action](images/08-right-click-scan-default.png)

Creating a custom On-Demand policy (`EICAR deletion`) with the primary threat action changed to **Delete files** immediately remediated the file on right-click execution. *(Note: Right-click scan policies intentionally omit a "Scan Locations" section because the Windows Explorer context menu supplies the target path dynamically at execution time.)*

![Custom EICAR deletion right-click scan policy and Delete action confirmation](images/09-right-click-scan-delete.png)

### 2. Implementing Trellix KB74059 Scheduled Scans

Configured three recommended scheduled client tasks on the `Windows-Workstation` System Tree group (with `Scan anytime`, `CPU limit = 80%`, and a 2-hour task timeout so scans complete even when workstations are active):

| Client Task Name | Task Type | Schedule | Target Scope | Detects Desktop EICAR? |
| :--- | :--- | :--- | :--- | :---: |
| `On-Demand - Memory and Processes (Daily)` | Custom On-Demand Scan | Daily @ 8:00 AM | Memory for rootkits & Running processes | **No** (passive file on disk) |
| `On Demand Active User Daily` | Custom On-Demand Scan | Daily @ 12:00 PM | User profile, Desktop, Temp, Registry | **Yes** |
| `On-Demand Scan - Full Scan` | Policy Based On-Demand Scan | Weekly / Daily @ 6:00 PM | All local drives and subfolders | **Yes** |

![Assigned Client Tasks showing KB74059 scheduled On-Demand scan tasks](images/10-scheduled-ondemand-tasks.png)

Running `On Demand Active User Daily` via **Run Client Task Now** validated the hypothesis: the scan located `EICARTest.txt` inside the user profile desktop directory and logged **Event ID `1278`** (`File infected. No cleaner available, file deleted successfully`).

![Threat Event Log and Server Task Log confirming Active User Daily scan detected and deleted EICAR](images/11-active-user-scan-detection.png)

### 3. Centralizing Scan Completion Telemetry (Event ID `1203`)

Checking endpoints individually does not scale across thousands of workstations. To verify scan completion centrally in ePO, **Server Settings -> Event Filtering** was updated to **Store selected in Trellix ePO** (resolving the known issue where informational scan completion events are dropped before reaching ePO). After pushing the policy update, the ePO **Threat Event Log** for `W10A-16` successfully recorded **Event ID `1202`** (*On-Demand Scan started*) and **Event ID `1203`** (*On-Demand Scan complete*).

![ePO Threat Event Log showing Event ID 1202 and Event ID 1203 for W10A-16](images/12-event-id-1203-scan-complete.png)

---

## Key Takeaways

* Targeted Active Directory OU synchronization pairs automated onboarding with safe policy boundaries between workstations and infrastructure servers.
* Enabling centralized ePO **Event Filtering** for Event IDs `1202` and `1203` turns On-Demand scan compliance into auditable enterprise telemetry.
