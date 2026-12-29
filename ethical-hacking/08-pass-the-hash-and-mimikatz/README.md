# Module 08: Pass-the-Hash Lateral Movement and Mimikatz

> **Controlled Environment Notice:** Completed for **Lab 07: Pass the Hash and Mimikatz** (**100% / 9 of 9**) inside the isolated `NISGTC_EH_Pod16` subnet (`192.168.1.50`, `192.168.1.175`, `192.168.1.200`). Shared lab test password and raw hashes are redacted.

## Lab Objective

Demonstrate how reusing local Administrator credentials across Windows endpoints allows an attacker to pivot laterally **without cracking plaintext passwords** (Pass-the-Hash), and inspect how in-memory credential dumping (`Mimikatz` / `kiwi`) exposes logged-on user secrets from `LSASS` on legacy Windows systems.

## Environment Specifics

| Host | IP Address | OS / Role |
| :--- | :--- | :--- |
| **Attacker VM** | `192.168.1.50` | BackTrack 5 (Metasploit Framework) |
| **Target 1** | `192.168.1.175` | Windows XP Pro (unpatched SMB, `MS08-067` vulnerable) |
| **Target 2** | `192.168.1.200` | Windows Server 2008 (patched against `MS08-067`, reused local Administrator password) |
| **Memory Lab Host** | Practice Win 7 VM | Target for `LSASS` cleartext credential extraction via Kiwi/Mimikatz |

## Methodology and Execution

### 1. Initial Foothold and Hash Extraction (`192.168.1.175`)
- Scanned `192.168.1.175` from `192.168.1.50` using Nmap vulnerability scripts; confirmed open SMB ports (`139/tcp`, `445/tcp`) and vulnerability to `MS08-067`.
- Selected `exploit/windows/smb/ms08_067_netapi`, configured target options (`RHOSTS`, reverse Meterpreter payload, `LHOST`), established a `SYSTEM` session, and dumped local SAM `LM:NTLM` hashes (`<REDACTED_HASH>`).

### 2. Pass-the-Hash Lateral Movement (`192.168.1.200`)
- Verified `192.168.1.200` (Windows Server 2008) was patched against `MS08-067` but exposed SMB (`445/tcp`) and shared the same local Administrator password hash.
- Configured Metasploit `exploit/windows/smb/psexec` using `SMBUser=Administrator` and `SMBPass=<REDACTED_LM_NTLM_HASH>` to authenticate directly with the raw NTLM hash, obtaining a `SYSTEM` Meterpreter shell on `192.168.1.200` and confirming identical local hashes.

### 3. In-Memory Credential Harvesting (Mimikatz / Kiwi on Windows 7)
- Loaded Meterpreter's Kiwi extension (Mimikatz) against the Windows 7 lab VM to demonstrate how legacy `WDigest` caching exposes cleartext credentials directly inside `LSASS` memory for actively logged-on users.

## Defensive Takeaways and Remediation

- **Deploy Microsoft LAPS:** Ensure every endpoint and server maintains a unique, automatically rotated local Administrator password so one compromised host never enables Pass-the-Hash reuse.
- **Restrict Lateral SMB and Token Elevation:** Apply `LocalAccountTokenFilterPolicy = 0`, block workstation-to-workstation `445/tcp` via host firewalls, and disable legacy SMBv1.
- **Harden `LSASS` Memory:** Disable `WDigest` cleartext caching (`UseLogonCredential = 0`), enable RunAsPPL / Credential Guard on modern Windows systems, and restrict `SeDebugPrivilege`.

## MITRE ATT&CK Mapping

- **T1210** (Exploitation of Remote Services)
- **T1003.001** (OS Credential Dumping: LSASS Memory)
- **T1003.002** (OS Credential Dumping: Security Account Manager)
- **T1550.002** (Use Alternate Authentication Material: Pass the Hash)

## Screenshot Checklist

Place sanitized captures inside `./images/`:
- `01-ms08-067-options-shell.png`: `ms08_067_netapi` `show options` and successful shell
- `02-xp-hashdump.png`: Windows XP SAM hashdump (mask full NTLM hash if public)
- `03-psexec-pth-options-shell.png`: `psexec` Pass-the-Hash configuration and Server 2008 shell
- `04-mimikatz-lsass-win7.png`: Kiwi/Mimikatz output (blur cleartext lab password if public)
