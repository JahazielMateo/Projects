# Endpoint Protection & Enterprise Security Engineering

This folder contains five hands-on defensive security writeups documenting the end-to-end hardening, centralized management, behavioral threat prevention, and data loss prevention of a simulated Windows enterprise environment (`CYBER.lab`).

## Writeup Index

| # | Writeup | Focus Area | Key Controls & Outcomes |
| :---: | :--- | :--- | :--- |
| **01** | **[Windows Server Hardening: DISA STIG & GPO Firewall](./01-system-hardening-stig-gpo-firewall/)** | Baseline Hardening & Host Firewall | SCAP Compliance Checker baseline (45.7% to 46.77%), STIG Viewer remediation (`V-254381`, `V-254467`), centralized GPO Windows Defender Firewall enforcement on TCP port 21. |
| **02** | **[Trellix ePO Deployment & Client Self-Protection](./02-trellix-epo-deployment-self-protection/)** | Enterprise Management & Anti-Tampering | Single-server ePO 5.10 SP1 Update 7 + SQL Server 2019 Express installation, Trellix Agent 5.8 deployment, ENS 10.7 Common Policy with uninstall password and process self-protection. |
| **03** | **[Active Directory Integration & ENS Threat Scanning](./03-ad-integration-ens-scanning/)** | Directory Sync & Malware Detection | Automated AD OU sync (`CYBER.lab`), GPO remote-management prep, On-Access Scan hardening (GTI High, AMSI, custom alert), EICAR exclusion testing, Exchange exclusions, KB74059 scheduled On-Demand scans, and Event ID `1203` telemetry. |
| **04** | **[ENS Access Protection & Behavioral Exploit Prevention](./04-access-protection-exploit-prevention/)** | Application Lockdown & Zero-Day Defense | Custom Access Protection rule blocking Calculator processes, Exploit Prevention (Rule ID `6070` Hidden PowerShell), and two custom Expert Rules targeting Office Macro Droppers (`T1566.001`) and Certutil LOLBAS abuse (`T1105`). |
| **05** | **[Trellix Data Loss Prevention (DLP) & USB Exfiltration Controls](./05-trellix-dlp-exfiltration-prevention/)** | Data Protection & Incident Monitoring | Hidden SMB evidence share (`evidence$`), RBAC permission sets, DLP Endpoint 11.14 deployment, SIN keyword USB blocking, and a custom multi-layered Location Content Fingerprinting + IT Dictionary rule protecting `\\10.1.4.6\IT_Share`. |

## Lab Environment Summary

* **Domain:** `CYBER.lab`
* **Management Server:** `cys-epo-16` (`10.1.4.6`) running Trellix ePolicy Orchestrator 5.10 SP1 Update 7 with MS SQL Server 2019 Express
* **Target Endpoints:**
  * `WSRV-STIG-16` (`10.1.2.12`) - Windows Server 2022 Standard (STIG hardening and GPO firewall host)
  * `W10A-16` (`10.1.1.25`) - Windows 10 Enterprise managed workstation (Trellix Agent `5.8.6.185`, ENS `10.7.20`, DLP Endpoint `11.14.1.3962`)
* **Frameworks & Standards Referenced:** DISA STIG (Windows Server 2022 Release 5), MITRE ATT&CK (`T1562.001`, `T1566.001`, `T1105`, `T1059.001`), Trellix Knowledge Base (`KB66909`, `KB74059`, `KB85494`, `KB87752`)

## Core Skills Demonstrated

* **Configuration & Compliance Hardening:** DISA STIG assessment, SCAP scanning, Group Policy Object (GPO) security baselines, registry hardening
* **Enterprise Endpoint Management:** Trellix ePO architecture, SQL database tuning, Active Directory LDAP synchronization, agent wake-up and policy revision auditing
* **Threat & Exploit Prevention:** On-Access and On-Demand scan engineering, process risk profiling, Access Protection subrules, behavioral Exploit Prevention Expert Rules
* **Data Loss Prevention (DLP):** Custom dictionaries, Location Content Fingerprinting on UNC shares, Removable Storage Protection, and ePO Incident Manager evidence triage
