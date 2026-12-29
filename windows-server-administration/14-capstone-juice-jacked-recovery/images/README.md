# Extracted Screenshots for `14-capstone-juice-jacked-recovery`

Total screenshots included: **16**

- `01-mop-remove-dhcp-dns-roles.png`: MOP Phase 1: Removing compromised DHCP Server and DNS Server roles on JJ-DHCP-01
- `02-mop-remove-print-services.png`: MOP Phase 1: Removing Print Server and LPD Service roles prior to clean rebuild
- `03-mop-force-demotion.png`: MOP Phase 1: Demoting server to workgroup prior to Active Directory metadata cleanup
- `04-mop-aduc-metadata-cleanup.png`: MOP Phase 1: Cleaning stale JJ-DHCP-01 object metadata in ADUC on JJ-DC-01
- `05-mop-static-ipv4-10-10-49-126.png`: MOP Phase 2: Assigning rebuilt static IP 10.10.49.126/24 with DNS pointing to JJ-DC-01 (.144) and JJ-DC-02 (.145)
- `06-mop-rejoin-justjuice-domain.png`: MOP Phase 2: Rejoining rebuilt JJ-DHCP-01 to the justjuice.io domain using nnetware
- `07-mop-reinstall-dhcp-dns-print.png`: MOP Phase 3: Reinstalling DHCP Server, DNS Server, and Print and Document Services roles
- `08-mop-dhcp-authorization.png`: MOP Phase 3: Re-authorizing JJ-DHCP-01 in Active Directory via Post-Install Configuration Wizard
- `09-mop-dhcp-scope-range.png`: MOP Phase 4: Rebuilding JJ 10.10.49.x Scope address pool (10.10.49.1 to 10.10.49.225 /24)
- `10-mop-dhcp-scope-exclusions.png`: MOP Phase 4: Excluding gateway (.1), rebuilt DHCP server (.126), and static server range (.140 to .160)
- `11-mop-dhcp-scope-options.png`: MOP Phase 4: Verified Scope Options (Router 10.10.49.1, DNS Servers, Domain justjuice.io)
- `12-mop-dhcp-active-lease-restored.png`: MOP Verification: JJ-WINCLIENT-01 actively leasing 10.10.49.4 from rebuilt JJ-DHCP-01
- `13-rsop-gp-results-computer-config.png`: Group Policy Results (RSOP) confirming GPRFirewallGPO and Computer Configuration applied on JJ-WINCLIENT-01
- `14-rsop-gp-results-user-config.png`: Group Policy Results (RSOP) confirming MSStoreBlock and SalesPrint applied for justjuice\pgibbons
- `15-fgpp-ealderson-resultant-policy.png`: PowerShell Get-ADUserResultantPasswordPolicy -Identity ealderson verifying EAndersonPWPolicy (10-char min, 3-attempt lockout)
- `16-fgpp-domainadminpwpolicy.png`: PowerShell Get-ADFineGrainedPasswordPolicy confirming DomainAdminPWPolicy applied to CN=Domain Admins
