# Ethical Hacking and Penetration Testing Portfolio

> **Controlled Environment Disclaimer:** All offensive security techniques, vulnerability assessments, password-auditing exercises, wireless audits, and penetration tests documented in this repository were performed strictly inside authorized, isolated academic laboratory environments (`NBCC Academic Compute Center`, `NDG_EH_Pod16`, `NISGTC_EH_Pod16`, and dedicated air-gapped virtual machines) as part of **SECS 1082: Ethical Hacking** at **New Brunswick Community College (NBCC), Saint John**. All lab passwords, hashes, and scoreboard flags have been sanitized for responsible portfolio publishing. No unauthorized systems were tested.

**Author:** Jahaziel Mateo  
**Credentials:** CompTIA Security+ (SY0-701) | CompTIA Network+ | (ISC)2 Certified in Cybersecurity (CC) | Microsoft SC-900 | Microsoft AZ-900 | Cisco Networking Fundamentals  
**Program:** Postgraduate Diploma in Information Technology: Cybersecurity, NBCC Saint John  
**Links:** [LinkedIn](https://www.linkedin.com/in/mateojaha) | [GitHub](https://github.com/mateojaha)

---

## Executive Index

This folder sits alongside [`../endpoint-protection/`](../endpoint-protection/) inside my central `projects` repository, pairing enterprise defensive engineering with hands-on offensive security validation across nine modular writeups and a full grey-box capstone engagement.

| Module | Topic & Lab Reference | Key Tools & Frameworks | Verified Result | MITRE ATT&CK Alignment |
| :--- | :--- | :--- | :--- | :--- |
| [01-cryptography-and-gpg](./01-cryptography-and-gpg/) | Lab 01: Hashing, FIM, Bash Automation, and GnuPG Asymmetric Encryption | `md5sum`, `sha512sum`, Bash, GnuPG (`gpg`), John the Ripper | 97% (113/116) | T1552.004, T1110.002 |
| [02-reconnaissance-and-osint](./02-reconnaissance-and-osint/) | Lab 02 & Assignments 4, 11: OSINT, Nmap, Wireshark, and Netcat | Nmap, Amap, Recon-ng, Netcraft, Maltego, SuperScan 4.1, Wireshark, Netcat | 100% (13/13) | TA0043, T1590, T1046, T1040 |
| [03-steganography-and-rainbow-tables](./03-steganography-and-rainbow-tables/) | Assignment 3: Audio Steganography (LSB) and Custom Rainbow Tables | DeepSound 2.3, RainbowCrack 1.4 (`rtgen`, `rtsort`, `rcrack`), Ophcrack | Completed | T1027.003, T1110.002 |
| [04-password-cracking-and-windows-auth](./04-password-cracking-and-windows-auth/) | Lab 03 & Assignment 6: Windows Auth, LM/NTLM Auditing, and Custom Wordlists | Cain & Abel, John the Ripper, Hashcat, `enum4linux`, CeWL, xHydra, `net` | 100% (13/13) | T1003.002, T1110.001, T1110.002, T1087 |
| [05-web-app-pentesting-and-sqli](./05-web-app-pentesting-and-sqli/) | Lab 04 & Assignment 7: SQL Injection, Web Scanners, BeEF, and OpenVAS | SQL Injection, Nikto, OWASP ZAP, BeEF, OpenVAS, Hacksplaining | 100% (11/11) | T1190, T1189, T1595.002 |
| [06-metasploit-c2-and-av-evasion](./06-metasploit-c2-and-av-evasion/) | Lab 05 & Assignments 5, 11: Metasploit, Scapy, AV Evasion, and Malware Mechanics | Metasploit (`msfconsole`), Scapy, Veil, Poison Ivy / SHARK (Lab), VBScript SAPI | 100% (7/7) | T1204, T1027, T1095, T1059.005 |
| [07-social-engineering-and-wireless](./07-social-engineering-and-wireless/) | Lab 06: Social Engineering, Spear Phishing, and Wireless Auditing | SET, Aircrack-ng Suite, Metasploit | 100% (12/12) | T1566, T1040, T1110 |
| [08-pass-the-hash-and-mimikatz](./08-pass-the-hash-and-mimikatz/) | Lab 07: `MS08-067`, SAM Dumping, Pass-the-Hash, and Mimikatz | Metasploit (`ms08_067_netapi`, `psexec`), Mimikatz / Kiwi | 100% (9/9) | T1210, T1003.001, T1003.002, T1550.002 |
| [09-capstone-hackmeplease-pentest](./09-capstone-hackmeplease-pentest/) | Capstone: HackMePlease Inc. Grey-Box Penetration Test & Executive Report | Nmap, Metasploit, Hydra, John the Ripper, Mimikatz, Aircrack-ng | Full Engagement (4 Hosts + 2 Wi-Fi) | TA0043 through TA0010 |

---

## Technical Project Scope

This portfolio tracks the full ethical hacking and penetration testing lifecycle from initial planning and passive reconnaissance through exploitation, post-exploitation credential auditing, wireless security testing, and executive-level reporting:

1. **Cryptographic Integrity and Applied Encryption:** Hashing determinism, avalanche effect, file integrity monitoring (FIM), key management, revocation workflows, and passphrase hygiene.
2. **Reconnaissance, Enumeration, and Traffic Analysis:** Passive OSINT aggregation, active TCP/IP stack fingerprinting, firewall evasion timing, packet crafting, and protocol stream inspection.
3. **Authentication Auditing and Credential Attacks:** Offline cryptanalysis with custom rainbow tables (`rtgen`), wordlist mutation, LM/NTLM structural weaknesses, salted Linux hashes, and Pass-the-Hash lateral movement.
4. **Web Application and Infrastructure Vulnerability Assessment:** Automated vulnerability scanning (OpenVAS, Nikto, OWASP ZAP), SQL injection exploitation and parameterized query defense, and client-side browser risk analysis.
5. **Command, Control, Wireless Security, and Reporting:** Controlled analysis of C2/payload mechanics, WEP/WPA2 weaknesses, Rules of Engagement (ROE) enforcement, and executive risk translation.

---

## Lab Environment Summary

All practical exercises executed inside segmented academic virtualization pods hosted on the NBCC Academic Compute Center with no unauthorized external scanning:

| Lab Environment / Pod | Primary Virtual Machines & Role | Network Context |
| :--- | :--- | :--- |
| **Core Coursework Hosts (Pod 16)** | `VSJ_SECS1082_CYSTU216-Kali01` (Attacker), `VSJ_SECS1082_CYSTU216-Win11A` (Windows 11 Analysis / RainbowCrack / IIS FTP Target) | Isolated lab VLAN (`172.16.16.x`, `173.58.10.x`) |
| **NDG Ethical Hacking Pod (`NDG_EH_Pod16`)** | `Kali_Linux_EH_NDG_Pod16`, `OpenSUSE_EH_NDG_Pod16`, `OWASP-BWA_EH_NDG_Pod16`, `pfSense_EH_NDG_Pod16`, `Security_Onion_EH_NDG_Pod16` | Segmented internal lab subnet (`192.168.0.x`, `192.168.68.x`) |
| **NISGTC Ethical Hacking Pod (`NISGTC_EH_Pod16`)** | `BackTrack5_External/Internal`, `Linux_Sniffer`, `Windows7_External`, `Windows_2003_Server_Firewall/SQL`, `Windows_2008_Server`, `Windows_XP_Pro_Internal` | Isolated pod subnet (`192.168.1.x`) |
| **HackMePlease Capstone Range** | `METAVERSE01` (`.10`, XP SP3), `BLUEORIGIN01` (`.20`, Win 7), `alphabet01` (`.30`, Linux 5.1), `spacex01` (`.40`, CentOS 8), 2 Lab APs (WEP/WPA2) | Air-gapped grey-box subnet (`173.58.10.0/24` scope) |

---

## Core Skill Demonstrations

- **Offensive Security and Red Team Foundations:** Nmap stack fingerprinting, Recon-ng OSINT, Metasploit auxiliary and exploitation workflows, Hydra password spraying, Pass-the-Hash, and SUID privilege escalation discovery.
- **Defensive Countermeasures and Hardening:** Enabling `NoLMHash` to disable legacy LM hashing, disabling SMBv1, enforcing LAPS and parameterized SQL queries, deploying WPA3 with PMF (802.11w), file integrity monitoring, and retiring end-of-life operating systems.
- **Analytical Documentation and Reporting:** Mapping technical findings to MITRE ATT&CK, enforcing Rules of Engagement (including CVE disclosure date cutoffs and single-use exploit logs), and translating risk into executive business language.

---

## Reference Material

- Coursework assignments and practical projects aligned with Dr. Chuck Easttom's cybersecurity/ethical hacking curriculum, NDG Ethical Hacking labs, and NISGTC Security Series labs.
- MITRE ATT&CK Framework (`attack.mitre.org`) and SANS Penetration Testing Lifecycle Blueprint.

---

## Repository Navigation

Each module folder contains:
- `README.md`: Complete structured writeup (objective, environment, methodology, sanitized findings, defensive recommendations, MITRE ATT&CK mapping).
- `images/`: Extracted lab screenshots embedded directly into each module's `README.md` (43 screenshots extracted across Modules 02, 03, 04, 05, 06, and 09; Modules 01, 07, and 08 include checklists ready for your Drive lab PDF captures).

```text
ethical-hacking/
├── .gitignore
├── README.md
├── SECURITY_SANITIZATION_CHECKLIST.md
├── 01-cryptography-and-gpg/
├── 02-reconnaissance-and-osint/
├── 03-steganography-and-rainbow-tables/
├── 04-password-cracking-and-windows-auth/
├── 05-web-app-pentesting-and-sqli/
├── 06-metasploit-c2-and-av-evasion/
├── 07-social-engineering-and-wireless/
├── 08-pass-the-hash-and-mimikatz/
└── 09-capstone-hackmeplease-pentest/
```
