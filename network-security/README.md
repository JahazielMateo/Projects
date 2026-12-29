# Projects

**Author:** Jahaziel Manuel Mateo Perez  
**LinkedIn:** [linkedin.com/in/mateojaha](https://www.linkedin.com/in/mateojaha)

A multi-subject portfolio of hands-on technical projects, lab guides, and writeups. Each topic lives in its own folder with documentation, configurations, and supporting lab evidence as the portfolio grows.

## Project Categories

| Category | Description | Core Technologies & Tools | Status |
| :--- | :--- | :--- | :--- |
| **[Endpoint Protection](./endpoint-protection/)** | Five-part Windows enterprise security series covering DISA STIG hardening, GPO host firewall control, Trellix ePO/ENS deployment, Active Directory sync, behavioral Exploit Prevention Expert Rules, and Data Loss Prevention (DLP). | VMware Workstation, Trellix ePO 5.10, Trellix ENS 10.7, Trellix DLP 11.14, DISA STIG / SCAP, Active Directory, GPO, PowerShell | Complete |
| **[Social Engineering & Phishing Simulation](./social-engineering/)** | **1st Place - Golden Phish Award (December 2026).** Authorized, lab-only social engineering and phishing awareness simulation built on VMware Workstation using GoPhish and an isolated lab mail server (SMTP), covering phishing triage, fictional OSINT personas, targeted lures, landing pages, telemetry analysis, and layered mitigations. | VMware Workstation, GoPhish, Lab Mail Server (SMTP), Kali Linux, Thunderbird, HTML/CSS, MITRE ATT&CK (`T1566`, `T1056`) | Complete |
| **[Network Security](./network-security/)** | Four-part network defense and analysis track covering Wireshark packet forensics, authorized WEP and WPA/WPA2-PSK wireless security auditing, high-availability pfSense enterprise firewall architecture with CARP, and segmented IT/OT/CONTROL firewall enforcement. | Wireshark, Kali Linux, VMware Workstation, ALFA USB Adapter, Aircrack-ng Suite, Xen (XCP-NG), pfSense 2.9, CARP, tcpdump | Complete |

## Repository Structure

```text
projects/
|-- README.md
|-- .gitignore
|-- endpoint-protection/
|   |-- README.md
|   |-- 01-system-hardening-stig-gpo-firewall/
|   |-- 02-trellix-epo-deployment-self-protection/
|   |-- 03-ad-integration-ens-scanning/
|   |-- 04-access-protection-exploit-prevention/
|   `-- 05-trellix-dlp-exfiltration-prevention/
|-- social-engineering/
|   |-- README.md
|   |-- 01-phishing-email-analysis/
|   |-- 02-target-personas-and-osint-mapping/
|   |-- 03-gophish-campaign-and-tactics/
|   `-- 04-results-human-factors-mitigations/
`-- network-security/
    |-- README.md
    |-- 01-wireshark-packet-analysis-and-forensics/
    |-- 02-wireless-security-wep-wpa2-auditing/
    |-- 03-pfsense-enterprise-firewall-architecture/
    `-- 04-pfsense-segmented-ot-control-practical/
```

## Ethical Use & Lab Scope Disclaimer

All packet captures, wireless security audits, firewall deployments, simulated phishing campaigns, and defensive validations documented in this repository were conducted strictly inside isolated, instructor-approved academic lab environments using dedicated lab hardware, fictional networks, and test accounts. No unauthorized systems, public networks, or real user data were targeted.
