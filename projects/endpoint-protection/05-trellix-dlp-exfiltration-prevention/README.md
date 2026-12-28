# 05 - Trellix Data Loss Prevention (DLP) & USB Exfiltration Controls

| Field | Details |
| :--- | :--- |
| **ePO Server / Evidence Share** | `cys-epo-16` (`10.1.4.6`) / Hidden SMB share `\\10.1.4.6\evidence$` |
| **Managed Workstation** | `W10A-16` (`10.1.1.25`) - Trellix DLP Endpoint `11.14.1.3962` |
| **Protected Network Share** | `\\10.1.4.6\IT_Share` |
| **Controls Built** | Baseline SIN Keyword USB Block + Custom Multi-Layered Network Share & IT Dictionary USB Block |

---

## Executive Summary

This writeup documents the end-to-end deployment and policy engineering of **Trellix Data Loss Prevention (DLP) Endpoint for Windows**. It covers hidden SMB evidence storage setup, Active Directory-mapped RBAC permission sets, policy revision tracking, baseline keyword exfiltration blocking, and a **custom multi-layered DLP control** combining **Location Content Fingerprinting** with a reusable **IT Infrastructure Dictionary** to stop sensitive files from `\\10.1.4.6\IT_Share` from being copied to removable USB drives.

---

## Part 1: Infrastructure Setup, RBAC & Client Deployment

### 1. Evidence Storage & Licensing

* Created `C:\dlp_resource\evidence` on the ePO server and shared it as a hidden administrative SMB share (`\\10.1.4.6\evidence$`) with share permissions configured for ePO evidence collection.
* Applied the Trellix Device Control / DLP license key under **DLP Settings** and verified credential connectivity to the evidence share.

### 2. Delegated Permission Set (`DLP Lab - DLP Administrators`)

Created an End-User Group definition (`DLP Lab - DLP Administrators`) mapped to Active Directory `Domain Admins` and `Enterprise Admins`, and built a matching ePO **Permission Set** granting full access across Data Protection modules (Policy Catalog, DLP Policy Manager, Classifications, Definitions, Incident Management, Operational Events, Case Management, and DLP Settings).

![Trellix ePO Permission Set configuration for DLP Lab - DLP Administrators](images/01-dlp-permission-set.png)

### 3. Client Deployment & Verification

Deployed **Trellix DLP Endpoint for Windows (`11.14.1.3962`)** to `W10A-16` (`10.1.1.25`) via ePO Product Deployment and verified installation both locally on the workstation (**DLP Endpoint Console**) and centrally in ePO (**System Tree -> Products**).

![DLP Endpoint Console running on managed Windows 10 workstation W10A-16](images/02-dlp-endpoint-console-installed.png)

![ePO System Tree Products tab confirming UDLP 11.14.1.3962 installed on W10A-16](images/03-dlp-epo-product-inventory.png)

---

## Part 2: DLP Policy Lifecycle, Revision Tracking & SIN USB Control

### 1. Policy Architecture & Operational Controls

1. **Classification:** Created a `DLP Lab` classification group with a content classification criterion matching the keyword **`SIN`**.
2. **Rule Set (`DLP Lab - SIN Check Rule`):** Created a **Removable Storage Protection** rule (`Test - Customer Data`, Severity: `Major`, Enforced on: `Windows`) configured with Reaction = **Block**, custom user pop-up notification, **Report Incident**, and **Store original file as evidence**.
3. **Policy Assignment & Publishing Workflow:**
   * **`Pending Changes` (Red `Yes`):** Indicates draft modifications (such as attaching a rule set or editing a dictionary) that are not yet active. To publish them, navigate to **DLP Policy Manager -> Policy Assignment -> Actions -> Apply Selected Policies**, which flips `Pending Changes` to `No`.
   * **`Revision` Field:** Increments by 1 every time policy changes are applied (shown as **Revision `3`** below). Comparing the ePO revision number against **DLP Endpoint Console -> About** on the client confirms the endpoint is enforcing the exact latest policy.
   * **Forcing Immediate Endpoint Sync:** Issue an **Agent Wake-Up Call** from ePO System Tree with *Force complete policy and task update* checked (or run **Check New Policies** and **Enforce Policies** locally from Trellix Agent Status Monitor).

![DLP Policy Manager Policy Assignment showing Revision 3 and Pending Changes No](images/04-dlp-policy-assignment-revision.png)

### 2. Validation: Blocking Sensitive SIN File Transfer to USB

Attempting to copy a text file (`SIN.txt`) containing the keyword `SIN` to a connected USB drive on `W10A-16` was immediately blocked:
* **Endpoint Behavior:** Windows displayed `Error 0x80004005: Unspecified error` interrupting the file copy, while the **DLP Endpoint Console** displayed the user notification toast and recorded the `Removable Storage Protection` event.
* **Centralized Telemetry:** ePO **DLP Incident Manager** logged the incident with `Severity: Major`, `Actual Action: Block`, reporting computer `W10A-16`, and user `CYBER\Administrator`.

![DLP Endpoint Console notification history and DLP Incident Manager showing blocked SIN transfer](images/05-dlp-sin-usb-blocked-console.png)

![Windows copy interruption Error 0x80004005 alongside ePO DLP Incident Manager Block records](images/06-dlp-sin-usb-blocked-error.png)

---

## Part 3: Custom Multi-Layered DLP Control (`\\10.1.4.6\IT_Share`)

### 1. Control Design

To protect sensitive IT network architecture documentation without blocking harmless local files, a **multi-layered DLP control** was designed combining file origin tracking with reusable keyword matching:

1. **Origin Tracking (`Location Content Fingerprinting`):**
   * Created a network share (`\\10.1.4.6\IT_Share`), defined it under **Classification -> Definitions -> Network Share** (`DLP Lab - IT Network Share`), and linked it to the **`DLP Lab IT Network Share Data`** classification using **Location Content Fingerprinting** so Trellix tracks files originating from that share.
2. **Reusable Content Dictionary (`DLP Lab - IT Dictionary`):**
   * Built a centralized custom dictionary containing infrastructure terms (`firewall`, `router`, `subnet`, `vlan`, `gateway`, `switch`, `admin_pass`) and attached it to the **`IT Share + Dictionary Match`** classification so terms can be maintained in one place without editing rules.
3. **Removable Storage Enforcement:**
   * Applied the rule to outgoing USB transfers (`Copy Direction: Outgoing`, `Actual Action: Block`, `Severity: Major`, evidence capture enabled) and updated the active policy (`DLP Lab - Windows 10 Workstation`, **Revision 4**).

### 2. Validation & Forensic Evidence in DLP Incident Manager

Copying `\\10.1.4.6\IT_Share\network_audit.txt` to a FAT32 USB flash drive (`E:\`) triggered an immediate **Block** action on `W10A-16`. Inspecting **Incident ID 4** in **DLP Incident Manager** verified full forensic context:

* **Source Path:** `\\10.1.4.6\it_share\network_audit.txt`
* **Destination Path:** `e:\` (`VendorCo ProductCode USB Device`, `FAT32`)
* **Source Application:** `explorer.exe`
* **Matched Classification:** `IT Share + Dictionary Match (3)`
* **Highlighted Evidence Match Strings:** `for VLAN subnet 192.168.10.25 gateway 192.168.10.1` (`Unique Match Strings: gateway | subnet | vlan`)

![DLP Incident Manager forensic view showing blocked network_audit.txt from IT_Share with highlighted dictionary matches](images/07-custom-dlp-it-share-incident.png)

![DLP Endpoint Console Notifications History confirming network_audit.txt was blocked](images/08-custom-dlp-it-share-console.png)

---

## Key Takeaways

* Always follow the **Define -> Rule -> Apply Pending Policies -> Wake Up & Verify Revision ID -> Test** lifecycle in Trellix ePO to prevent testing stale policy revisions.
* Combining **Location Content Fingerprinting** with centralized **Dictionaries** produces high-precision DLP rules that protect critical repositories while keeping false positives and maintenance overhead low.
