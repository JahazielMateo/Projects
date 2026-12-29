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

## Verified Lab Evidence

> **Privacy Note:** Keep this repository **Private** or blur/crop lab passphrases, raw hashes, and cleartext lab credentials in the screenshots below before switching to Public (see `../SECURITY_SANITIZATION_CHECKLIST.md`).

### Figure 1: NDG Lab 02: Social Engineering Toolkit (SET) credential harvester test capture
![NDG Lab 02: Social Engineering Toolkit (SET) credential harvester test capture](./images/01-set-credential-harvester.png)

### Figure 2: NISGTC Lab 10: Aircrack-ng cracking WEP encryption key from captured IVs (100% decryption)
![NISGTC Lab 10: Aircrack-ng cracking WEP encryption key from captured IVs (100% decryption)](./images/02-wep-key-cracked-aircrack.png)

### Figure 3: NISGTC Lab 10: Wireshark inspecting decrypted POP3 traffic from lab10wep-dec.cap
![NISGTC Lab 10: Wireshark inspecting decrypted POP3 traffic from lab10wep-dec.cap](./images/03-wep-decrypted-pop3-wireshark.png)

### Figure 4: NISGTC Lab 10: Aircrack-ng offline dictionary attack recovering WPA pre-shared key
![NISGTC Lab 10: Aircrack-ng offline dictionary attack recovering WPA pre-shared key](./images/04-wpa-key-cracked-aircrack.png)

### Figure 5: NISGTC Lab 10: Wireshark inspecting decrypted POP3 traffic from lab10wpa-dec.cap
![NISGTC Lab 10: Wireshark inspecting decrypted POP3 traffic from lab10wpa-dec.cap](./images/05-wpa-decrypted-pop3-wireshark.png)

### Figure 6: NISGTC Lab 9: Metasploit ms09_002_memory_corruption hosting simulated phishing URL
![NISGTC Lab 9: Metasploit ms09_002_memory_corruption hosting simulated phishing URL](./images/06-spear-phishing-ms09-002-listener.png)

### Figure 7: NISGTC Lab 9: Simulated IRS refund spear-phishing email viewed in Outlook Express
![NISGTC Lab 9: Simulated IRS refund spear-phishing email viewed in Outlook Express](./images/07-spear-phishing-email-client.png)

### Figure 8: NISGTC Lab 9: Meterpreter session migration, getuid, and getsystem privilege escalation
![NISGTC Lab 9: Meterpreter session migration, getuid, and getsystem privilege escalation](./images/08-spear-phishing-meterpreter-getsystem.png)

### Figure 9: NISGTC Lab 11: Simulated XYZ Company Login portal configured for remote attack lab
![NISGTC Lab 11: Simulated XYZ Company Login portal configured for remote attack lab](./images/09-remote-exploit-xyz-login-portal.jpg)

### Figure 10: NISGTC Lab 11: Simulated SQL TEST phishing email linking to internal lab web server
![NISGTC Lab 11: Simulated SQL TEST phishing email linking to internal lab web server](./images/10-remote-exploit-phishing-link.png)

### Figure 11: NISGTC Lab 11: Meterpreter session interaction dropping to Windows XP command shell
![NISGTC Lab 11: Meterpreter session interaction dropping to Windows XP command shell](./images/11-remote-exploit-meterpreter-shell.png)

### Figure 12: NISGTC Lab 11: Windows netstat output confirming established Meterpreter reverse TCP connections
![NISGTC Lab 11: Windows netstat output confirming established Meterpreter reverse TCP connections](./images/12-remote-exploit-netstat-connections.png)
