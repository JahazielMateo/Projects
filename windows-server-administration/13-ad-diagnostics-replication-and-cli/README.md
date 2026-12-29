# Module 13: Active Directory Diagnostics, Replication, and Legacy vs. PowerShell CLI

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 14 (*Just Administration*).

## Lab Objective

Master essential built-in Windows Server CLI diagnostic tools (`dcdiag`, `repadmin`, `netdom`, `net`) alongside their modern PowerShell equivalents, troubleshoot remote RPC firewall failures (`0x6ba: The RPC server is unavailable`), validate domain DNS health via logged `dcdiag /test:DNS` runs, and manage Windows services and parent/child service dependencies safely.

## Environment Specifics

| Tool / Capability | Command / PowerShell Equivalent | Purpose |
| :--- | :--- | :--- |
| **Local / Remote DC Diagnostics** | `dcdiag /v /f:dcdiag.log`, `dcdiag /s:JJ-DC-02` | Comprehensive local/remote DC health and event-log diagnostics |
| **DNS Diagnostics** | `dcdiag /test:DNS /DnsBasic /f:C:\BasicDNSTest.log` | Validate DNS connectivity, service availability, and AD zones |
| **Replication Analysis** | `repadmin /showrepl`, `repadmin /syncall` vs. `Get-ADReplicationPartnerMetadata` | Compare `DSA object GUID` vs. `PartnerGuid` and force forest-wide sync |
| **Domain Query** | `netdom query dc` vs. `Get-ADDomainController -Filter *` | Enumerate all Domain Controllers in `justjuice.io` |
| **Service & Dependency Control** | `net stop/start spooler` vs. `Stop/Start/Restart-Service`, `(Get-Service HTTP).DependentServices` | Safe service restarts and dependency impact analysis |

## Implementation Summary

1. **Troubleshooting Remote `dcdiag` RPC Errors (`0x6ba`):**
   - Running `dcdiag /s:JJ-DC-02` from `JJ-DC-01` initially failed `SystemLog`, `KccEvent`, and `DFSREvent` with `error 0x6ba: The RPC server is unavailable`.
   - Resolved the issue by enabling **Remote Event Log Management** inbound firewall rules on `JJ-DC-02` and clearing prior error entries, then re-ran `dcdiag /s:JJ-DC-02` to confirm all three tests passed cleanly.
2. **Replication & DNS Diagnostics:**
   - Contrasted `repadmin /showrepl` (`DSA object GUID`) with `Get-ADReplicationPartnerMetadata` (`PartnerGuid`) and documented `repadmin /syncall` (which has no single direct PowerShell cmdlet equivalent).
   - Executed `dcdiag /test:DNS /DnsBasic /f:C:\BasicDNSTest.log` and verified log file generation (`gci c:\ *.log`).
3. **Service Lifecycle & Dependency Inspection:**
   - Compared `net stop`/`net start` against `Stop-Service`, `Start-Service`, and `Restart-Service` on the Print Spooler (`spooler`), confirming Windows assigns a new Process ID (PID) upon restart rather than reusing the old PID.
   - Inspected dependent services via `(Get-Service Spooler).DependentServices` (`LPDSVC`) and `(Get-Service HTTP).DependentServices` (`WinRM`, `Spooler`, `LPDSVC`, `RemoteAccess`, etc.), demonstrating why inspecting dependencies in PowerShell prevents cascading outages.

## Operational Takeaways

- Legacy utilities (`dcdiag`, `repadmin /syncall`, `netdom trust`) remain indispensable even in modern PowerShell-first Windows Server 2022 environments.
- Checking `(Get-Service <Name>).DependentServices` before restarting core services like `HTTP` or `RPC` prevents accidental downtime across dependent roles.

## Verified Lab Evidence

### Figure 1: Remote dcdiag /s:JJ-DC-02 passing SystemLog test after allowing Remote Event Log Management in firewall
![Remote dcdiag /s:JJ-DC-02 passing SystemLog test after allowing Remote Event Log Management in firewall](./images/01-dcdiag-remote-systemlog-pass.png)

### Figure 2: Remote dcdiag /s:JJ-DC-02 passing SysVolCheck and KccEvent tests
![Remote dcdiag /s:JJ-DC-02 passing SysVolCheck and KccEvent tests](./images/02-dcdiag-remote-kccevent-pass.png)

### Figure 3: Remote dcdiag /s:JJ-DC-02 passing DFSREvent replication health test
![Remote dcdiag /s:JJ-DC-02 passing DFSREvent replication health test](./images/03-dcdiag-remote-dfsrevent-pass.png)

### Figure 4: dcdiag /test:DNS /DnsBasic /f:C:\BasicDNSTest.log and Get-ChildItem verification
![dcdiag /test:DNS /DnsBasic /f:C:\BasicDNSTest.log and Get-ChildItem verification](./images/04-dcdiag-dns-basic-logfile.png)

### Figure 5: CLI comparison of net stop/start vs Stop/Start/Restart-Service and PowerShell DependentServices queries for Spooler and HTTP
![CLI comparison of net stop/start vs Stop/Start/Restart-Service and PowerShell DependentServices queries for Spooler and HTTP](./images/05-service-control-and-dependencies.png)
