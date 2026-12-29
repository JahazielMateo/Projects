# Module 04: Windows Authentication, Password Cracking, and Enumeration

> **Controlled Environment Notice:** Combines **Lab 03: Attacking Windows and Passwords** (**100% / 13 of 13**) and **Assignment 6** (Cain & Abel offline LM/NTLM auditing + Windows network enumeration). Performed exclusively inside `NISGTC_EH_Pod16` and `NDG_EH_Pod16`. All cracked passwords and hashes are sanitized.

## Lab Objective

Evaluate Windows and Linux authentication weaknesses across multiple attack workflows: legacy `SYSTEM`-level privilege abuse, LM vs. NTLM hashing flaws in Cain & Abel, salted Linux `/etc/shadow` cracking with John the Ripper and Hashcat, targeted wordlist generation with `cewl`, SMB enumeration with `enum4linux` and native Windows `net` commands, and online login testing with xHydra.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Lab VMs** | `Windows_XP_Pro_Internal_NISGTC_EH_Pod16`, `Windows_2008_Server_EH_NISGTC_Pod16`, `Kali_Linux_EH_NDG_Pod16` |
| **Target Subnets** | `192.168.1.x` (`WINFILE`, `WINXP`) and `192.168.68.12` (NDG lab target) |
| **Tools Used** | Cain & Abel, John the Ripper, Hashcat, `enum4linux`, CeWL, xHydra, Windows CLI (`net user`, `net view`, `net session`, `net share`) |

## Methodology and Execution

### 1. Windows Legacy Authentication and `SYSTEM` Account Lab (Lab 03 & Assignment 6)
- **Using the `SYSTEM` Account:** Explored Windows authentication internals and privilege boundaries demonstrating how local `SYSTEM` processes can access protected SAM hives.
- **Cain & Abel LM/NTLM Auditing (Assignment 6):** Imported SAM hashes from `Windows_XP_Pro_Internal_NISGTC_EH_Pod16` into Cain & Abel. Confirmed how LanManager (LM) strips case sensitivity and splits passwords shorter than 15 characters into 7-byte halves, enabling immediate recovery of short passwords and blank-password accounts (`Guest`, `victim`), while documenting `<REDACTED_PASSWORD>` values safely.
- **Windows Native Network Enumeration (Assignment 6):** Queried accounts, adjacent servers, active sessions, and administrative shares across `WINFILE` and `WINXP`:
  - `net user`: Enumerated local user accounts.
  - `net view`: Discovered active network servers (`\FW`, `\WINFILE`, `\WINXP`).
  - `net session`: Identified active inbound client sessions (`\192.168.1.200`, open handle count, idle time).
  - `net share`: Mapped default administrative shares (`C$`, `ADMIN$`, `IPC$`) and custom shares (`share`).

### 2. Linux Salted Hash Cracking (John the Ripper & Hashcat)
- **NISGTC Lab 8 (John the Ripper):** Analyzed salted Linux password hashes (verifying unique salt and hash segments per account, e.g., user `hax0r`) and ran offline dictionary/rule recovery.
- **NDG Lab 05 (John the Ripper & Hashcat):** Cracked lab password files using `john --show hashes2.txt` and executed SHA-512 crypt (`-m 1800`) dictionary attacks via Hashcat:
  ```bash
  hashcat -m 1800 -a 0 hashes3.txt /usr/share/john/password.lst
  ```

### 3. SMB Enumeration, Custom Wordlists, and Online Testing (NDG Lab 08)
- Enumerated usernames from `192.168.68.12` using `enum4linux -U 192.168.68.12`.
- Scraped target web terminology into a bespoke dictionary with `cewl 192.168.68.12 -m 5 -w wordlist`.
- Loaded discovered usernames and the custom CeWL wordlist into **xHydra** to demonstrate how organization-specific terms accelerate credential guessing when rate limiting is absent.

## Defensive Takeaways and Remediation

- **Disable LM Hash Storage & Null Sessions:** Enable `NoLMHash` via Group Policy, require NTLMv2, and block anonymous SAM/share enumeration (aligning with DISA STIG `V-254467`).
- **Protect Against Custom Wordlists & Spraying:** Ban company-related vocabulary in passwords, enforce MFA, and implement account lockout or progressive tarpitting (`fail2ban`, AD lockout policies).
- **Restrict Administrative Shares and Audit Local Accounts:** Disable unused default accounts (`Guest`, legacy support accounts) and restrict SMB (`445/tcp`) workstation-to-workstation traffic.

## MITRE ATT&CK Mapping

- **T1003.002** (OS Credential Dumping: Security Account Manager)
- **T1003.008** (OS Credential Dumping: `/etc/passwd` and `/etc/shadow`)
- **T1087** (Account Discovery)
- **T1135** (Network Share Discovery)
- **T1110.001 / T1110.002** (Password Guessing / Password Cracking)

## Verified Lab Evidence

### Figure 1: Cain & Abel LM and NTLM hash auditing on Windows_XP_Pro_Internal_NISGTC_EH_Pod16
![Cain & Abel LM and NTLM hash auditing on Windows_XP_Pro_Internal_NISGTC_EH_Pod16](./images/01-cain-abel-lm-ntlm.png)

### Figure 2: Windows net user and net view enumeration on WINFILE
![Windows net user and net view enumeration on WINFILE](./images/02-windows-net-user-view.png)

### Figure 3: Windows net session listing inbound SMB session on WINXP
![Windows net session listing inbound SMB session on WINXP](./images/03-windows-net-session.png)

### Figure 4: Windows net session details and net share administrative share listing
![Windows net session details and net share administrative share listing](./images/04-windows-net-session-share.png)
