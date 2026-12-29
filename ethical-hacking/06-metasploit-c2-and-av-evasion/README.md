# Module 06: Metasploit, Packet Crafting, AV Evasion, and Malware Mechanics

> **Controlled Environment Notice:** Combines **Lab 05: Metasploit, C2, and AntiVirus Evasion** (**100% / 7 of 7**), **Assignment 5** (harmless VBScript and GUI payload mechanics), and **Assignment 11 Project 1** (Metasploit auxiliary FTP/TCP recon). Executed solely inside isolated lab VMs with zero external distribution.

## Lab Objective

Explore service discovery in Metasploit (`db_status`, workspaces, auxiliary scanners), custom Layer 3/4 packet crafting with Scapy, signature-based AV evasion concepts with the Veil Framework, command-and-control (C2) behavior in isolated lab RAT exercises, and how simple wrapper builders construct harmless executable payloads.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Attack / Analysis VMs** | `VSJ_SECS1082_CYSTU216-Kali01`, `Kali_Linux_EH_NDG_Pod16`, `VSJ_SECS1082_CYSTU216-Win11A`, `Windows_XP_Pro_Internal_NISGTC_EH_Pod16` |
| **IIS FTP Lab Target** | `172.16.16.11` (Windows 11 VM with IIS FTP configured, lab user `ftp_lab`) |
| **Tools Used** | Metasploit Framework (`msfconsole`, PostgreSQL DB), Scapy, Veil Framework, Poison Ivy / SHARK (isolated lab analysis), VBScript (`SAPI.SpVoice`), BlackHost Virus Maker (harmless demo) |

## Methodology and Execution

### 1. Metasploit Workspaces and Auxiliary Scanning (Lab 05 & Assignment 11)
- Verified PostgreSQL database integration (`db_status`) and initialized a dedicated workspace (`Project1_Windows11`).
- Executed TCP scanning (`auxiliary/scanner/portscan/tcp`) against `172.16.16.11`, identifying open ports `21, 80, 135, 139, 445, 5040, 7680`.
- Enumerated FTP via `auxiliary/scanner/ftp/ftp_version` (`220 Microsoft FTP Service`), checked anonymous access (`auxiliary/scanner/ftp/anonymous`), and validated credentials with `auxiliary/scanner/ftp/ftp_login` (password sanitized as `<REDACTED_PASSWORD>`).
- Configured foundational exploit and payload pairings in NDG Lab 03 (`exploit` + `payload` `show options` verification).

### 2. Packet Crafting and AV Evasion Concepts (Lab 05)
- **Scapy (`NDG Lab 10`):** Built and transmitted custom-crafted packets to understand raw header manipulation beyond standard client utilities.
- **Veil Framework (`NDG Lab 20`):** Explored payload encoding/wrapping concepts to demonstrate why signature-only antivirus fails against lightly obfuscated loaders.

### 3. Controlled C2 / RAT and Payload Wrapper Mechanics (Lab 05 & Assignment 5)
- **Isolated Lab RAT Analysis (`NISGTC Labs 4 & 5`):** Documented command-and-control architecture, beacon/listener setup, and host indicators for Poison Ivy and SHARK inside air-gapped virtual machines.
- **VBScript Speech API Test (`Assignment 5, Project 1`):** Authored a harmless `Talk.vbs` using `CreateObject("SAPI.SpVoice")` on Windows XP, diagnosing runtime error `0x8004503A` caused by missing virtual audio hardware in the hypervisor image.
- **Harmless GUI Payload Wrapper (`Assignment 5, Project 2`):** Used BlackHost Virus Maker strictly inside `Win11A` to package a harmless pop-up alert and Notepad launcher (`Hack.exe`, custom icon), illustrating how low-skill threat actors wrap VBScript/batch commands without writing raw code.

## Defensive Takeaways and Remediation

- **Move Beyond Static Signatures:** Pair AV with behavioral EDR/Exploit Prevention rules (e.g., blocking script engines or masqueraded binaries from dropping/executing payloads, as practiced in `../endpoint-protection/`).
- **Disable Plaintext FTP and Unused Services:** Replace Windows IIS FTP with SFTP/FTPS, restrict Windows script hosts (`wscript.exe`/`cscript.exe`) via AppLocker or WDAC where unnecessary, and monitor anomalous outbound C2 traffic.

## MITRE ATT&CK Mapping

- **T1059.005** (Command and Scripting Interpreter: Visual Basic)
- **T1027** (Obfuscated Files or Information)
- **T1095** (Non-Application Layer Protocol)
- **T1204** (User Execution)
- **T1046** (Network Service Discovery)

## Screenshot Checklist

Place sanitized captures inside `./images/`:
- `01-msf-auxiliary-ftp.png`: `portscan/tcp`, `ftp_version`, `ftp_login` (redact lab password)
- `02-scapy-crafted-packets.png`: Scapy packet crafting capture
- `03-veil-evasion.png`: Veil Framework lab generation step
- `04-rat-lab-analysis.png`: Isolated Poison Ivy / SHARK lab captures
- `05-vbscript-sapi-error.png`: `Talk.vbs` and `0x8004503A` VM audio hardware finding
- `06-harmless-gui-demo.png`: Isolated `Win11A` fake popup / Notepad launcher proof
