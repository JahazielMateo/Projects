# Module 03: Active Directory OU Design, PowerShell Provisioning, and Computer Pre-Staging

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 4 (*Domain Prep*, score: **95%**).

## Lab Objective

Replace the flat default Active Directory container structure with a scalable Organizational Unit (OU) hierarchy, automate user account provisioning with PowerShell, and pre-stage a member server (`JJ-DHCP-01`) inside its designated server OU prior to domain join so workstation policies never accidentally impact infrastructure servers.

## Environment Specifics

| Component | Structure / Configuration |
| :--- | :--- |
| **Top-Level OUs** | `JJServers`, `JJStaff`, `JJComputers` (created via PowerShell) |
| **Child OUs** | `JJServers > DHCP` and `JJStaff > Sales, Marketing, Executives, Sysadmins` |
| **Provisioned Users** | `rsanchez` (Rick Sanchez, disabled without password), `mwaddams` (Milton Waddams, enabled with full attributes) |
| **Pre-Staged Server** | `JJ-DHCP-01` (`172.16.1.21`) pre-staged in `OU=JJServers,DC=justjuice,DC=io` |

## Implementation Summary

1. **OU Hierarchy Design (ADUC + PowerShell):**
   - Built `JJServers` (with child `DHCP`) and `JJStaff` (with children `Sales`, `Marketing`, `Executives`, `Sysadmins`) in ADUC.
   - Created top-level `JJComputers` via PowerShell:
     ```powershell
     New-ADOrganizationalUnit -Name "JJComputers"
     ```
2. **PowerShell User Account Provisioning:**
   - Created minimal user `rsanchez` without a password and verified Active Directory automatically leaves passwordless accounts disabled as a security safeguard.
   - Provisioned `mwaddams` with complete attributes, secure password prompt, and next-logon password reset policy:
     ```powershell
     New-ADUser -Name "Milton Waddams" `
       -UserPrincipalName "mwaddams@justjuice.io" `
       -SamAccountName "mwaddams" `
       -GivenName "Milton" -Surname "Waddams" -DisplayName "Milton Waddams" `
       -AccountPassword (Read-Host -AsSecureString "Account Password") `
       -ChangePasswordAtLogon $true -Enabled $true
     ```
3. **Computer Account Pre-Staging and Domain Join:**
   - Pre-staged `JJ-DHCP-01` inside `JJServers` (equivalent cmdlet: `New-ADComputer -Name "JJ-DHCP-01" -Path "OU=JJServers,DC=justjuice,DC=io"`).
   - Pointed `JJ-DHCP-01` DNS to `10.10.49.144`, joined it to `justjuice.io`, rebooted, and verified the `DNS name` field populated (`JJ-DHCP-01.justjuice.io`) directly inside `JJServers` rather than the generic `Computers` container.

## Operational Takeaways

- Pre-staging server accounts prevents new servers from inheriting workstation GPOs on their first reboot after domain join.
- Intentional OU separation between servers, workstations, and departments is the foundation for safe Group Policy targeting and delegation.

## Verified Lab Evidence

### Figure 1: ADUC displaying top-level JJServers (DHCP) and JJStaff (Sales, Marketing, Executives, Sysadmins) OU hierarchy
![ADUC displaying top-level JJServers (DHCP) and JJStaff (Sales, Marketing, Executives, Sysadmins) OU hierarchy](./images/01-aduc-ou-hierarchy.png)

### Figure 2: PowerShell New-ADOrganizationalUnit -Name JJComputers execution and ADUC confirmation
![PowerShell New-ADOrganizationalUnit -Name JJComputers execution and ADUC confirmation](./images/02-powershell-new-ou-jjcomputers.png)

### Figure 3: ADUC Account tab verifying PowerShell-provisioned user Milton Waddams (mwaddams@justjuice.io)
![ADUC Account tab verifying PowerShell-provisioned user Milton Waddams (mwaddams@justjuice.io)](./images/03-aduc-user-mwaddams-properties.png)

### Figure 4: JJServers OU displaying the pre-staged and domain-joined JJ-DHCP-01 computer account
![JJServers OU displaying the pre-staged and domain-joined JJ-DHCP-01 computer account](./images/04-aduc-jjservers-dhcp01.png)

### Figure 5: JJ-DHCP-01 Properties confirming populated FQDN JJ-DHCP-01.justjuice.io after domain join
![JJ-DHCP-01 Properties confirming populated FQDN JJ-DHCP-01.justjuice.io after domain join](./images/05-jj-dhcp-01-domain-joined-properties.png)
