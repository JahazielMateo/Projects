# Module 05: AD-Authorized DHCP, Multi-Subnet Scopes, Backups, and Client Domain Join

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 6 (*Just DHCP*).

## Lab Objective

Transition `justjuice.io` from manual static addressing to dynamic enterprise IP management by installing and authorizing the DHCP Server role on `JJ-DHCP-01`, deploying two subnet scopes with static exclusion ranges and domain options, migrating a Windows 11 workstation (`JJ-WINCLIENT-01`) to DHCP, implementing GUI and PowerShell configuration backups, and completing a pre-staged domain join.

## Environment Specifics

| Scope Name | Pool Range | Subnet Mask | Static Exclusions | Gateway (003) | DNS (006) & Domain (015) | Lease |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`JJ 172.16.1.x Scope`** | `172.16.1.1` - `172.16.1.100` | `255.255.255.0` (`/24`) | `172.16.1.1` - `172.16.1.30` | `172.16.1.1` | `10.10.49.144`, `10.10.49.145` / `justjuice.io` | 8 days |
| **`JJ 10.10.49.x Scope`** | `10.10.49.1` - `10.10.49.225` | `255.255.255.0` (`/24`) | `10.10.49.1` and `10.10.49.140` - `10.10.49.160` | `10.10.49.1` | `10.10.49.144`, `10.10.49.145` / `justjuice.io` | 8 days |

## Implementation Summary

1. **Role Deployment & AD Authorization:** Installed the DHCP Server role and RSAT tools on `JJ-DHCP-01` and immediately completed Post-Install Configuration to create DHCP security groups and authorize the server in Active Directory (blocking unauthorized/rogue DHCP behavior).
2. **Multi-Subnet Scope Engineering:** Configured and activated both `/24` scopes with carefully planned exclusion ranges protecting static infrastructure (`JJ-DHCP-01` at `172.16.1.21`, `JJ-DC-01` at `.144`, `JJ-DC-02` at `.145`, and gateways at `.1`).
3. **Client Migration & Live Lease Validation:** Switched `JJ-WINCLIENT-01` from static addressing to DHCP and confirmed lease assignment (`10.10.49.2`, DHCP server `172.16.1.21`, DNS `.144`/`.145`, suffix `justjuice.io`) in both DHCP Manager and `ipconfig /all`.
4. **Dual Backup Strategy (GUI + PowerShell):**
   - Backed up DHCP configuration via DHCP Manager to `C:\DHCP_Backup_GUI\`.
   - Automated an equivalent backup via PowerShell and verified `DhcpCfg` creation:
     ```powershell
     Backup-DhcpServer -ComputerName "jj-dhcp-01.justjuice.io" -Path "C:\DHCP_Backup_PowerShell"
     Get-ChildItem C:\DHCP_Backup_PowerShell\
     ```
5. **Pre-Staged Client Domain Join & Identity Verification:**
   - Pre-staged `JJ-WINCLIENT-01` inside `JJComputers`, joined the workstation to `justjuice.io` using `justjuice\nnetware`, confirmed `JJ-WINCLIENT-01.justjuice.io` populated in ADUC while the built-in `Computers` container remained empty, and validated session identity via `hostname`, `whoami`, and `net user nnetware /domain`.

## Operational Takeaways

- Active Directory authorization prevents rogue Windows DHCP servers from leasing addresses on a domain.
- Scriptable `Backup-DhcpServer` commands allow scheduled disaster-recovery snapshots without rebuilding complex scopes and options from scratch.

## Verified Lab Evidence

### Figure 1: Server Manager confirming DHCP Server role and RSAT DHCP Server Tools installed on JJ-DHCP-01
![Server Manager confirming DHCP Server role and RSAT DHCP Server Tools installed on JJ-DHCP-01](./images/01-dhcp-role-installed-jj-dhcp-01.png)

### Figure 2: DHCP Post-Install Configuration Wizard confirming security groups created and DHCP server authorized in AD
![DHCP Post-Install Configuration Wizard confirming security groups created and DHCP server authorized in AD](./images/02-dhcp-server-authorized.png)

### Figure 3: JJ 172.16.1.x Scope Address Pool configured for .1-.100 with static exclusion range .1-.30
![JJ 172.16.1.x Scope Address Pool configured for .1-.100 with static exclusion range .1-.30](./images/03-scope-172-16-1-address-pool.png)

### Figure 4: JJ 172.16.1.x Scope Options configured for Router (172.16.1.1), DNS (.144/.145), and justjuice.io
![JJ 172.16.1.x Scope Options configured for Router (172.16.1.1), DNS (.144/.145), and justjuice.io](./images/04-scope-172-16-1-options.png)

### Figure 5: JJ 10.10.49.x Scope Address Pool (.1-.225) with exclusions for gateway (.1) and static servers (.140-.160)
![JJ 10.10.49.x Scope Address Pool (.1-.225) with exclusions for gateway (.1) and static servers (.140-.160)](./images/05-scope-10-10-49-address-pool.png)

### Figure 6: JJ 10.10.49.x Scope Options configured for Router (10.10.49.1), DNS (.144/.145), and justjuice.io
![JJ 10.10.49.x Scope Options configured for Router (10.10.49.1), DNS (.144/.145), and justjuice.io](./images/06-scope-10-10-49-options.png)

### Figure 7: DHCP Manager Address Leases confirming 10.10.49.2 dynamically leased to Windows 11 client
![DHCP Manager Address Leases confirming 10.10.49.2 dynamically leased to Windows 11 client](./images/07-dhcp-active-lease-winclient01.png)

### Figure 8: Client ipconfig /all confirming DHCP IP 10.10.49.2 issued by 172.16.1.21 with correct DNS and gateway
![Client ipconfig /all confirming DHCP IP 10.10.49.2 issued by 172.16.1.21 with correct DNS and gateway](./images/08-winclient01-ipconfig-dhcp.png)

### Figure 9: PowerShell gci C:\DHCP_Backup_GUI\ verifying DHCP GUI backup files (DhcpCfg)
![PowerShell gci C:\DHCP_Backup_GUI\ verifying DHCP GUI backup files (DhcpCfg)](./images/09-dhcp-backup-gui-verification.png)

### Figure 10: Backup-DhcpServer PowerShell execution and directory verification in C:\DHCP_Backup_PowerShell
![Backup-DhcpServer PowerShell execution and directory verification in C:\DHCP_Backup_PowerShell](./images/10-dhcp-backup-powershell.png)

### Figure 11: ADUC showing JJ-WINCLIENT-01 pre-staged inside the JJComputers OU prior to domain join
![ADUC showing JJ-WINCLIENT-01 pre-staged inside the JJComputers OU prior to domain join](./images/11-prestaged-winclient01-ou.png)

### Figure 12: JJ-WINCLIENT-01 Properties confirming DNS name JJ-WINCLIENT-01.justjuice.io after domain join
![JJ-WINCLIENT-01 Properties confirming DNS name JJ-WINCLIENT-01.justjuice.io after domain join](./images/12-winclient01-domain-joined-dns.png)

### Figure 13: PowerShell hostname, whoami, and net user nnetware /domain confirming domain authentication on JJ-WINCLIENT-01
![PowerShell hostname, whoami, and net user nnetware /domain confirming domain authentication on JJ-WINCLIENT-01](./images/13-domain-auth-validation-nnetware.png)
