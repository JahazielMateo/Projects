# Projects

**Author:** Jahaziel Manuel Mateo Perez  
**LinkedIn:** [linkedin.com/in/mateojaha](https://www.linkedin.com/in/mateojaha)

A multi-subject portfolio of hands-on technical projects, lab guides, and writeups. Each topic lives in its own folder with documentation, configurations, and supporting lab evidence as the portfolio grows.

## Project Categories

| Category | Description | Core Technologies & Frameworks | Status |
| :--- | :--- | :--- | :--- |
| **[Endpoint Protection](./endpoint-protection/)** | Five-part Windows enterprise security series covering DISA STIG hardening, GPO host firewall control, Trellix ePO/ENS deployment, Active Directory sync, behavioral Exploit Prevention Expert Rules, and Data Loss Prevention (DLP). | Trellix ePO 5.10, Trellix ENS 10.7, Trellix DLP 11.14, DISA STIG / SCAP, Active Directory, GPO, PowerShell | Complete |
| **[Social Engineering & Phishing Simulation](./social-engineering/)** | **1st Place - Golden Phish Award (December 2026).** Authorized, lab-only social engineering and GoPhish awareness simulation featuring phishing triage analysis, fictional OSINT persona engineering, targeted lures, landing pages, telemetry analysis, and layered defensive mitigations. | GoPhish, Thunderbird, Kali Linux, HTML/CSS Lures, MITRE ATT&CK (`T1566`, `T1056`), Email Security (SPF/DKIM/DMARC) | Complete |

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
`-- social-engineering/
    |-- README.md
    |-- 01-phishing-email-analysis/
    |-- 02-target-personas-and-osint-mapping/
    |-- 03-gophish-campaign-and-tactics/
    `-- 04-results-human-factors-mitigations/
```

## Ethical Use & Lab Scope Disclaimer

All security testing, simulated phishing campaigns, malware test artifacts (EICAR), and defensive validations documented in this repository were conducted strictly inside isolated, instructor-approved academic lab environments using fictional accounts, fictional domains, and demonstration-only data. No real individuals, live credentials, or production systems were targeted.
