# Module 12: Centralized Remote Server Management, RSAT, and GPO Object-Access Auditing

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 13 (*Just Server Management*).

## Lab Objective

Eliminate unnecessary RDP sprawl by managing all domain servers centrally through Server Manager Server Groups, PowerShell Remoting (`Enter-PSSession`), remote Performance Counters, and Windows 11 Remote Server Administration Tools (RSAT), then implement and verify **GPO Object-Access Auditing (Event ID 5145)** on Domain Controller shares before cleanly disabling auditing to preserve DC performance.

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Server Manager Group** | `JJServers` pooling `JJ-DC-01` (`10.10.49.144`), `JJ-DC-02` (`10.10.49.145`), and `JJ-DHCP-01` (`172.16.1.21`) |
| **Workstation RSAT Stack** | Installed 5 Windows 11 Optional Features on `JJ-WINCLIENT-01`: AD DS/LDS, Server Manager, DHCP, DNS, and Group Policy Tools |
| **Auditing Policy** | `Default Domain Controllers Policy` -> `Audit Object Access (Success)` -> Verified via **Event ID 5145** (`Detailed File Share`), then reverted to `Not Defined` |

## Implementation Summary

1. **Server Manager Pooling & Context Menus:** Added `JJ-DC-02` (via AD query) and `JJ-DHCP-01` (via DNS query) to `JJ-DC-01` Server Manager, created the `JJServers` Server Group, and verified role-aware context menus (DCs expose AD DS/DNS actions while member servers expose DHCP/Print actions).
2. **PowerShell Remoting & Performance Counters:**
   - Launched a remote PowerShell session directly into `JJ-DHCP-01.justjuice.io` via Server Manager (`Enter-PSSession`) and verified installed roles via `Get-WindowsFeature`.
   - Started remote Performance Counters on `JJ-DC-02` and validated `Counter Status: On - Waiting for Data`.
3. **Workstation RSAT Administration:** Installed all five RSAT management packages on Windows 11 (`JJ-WINCLIENT-01`), verified installation in **Optional Feature History**, pooled all three servers in client Server Manager, and validated PowerShell Remoting directly from the admin workstation into `JJ-DHCP-01`.
4. **GPO Object-Access Auditing Lifecycle:**
   - Enabled `Audit Object Access` (Success) inside `Default Domain Controllers Policy`, triggered SMB share activity on `\jj-dc-01\`, and verified **Event ID 5145** (`Detailed File Share`, Share Path & Relative Target Name) inside Security Event Viewer.
   - Reverted `Audit object access` back to `Not Defined` after testing to prevent unnecessary disk and CPU logging overhead on Domain Controllers.

## Operational Takeaways

- Administering domain infrastructure from a dedicated workstation running RSAT and PowerShell Remoting reduces direct Domain Controller interactive logons (lower credential theft exposure).
- Granular auditing generates high event volume and should be deliberately scoped and validated in Security Event Viewer (Event ID 5145).

## Verified Lab Evidence

### Figure 1: Server Manager JJServers group managing JJ-DC-01, JJ-DC-02, and JJ-DHCP-01 centrally
![Server Manager JJServers group managing JJ-DC-01, JJ-DC-02, and JJ-DHCP-01 centrally](./images/01-server-manager-jjservers-group.png)

### Figure 2: PowerShell Remoting session into JJ-DHCP-01.justjuice.io verifying installed DHCP and Print Server roles
![PowerShell Remoting session into JJ-DHCP-01.justjuice.io verifying installed DHCP and Print Server roles](./images/02-ps-remoting-jj-dhcp-01-features.png)

### Figure 3: Windows 11 Optional Feature History confirming RSAT AD DS, Server Manager, and DHCP Tools installed
![Windows 11 Optional Feature History confirming RSAT AD DS, Server Manager, and DHCP Tools installed](./images/03-win11-rsat-features-part1.png)

### Figure 4: Windows 11 Optional Feature History confirming RSAT Group Policy and DNS Server Tools installed
![Windows 11 Optional Feature History confirming RSAT Group Policy and DNS Server Tools installed](./images/04-win11-rsat-features-part2.png)

### Figure 5: Remote PowerShell session launched from JJ-WINCLIENT-01 Server Manager into JJ-DHCP-01
![Remote PowerShell session launched from JJ-WINCLIENT-01 Server Manager into JJ-DHCP-01](./images/05-winclient01-rsat-ps-remote-session.png)

### Figure 6: Security Event Viewer capturing Event ID 5145 (Detailed File Share) verifying GPO Object Access auditing
![Security Event Viewer capturing Event ID 5145 (Detailed File Share) verifying GPO Object Access auditing](./images/06-event-viewer-5145-object-access.png)

### Figure 7: GPME confirming Audit object access reverted to Not Defined to minimize Domain Controller overhead
![GPME confirming Audit object access reverted to Not Defined to minimize Domain Controller overhead](./images/07-audit-object-access-disabled.png)
