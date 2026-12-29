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

## Verified Lab Evidence

> **Privacy Note:** Keep this repository **Private** or blur/crop lab passphrases, raw hashes, and cleartext lab credentials in the screenshots below before switching to Public (see `../SECURITY_SANITIZATION_CHECKLIST.md`).

### Figure 1: Metasploit exploit/windows/smb/ms08_067_netapi show options targeting 192.168.1.175
![Metasploit exploit/windows/smb/ms08_067_netapi show options targeting 192.168.1.175](./images/01-ms08-067-show-options.png)

### Figure 2: Compatible payload verification for ms08_067_netapi on BackTrack 5
![Compatible payload verification for ms08_067_netapi on BackTrack 5](./images/02-ms08-067-show-payloads.png)

### Figure 3: Successful MS08-067 exploitation opening Meterpreter session 1 on Windows XP (192.168.1.175)
![Successful MS08-067 exploitation opening Meterpreter session 1 on Windows XP (192.168.1.175)](./images/03-ms08-067-exploit-session.png)

### Figure 4: Meterpreter hashdump extracting local Windows XP SAM hashes including Administrator
![Meterpreter hashdump extracting local Windows XP SAM hashes including Administrator](./images/04-xp-sam-hashdump.png)

### Figure 5: Metasploit exploit/windows/smb/psexec configured with raw Administrator NTLM hash for 192.168.1.200
![Metasploit exploit/windows/smb/psexec configured with raw Administrator NTLM hash for 192.168.1.200](./images/05-psexec-pth-show-options.png)

### Figure 6: Compatible payload verification for psexec Pass-the-Hash module
![Compatible payload verification for psexec Pass-the-Hash module](./images/06-psexec-show-payloads.png)

### Figure 7: Successful Pass-the-Hash authentication opening SYSTEM Meterpreter session on Server 2008 (192.168.1.200)
![Successful Pass-the-Hash authentication opening SYSTEM Meterpreter session on Server 2008 (192.168.1.200)](./images/07-psexec-pth-exploit-session.png)

### Figure 8: Server 2008 hashdump confirming matching Administrator NTLM hash and local accounts
![Server 2008 hashdump confirming matching Administrator NTLM hash and local accounts](./images/08-server2008-sam-hashdump.png)

### Figure 9: Practice Windows 7 VM (172.16.16.67) Meterpreter session, SAM hashdump, and Kiwi (Mimikatz) load
![Practice Windows 7 VM (172.16.16.67) Meterpreter session, SAM hashdump, and Kiwi (Mimikatz) load](./images/09-win7-ms17-010-kiwi-load.png)

### Figure 10: Mimikatz/Kiwi creds_all demonstrating WDigest/TSPKG/Kerberos in-memory credential recovery on Windows 7
![Mimikatz/Kiwi creds_all demonstrating WDigest/TSPKG/Kerberos in-memory credential recovery on Windows 7](./images/10-win7-mimikatz-creds-all.png)
