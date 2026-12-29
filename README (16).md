# Module 09 (Capstone): HackMePlease Inc. Grey-Box Penetration Test

> **Controlled Environment Notice:** Final team capstone project completed in December 2026 for **SECS 1082A: Ethical Hacking** at **NBCC Saint John** by **CTRL ALT Defeat (Red Team, Group 1, 4-member team)**. All testing occurred inside an air-gapped grey-box lab range (`173.58.10.0/24`) with zero internet connectivity. All recovered credentials, hashes, and scoreboard flag strings are sanitized (`<REDACTED_*>`) for portfolio publication.

## Executive Summary

Our four-member Red Team executed a full grey-box penetration test against **HackMePlease Inc.** covering four internal hosts (`173.58.10.10`, `.20`, `.30`, `.40`) and two corporate wireless networks (`HackMePlease` WEP and `HackMeTooPlease` WPA2). Operating under strict Rules of Engagement (no DoS, 2011 CVE disclosure cutoff, single-use exploit limit, explicit ban on EternalBlue/BlueKeep, read-only file integrity), our team achieved **full administrative (`SYSTEM`/`root`) compromise across all four hosts and compromised both wireless networks**.

Key finding: Newer systems did not fall to unpatched post-2011 remote exploits. Instead, compromise succeeded through a chain of operational hygiene gaps: end-of-life operating systems, legacy LM hashing, credential reuse and plaintext password storage, weak dictionary-based SSH passwords, insecure wireless configurations, and a **SUID-root binary disguised as a `.doc` file** on `173.58.10.40`.

---

## Scope, Rules of Engagement, and Methodology

### In-Scope Assets
| Asset | Hostname / BSSID | OS / Type | Final Result |
| :--- | :--- | :--- | :--- |
| `173.58.10.10` | `METAVERSE01` | Windows XP SP3 | Full `SYSTEM` compromise (`MS08-067`) |
| `173.58.10.20` | `BLUEORIGIN01` | Windows 7 | Full `SYSTEM` compromise (Pass-the-Hash) |
| `173.58.10.30` | `alphabet01` | Linux 5.1 | Full `root`-equivalent compromise (SSH via plaintext creds) |
| `173.58.10.40` | `spacex01` | CentOS Linux 8 | Full `root` compromise (Hydra SSH + SUID-root binary) |
| Wireless AP 1 | `HackMePlease` (`C0:56:27:1F:6C:59`) | WEP Wi-Fi | Compromised (Aircrack-ng suite) |
| Wireless AP 2 | `HackMeTooPlease` (`C0:56:27:1E:77:2A`) | WPA2 Wi-Fi (no PMF) | Compromised (deauth + handshake audit) |

### Key Rules of Engagement (ROE) Controls
- **No Denial of Service** (controlled scanning timing, no DoS modules such as `MS12-020`).
- **Strict IP Scope** (only `.10`, `.20`, `.30`, `.40`; attack platforms on `.51-55` Kali bridged, `.61-65` Windows).
- **Read-Only Integrity** (no modifying/deleting existing users, files, or configurations).
- **2011 CVE Cutoff and Banned List** (offline verification via `searchsploit` and Metasploit `info`; EternalBlue family/`MS17-010` and BlueKeep/`CVE-2019-0708` explicitly prohibited regardless of date).
- **Single-Use CVE Rule** (tracked via Exploit Log so no exploit was reused across multiple hosts).

### Methodology Alignment (Attack Lifecycle to MITRE ATT&CK)
- **Initial Recon (`TA0043`, `TA0007`):** Nmap `-sS -sV -O -p-`, safe NSE checks, Metasploit auxiliary scanners (`smb`, `ftp`, `ssh`, `mssql`), and Aircrack-ng wireless reconnaissance.
- **Initial Compromise (`TA0001`, `TA0002`):** Verified pre-2011 SMB flaw `MS08-067` (`CVE-2008-4250`).
- **Privilege Escalation & Credential Access (`TA0004`, `TA0006`):** `SYSTEM` shell, SAM `hashdump`, Mimikatz/Kiwi, John the Ripper, RainbowCrack 1.4, and Hydra spraying.
- **Lateral Movement (`TA0008`):** Pass-the-Hash (`T1550.002`) and SSH credential reuse (`T1021.004`).
- **Mission Validation (`TA0010` scoped):** Read-only verification of scoreboard flags (`Flag02.txt`, `flag03.txt`, `flag04.txt`: contents redacted).

---

## Attack Chain Breakdown (Sanitized)

### Target 1: `173.58.10.10` (`METAVERSE01` - Windows XP SP3)
- **Exposure:** Ports `22` (OpenSSH 3.7.1p1), `135`, `139`, `445` (SMBv1), `3389`. Vulnerable to `MS08-067` (`CVE-2008-4250`) and `MS17-010` (`CVE-2017-0143`).
- **ROE Filtering:** Excluded `MS17-010` per explicit ROE ban; verified and approved `MS08-067` (disclosed October 2008).
- **Compromise:** Exploited via `exploit/windows/smb/ms08_067_netapi` to achieve an in-memory `NT AUTHORITY\SYSTEM` Meterpreter session.
- **Credential Auditing:** Executed `hashdump` and Kiwi/Mimikatz, discovering 17 local accounts (`clientadm`, `Guest`, `HelpAssistant`, `SUPPORT_388945a0`, `markz`, `markzadm`, `markz1` to `markz11`). Cracked LM/NTLM passwords using John the Ripper and RainbowCrack (`<REDACTED_PASSWORDS>`). Accounts with blank LM fields (`clientadm`, `markz9`, `markz11`, `SUPPORT_388945a0`) were 15+ characters long (NTLM-only).

### Target 2: `173.58.10.20` (`BLUEORIGIN01` - Windows 7)
- **Exposure:** Ports `22` (OpenSSH 8.0), `135`, `139`, `445`, `3389`, `5357`, `49152-49157`. `MS17-010` detected during recon and excluded per ROE; `MS10-061` and `CVE-2012-1182` returned `NT_STATUS_ACCESS_DENIED`.
- **Compromise:** Authenticated via **Pass-the-Hash** using the `clientadm` NTLM hash recovered from `.10`, obtaining `SYSTEM` privileges without cracking the password.
- **Post-Compromise Discovery:** Dumped local hashes (`clientadm`, `Guest`, `jeffb`, `jeffbadm`), retrieved `Flag02.txt` (`<REDACTED_FLAG>`), and discovered plaintext credentials stored inside `C:\Users\jeffb\Documents\NotesToSelf.txt` and `C:\Software\users\users.txt` (`<REDACTED_CREDS>`).

### Target 3: `173.58.10.30` (`alphabet01` - Linux 5.1)
- **Exposure:** Firewall filtered unnecessary ports; exposed `21/tcp` (`vsftpd 3.0.3`, anonymous FTP checked in active mode; empty `/` and `/pub`) and `22/tcp` (`OpenSSH 7.8`). Both software versions post-date the 2011 cutoff.
- **Compromise:** Authenticated over SSH (`22/tcp`) using the `jeffbadm` plaintext credentials discovered on `.20`. The account held administrators-group membership with full `root`-level privileges.
- **Post-Compromise Discovery:** Enumerated 17 local accounts in `/etc/passwd`, navigated the filesystem read-only, and verified `flag03.txt` (`<REDACTED_FLAG>`).

### Target 4: `173.58.10.40` (`spacex01` - CentOS Linux 8)
- **Exposure:** Identical filtered footprint (`21/tcp` `vsftpd 3.0.3`, `22/tcp` `OpenSSH 7.8`). No eligible pre-2011 Nmap CVEs.
- **Initial Access:** Used **THC Hydra** with a custom combinator wordlist built from target-themed terms to spray SSH (`22/tcp`), recovering `larrypadm`'s predictable passphrase (`<REDACTED_PASSWORD>`). Confirmed `larrypadm` had no `sudo` permissions.
- **Privilege Escalation (Most Severe Finding):** Located an executable binary disguised with a `.doc` extension (`/home/larrypadm/Documents/Research/Alphabet/googlesearch.doc`) with **SUID-root** permissions. Running it as `larrypadm` granted an immediate `root` shell with zero credentials or CVE exploits required. Verified `flag04.txt` (`<REDACTED_FLAG>`).

### Wireless Infrastructure Audits
- **`HackMePlease` (`WEP`, `C0:56:27:1F:6C:59`):** Captured wireless frames using the Aircrack-ng suite and cracked outdated WEP encryption keys to demonstrate unauthorized network entry and traffic decryption risk.
- **`HackMeTooPlease` (`WPA2`, `C0:56:27:1E:77:2A`):** Lacked Protected Management Frames (802.11w/PMF) and used a weak pre-shared key, enabling client deauthentication, handshake capture, and offline dictionary cracking.

---

## Risk Ratings Summary

| Finding | Affected Asset(s) | Severity |
| :--- | :--- | :--- |
| Unauthorized SUID-root binary disguised as `.doc` (`googlesearch.doc`) | `173.58.10.40` | **CRITICAL** |
| End-of-life operating systems (`XP SP3` / `MS08-067`, `Win 7`, `Linux 5.1`, `CentOS 8`) | `.10`, `.20`, `.30`, `.40` | **CRITICAL** |
| Plaintext credential storage and cross-host Pass-the-Hash reuse | `.10`, `.20`, `.30` | **HIGH** |
| Weak / predictable user, admin, and Wi-Fi passwords | `.10`, `.40`, `HackMeTooPlease` | **HIGH** |
| Obsolete `WEP` wireless encryption | `HackMePlease` | **HIGH** |
| Missing PMF (802.11w) allowing deauthentication and handshake capture | `HackMeTooPlease` | **MEDIUM** |
| Unnecessary plaintext FTP (`vsftpd 3.0.3`) and anonymous login | `.30`, `.40` | **MEDIUM** |

---

## Prioritized Remediation Roadmap

1. **Immediate (Critical):** Strip SUID permissions (`chmod u-s`) and remove `googlesearch.doc`, mount `/home` with `nosuid`, deploy file integrity monitoring (AIDE), and audit all Linux servers via `find / -perm /6000`.
2. **Immediate (Critical):** Decommission end-of-life hosts (`Windows XP SP3`, `Windows 7`, `Linux 5.1`, `CentOS Linux 8`) onto actively patched operating systems, isolate legacy devices on restricted VLANs, and disable SMBv1.
3. **Immediate (High):** Delete plaintext credential files (`NotesToSelf.txt`, `users.txt`), rotate all exposed passwords, deploy **Microsoft LAPS** for unique local admin hashes, enable `NoLMHash` (disable legacy LM hash storage), disable `WDigest` cleartext caching (`UseLogonCredential = 0`), and enforce `LocalAccountTokenFilterPolicy = 0`.
4. **Short-Term (High):** Replace WEP and legacy WPA with **WPA3-SAE** (or WPA2/WPA3-Enterprise), enable **802.11w PMF**, and enforce long random wireless passphrases.
5. **Short-Term (Medium):** Harden SSH (`PasswordAuthentication no`, `PermitRootLogin no`, `AllowUsers`, `fail2ban`/`pam_faillock`), disable `vsftpd` (migrate to SFTP), enforce Principle of Least Privilege on admin groups, and remove unused accounts.

---

## My Contributions

- Co-authored the **Penetration Test Plan** (Rules of Engagement, MITRE ATT&CK lifecycle mapping, offline CVE verification process, and single-use Exploit Log).
- Executed active reconnaissance, `MS08-067` exploitation, SAM hash extraction, offline LM/NTLM recovery analysis (John the Ripper, Hashcat, RainbowCrack), and active-mode FTP auditing on `.30` and `.40`.
- Wrote the **plain-language Executive Summary**, **Conclusions and Risk Ratings**, and **prioritized Remediation tables** translating technical findings into business-level action plans.

## Verified Lab Evidence

> **Privacy Note:** Keep this repository **Private** or blur/crop lab passwords and scoreboard flags in the screenshots below before publishing publicly (see `../SECURITY_SANITIZATION_CHECKLIST.md`).

### Figure 1: Target 1 (173.58.10.10): Nmap vulnerability scan identifying MS08-067 and MS17-010
![Target 1 (173.58.10.10): Nmap vulnerability scan identifying MS08-067 and MS17-010](./images/01-target1-nmap-vuln-ms08-067.png)

### Figure 2: Target 1 (173.58.10.10): Metasploit MS08-067 SYSTEM session, hashdump, and Kiwi
![Target 1 (173.58.10.10): Metasploit MS08-067 SYSTEM session, hashdump, and Kiwi](./images/02-target1-ms08-067-hashdump-kiwi.jpg)

### Figure 3: Target 2 (173.58.10.20): Full TCP port and version scan of BLUEORIGIN01
![Target 2 (173.58.10.20): Full TCP port and version scan of BLUEORIGIN01](./images/03-target2-nmap-ports.png)

### Figure 4: Target 2 (173.58.10.20): SYSTEM hashdump and Flag02.txt retrieval via Pass-the-Hash
![Target 2 (173.58.10.20): SYSTEM hashdump and Flag02.txt retrieval via Pass-the-Hash](./images/04-target2-pth-hashdump-flag02.jpg)

### Figure 5: Target 2 (173.58.10.20): Plaintext NotesToSelf.txt discovered in user Documents
![Target 2 (173.58.10.20): Plaintext NotesToSelf.txt discovered in user Documents](./images/05-target2-notestoself-plaintext.jpg)

### Figure 6: Target 2 (173.58.10.20): Plaintext users.txt credential file leading to Target 3
![Target 2 (173.58.10.20): Plaintext users.txt credential file leading to Target 3](./images/06-target2-users-txt-creds.jpg)

### Figure 7: Target 3 (173.58.10.30): Active-mode anonymous FTP inspection of root directory
![Target 3 (173.58.10.30): Active-mode anonymous FTP inspection of root directory](./images/07-target3-ftp-active-mode-root.jpg)

### Figure 8: Target 3 (173.58.10.30): Active-mode anonymous FTP inspection confirming /pub is empty
![Target 3 (173.58.10.30): Active-mode anonymous FTP inspection confirming /pub is empty](./images/08-target3-ftp-active-mode-pub.png)

### Figure 9: Target 4 (173.58.10.40): Disguised SUID-root binary googlesearch.doc escalating larrypadm to root
![Target 4 (173.58.10.40): Disguised SUID-root binary googlesearch.doc escalating larrypadm to root](./images/09-target4-suid-googlesearch-root.jpg)
