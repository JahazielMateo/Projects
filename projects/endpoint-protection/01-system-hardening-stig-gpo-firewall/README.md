# 01 - Windows Server Hardening: DISA STIG & GPO Host Firewall

| Field | Details |
| :--- | :--- |
| **Target Host** | `WSRV-STIG-16` (`10.1.2.12`) - Microsoft Windows Server 2022 Standard (21H2) |
| **Domain Controller** | `VSJ_SECS1078A_CYSTU216-DC` (`10.1.2.4`) |
| **Tools Used** | SCAP Compliance Checker (SCC 5.9), DISA STIG Viewer, Active Directory, Group Policy Management Console (GPMC), FileZilla Server, PowerShell |
| **Benchmark** | Microsoft Windows Server 2022 STIG SCAP Benchmark (Release 5) |

---

## Executive Summary

This writeup documents two foundational endpoint hardening controls on Windows Server 2022:
1. **Baseline Compliance Assessment & Remediation:** Scanning a fresh Windows Server 2022 host against the DISA STIG SCAP benchmark, analyzing findings in STIG Viewer, remediating high-risk authentication and anonymous enumeration weaknesses, and verifying the improved compliance score.
2. **Centralized Host Firewall Enforcement:** Joining the server to Active Directory, placing it inside a dedicated Organizational Unit (`Windows Server 2022`), and using Group Policy (`Firewall Settings Server 2022`) to strictly govern inbound TCP port `21` traffic.

---

## Part 1: DISA STIG Baseline Assessment & Remediation

### 1. Initial SCAP Baseline Scan

Running SCAP Compliance Checker (SCC 5.9) against `WSRV-STIG-16` produced an initial compliance score of **45.7%** (Status: **RED**) across **273 total benchmark rules**:

* **Pass:** 85
* **Fail:** 101
* **Not Applicable:** 50
* **Not Checked:** 37

![Initial SCAP Non-Compliance Report showing 45.7% score on WSRV-STIG-16](images/01-initial-scap-scan.png)

### 2. Targeted STIG Remediations

Two critical misconfigurations were selected from the scan results and remediated via Local Group Policy (`gpedit.msc`):

1. **`V-254381` - Disable WinRM Basic Authentication**
   * **Risk:** Basic authentication transmits credentials in plain text, increasing the risk of credential interception and lateral movement.
   * **Remediation Path:** `Computer Configuration -> Administrative Templates -> Windows Components -> Windows Remote Management (WinRM) -> WinRM Service -> Allow Basic authentication` set to **Disabled**.
2. **`V-254467` - Restrict Anonymous Enumeration of SAM Accounts and Shares**
   * **Risk:** Allowing anonymous logon users (null sessions) to enumerate account names and shared resources gives attackers a direct map of targets on the server.
   * **Remediation Path:** `Computer Configuration -> Windows Settings -> Security Settings -> Local Policies -> Security Options -> Network access: Do not allow anonymous enumeration of SAM accounts and shares` set to **Enabled**.

### 3. Post-Remediation Verification

After applying the policy updates and re-running the SCAP scan, the compliance score on `WSRV-STIG-16` increased from **45.7%** to **46.77%**, confirming both findings moved from Fail to Pass.

![Post-Remediation SCAP Report showing improved 46.77% score](images/02-remediated-scap-scan.png)

### 4. STIG Viewer Analysis & Enterprise Scalability

Importing the XCCDF results into **DISA STIG Viewer** provides granular visibility into each CAT I, CAT II, and CAT III rule (showing **99 Open**, **86 Not A Finding**, **50 Not Applicable**, and **38 Not Reviewed** out of 273 rules).

![STIG Viewer Checklist displaying 273 rules and status breakdown](images/03-stig-viewer-checklist.png)

**Scalability Limitation & Automated Alternative:**
While STIG Viewer is practical for inspecting a single server, it does not scale across enterprise fleets because:
* Reviewing findings and checking boxes manually is time-consuming and prone to drift.
* It lacks a centralized management dashboard or network-wide scanning workflow.
* It is strictly an auditing and tracking tool; it cannot automatically enforce or repair misconfigured settings.

For large environments, **Ansible** ([ansible.com](https://www.ansible.com/)) provides an automated, agentless alternative. Security teams can codify STIG baselines (such as password policies, WinRM restrictions, and audit settings) into reusable playbooks, push configurations across hundreds of servers simultaneously over the network, detect drift, and remediate non-compliant settings automatically from a centralized control plane.

---

## Part 2: Centralized Host Firewall Management via Group Policy

### 1. Domain & GPO Configuration

1. Joined `WSRV-STIG-16` (`10.1.2.12`) to the domain and moved the computer object into a dedicated Organizational Unit named **`Windows Server 2022`**.
2. Created a Group Policy Object named **`Firewall Settings Server 2022`** and linked it to the `Windows Server 2022` OU.
3. Enforced Windows Defender Firewall **On** across all three network profiles (**Domain**, **Private**, and **Public**).
4. Selected **TCP Port 21** (default control port for **FileZilla FTP Server**) to validate dynamic firewall control from the Domain Controller (`10.1.2.4`).

### 2. Baseline Connectivity Verification (Before GPO Allow Rule)

Before installing FileZilla Server or opening the port, running `Test-NetConnection` confirmed that Windows Server does not listen on port 21 by default and Windows Defender Firewall drops inbound requests:

```powershell
Test-NetConnection 10.1.2.12 -p 21
```

* **Result:** `PingSucceeded : True`, `TcpTestSucceeded : False`

![Initial PowerShell Test-NetConnection output showing TCP port 21 failed](images/04-firewall-initial-test.png)

### 3. GPO Allow Rule Verification

After installing FileZilla Server on `WSRV-STIG-16` and editing `Firewall Settings Server 2022` to add an inbound **Allow** rule for TCP port 21, running `gpupdate /force` and re-testing from `10.1.2.4` succeeded:

```powershell
Test-NetConnection 10.1.2.12 -p 21
# RemotePort       : 21
# SourceAddress    : 10.1.2.4
# TcpTestSucceeded : True
```

![PowerShell Test-NetConnection confirming GPO allowed inbound TCP port 21](images/05-firewall-gpo-allow-port21.png)

### 4. GPO Explicit Block Verification

To prove that Group Policy overrides local application-created firewall rules, the GPO rule was reversed to explicitly **Block** inbound traffic on TCP port 21 and refreshed on the host. Re-testing from `10.1.2.4` confirmed the block took effect immediately:

```powershell
Test-NetConnection 10.1.2.12 -p 21
# WARNING: TCP connect to (10.1.2.12 : 21) failed
# TcpTestSucceeded : False
```

![PowerShell Test-NetConnection confirming GPO blocked inbound TCP port 21](images/06-firewall-gpo-block-port21.png)

---

## Key Takeaways

* Combining SCAP automated scanning with targeted Group Policy baselines provides measurable, repeatable OS hardening.
* Managing Windows Defender Firewall through Active Directory GPOs ensures centralized enforcement that cannot be silently overridden by local software installers.
