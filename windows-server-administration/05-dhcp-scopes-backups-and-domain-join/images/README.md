# Extracted Screenshots for `05-dhcp-scopes-backups-and-domain-join`

Total screenshots included: **13**

- `01-dhcp-role-installed-jj-dhcp-01.png`: Server Manager confirming DHCP Server role and RSAT DHCP Server Tools installed on JJ-DHCP-01
- `02-dhcp-server-authorized.png`: DHCP Post-Install Configuration Wizard confirming security groups created and DHCP server authorized in AD
- `03-scope-172-16-1-address-pool.png`: JJ 172.16.1.x Scope Address Pool configured for .1-.100 with static exclusion range .1-.30
- `04-scope-172-16-1-options.png`: JJ 172.16.1.x Scope Options configured for Router (172.16.1.1), DNS (.144/.145), and justjuice.io
- `05-scope-10-10-49-address-pool.png`: JJ 10.10.49.x Scope Address Pool (.1-.225) with exclusions for gateway (.1) and static servers (.140-.160)
- `06-scope-10-10-49-options.png`: JJ 10.10.49.x Scope Options configured for Router (10.10.49.1), DNS (.144/.145), and justjuice.io
- `07-dhcp-active-lease-winclient01.png`: DHCP Manager Address Leases confirming 10.10.49.2 dynamically leased to Windows 11 client
- `08-winclient01-ipconfig-dhcp.png`: Client ipconfig /all confirming DHCP IP 10.10.49.2 issued by 172.16.1.21 with correct DNS and gateway
- `09-dhcp-backup-gui-verification.png`: PowerShell gci C:\DHCP_Backup_GUI\ verifying DHCP GUI backup files (DhcpCfg)
- `10-dhcp-backup-powershell.png`: Backup-DhcpServer PowerShell execution and directory verification in C:\DHCP_Backup_PowerShell
- `11-prestaged-winclient01-ou.png`: ADUC showing JJ-WINCLIENT-01 pre-staged inside the JJComputers OU prior to domain join
- `12-winclient01-domain-joined-dns.png`: JJ-WINCLIENT-01 Properties confirming DNS name JJ-WINCLIENT-01.justjuice.io after domain join
- `13-domain-auth-validation-nnetware.png`: PowerShell hostname, whoami, and net user nnetware /domain confirming domain authentication on JJ-WINCLIENT-01
