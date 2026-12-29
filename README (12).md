# Module 07: Social Engineering, Spear Phishing, and Wireless Auditing

> **Controlled Environment Notice:** Completed for **Lab 06: Social Engineering and Wireless Attacks** (**100% / 12 of 12**) exclusively inside isolated `NDG_EH_Pod16` and `NISGTC_EH_Pod16` laboratory environments.

## Lab Objective

Assess human-factor and wireless link-layer risks: demonstrate credential harvesting and spear-phishing mechanics with the Social Engineering Toolkit (SET), audit WEP and WPA encryption weaknesses using offline capture/cracking techniques, and execute remote exploitation validation in Metasploit.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Lab Pods** | `NDG_EH_Pod16` and `NISGTC_EH_Pod16` |
| **Tools Used** | Social Engineering Toolkit (SET), Aircrack-ng suite (`airmon-ng`, `airodump-ng`, `aireplay-ng`, `aircrack-ng`), Metasploit Framework |

## Methodology and Execution

### 1. Social Engineering Toolkit & Spear Phishing (`NDG Lab 02` & `NISGTC Lab 9`)
- Configured controlled social engineering simulations using SET inside the isolated NDG subnet to observe credential harvesting and malicious link workflows from an attacker's perspective.
- Executed `NISGTC Lab 9: Using Spear Phishing to Target an Organization`, tracing how targeted pretexting bypasses perimeter technical controls when mail filtering and user awareness are weak.

### 2. Breaking WEP and WPA Wireless Encryption (`NISGTC Lab 10`)
- Captured initialization vectors (IVs) and four-way authentication handshakes inside the simulated wireless lab environment.
- Demonstrated how weak WEP cryptographic design enables rapid key recovery, and how WPA/WPA2 pre-shared keys become exposed to offline dictionary attacks once a handshake is captured.

### 3. Remote Exploitation Validation (`NISGTC Lab 11`)
- Combined reconnaissance findings with Metasploit remote exploit delivery inside the isolated `NISGTC_EH_Pod16` target network, verifying session establishment and post-exploit checks.

## Defensive Takeaways and Remediation

- **Human-Layer Defenses:** Deploy phishing-resistant MFA (FIDO2/WebAuthn), DMARC/DKIM/SPF email authentication, attachment sandboxing, and regular security awareness simulations.
- **Modern Wireless Standards:** Retire WEP and legacy WPA immediately; enforce WPA3-SAE (or WPA2/WPA3-Enterprise with 802.1X), enable Protected Management Frames (802.11w/PMF), and require long random passphrases.

## MITRE ATT&CK Mapping

- **T1566.001 / T1566.002** (Phishing: Spearphishing Attachment / Link)
- **T1040** (Network Sniffing)
- **T1110.002** (Brute Force: Password Cracking)
- **T1210** (Exploitation of Remote Services)

## Screenshot Checklist

Place sanitized captures inside `./images/`:
- `01-set-attack-test.png`: SET simulation capture (`NDG Lab 02`)
- `02-wep-wpa-aircrack.png`: WEP/WPA auditing captures (`NISGTC Lab 10`)
- `03-spear-phishing-lab.png`: Spear phishing simulation captures (`NISGTC Lab 9`)
- `04-msf-remote-lab.png`: Metasploit remote lab captures (`NISGTC Lab 11`)
