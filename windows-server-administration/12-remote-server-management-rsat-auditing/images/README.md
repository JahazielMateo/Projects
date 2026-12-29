# Extracted Screenshots for `12-remote-server-management-rsat-auditing`

Total screenshots included: **7**

- `01-server-manager-jjservers-group.png`: Server Manager JJServers group managing JJ-DC-01, JJ-DC-02, and JJ-DHCP-01 centrally
- `02-ps-remoting-jj-dhcp-01-features.png`: PowerShell Remoting session into JJ-DHCP-01.justjuice.io verifying installed DHCP and Print Server roles
- `03-win11-rsat-features-part1.png`: Windows 11 Optional Feature History confirming RSAT AD DS, Server Manager, and DHCP Tools installed
- `04-win11-rsat-features-part2.png`: Windows 11 Optional Feature History confirming RSAT Group Policy and DNS Server Tools installed
- `05-winclient01-rsat-ps-remote-session.png`: Remote PowerShell session launched from JJ-WINCLIENT-01 Server Manager into JJ-DHCP-01
- `06-event-viewer-5145-object-access.png`: Security Event Viewer capturing Event ID 5145 (Detailed File Share) verifying GPO Object Access auditing
- `07-audit-object-access-disabled.png`: GPME confirming Audit object access reverted to Not Defined to minimize Domain Controller overhead
