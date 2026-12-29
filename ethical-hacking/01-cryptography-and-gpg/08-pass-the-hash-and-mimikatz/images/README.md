# Extracted Screenshots for `08-pass-the-hash-and-mimikatz`

Total screenshots included: **10**

- `01-ms08-067-show-options.png`: Metasploit exploit/windows/smb/ms08_067_netapi show options targeting 192.168.1.175
- `02-ms08-067-show-payloads.png`: Compatible payload verification for ms08_067_netapi on BackTrack 5
- `03-ms08-067-exploit-session.png`: Successful MS08-067 exploitation opening Meterpreter session 1 on Windows XP (192.168.1.175)
- `04-xp-sam-hashdump.png`: Meterpreter hashdump extracting local Windows XP SAM hashes including Administrator
- `05-psexec-pth-show-options.png`: Metasploit exploit/windows/smb/psexec configured with raw Administrator NTLM hash for 192.168.1.200
- `06-psexec-show-payloads.png`: Compatible payload verification for psexec Pass-the-Hash module
- `07-psexec-pth-exploit-session.png`: Successful Pass-the-Hash authentication opening SYSTEM Meterpreter session on Server 2008 (192.168.1.200)
- `08-server2008-sam-hashdump.png`: Server 2008 hashdump confirming matching Administrator NTLM hash and local accounts
- `09-win7-ms17-010-kiwi-load.png`: Practice Windows 7 VM (172.16.16.67) Meterpreter session, SAM hashdump, and Kiwi (Mimikatz) load
- `10-win7-mimikatz-creds-all.png`: Mimikatz/Kiwi creds_all demonstrating WDigest/TSPKG/Kerberos in-memory credential recovery on Windows 7
