# Module 10: Controlled Privilege Delegation (Restricted Groups) and GPO Disaster Recovery

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 11 (*Final Destination GPO*).

## Lab Objective

Implement scalable, least-privilege workstation administration without adding Tier II support staff to Domain Admins: configure a **Computer Configuration Restricted Groups** GPO (`LocalAdminGPO`) granting `JUSTJUICE\Sysadmins` local Administrator and Remote Desktop Users access on all domain workstations, execute a live **GPO backup, deletion, restore, and re-link disaster recovery drill**, and verify automatic privilege inheritance across multiple Tier II accounts (`mbolton` and `jpitts`).

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Security Group & OU** | `CN=Sysadmins,OU=Sysadmins,OU=JJStaff,DC=justjuice,DC=io` |
| **Tier II Support Accounts** | Michael Bolton (`mbolton`) and Joanna Pitts (`jpitts`) |
| **GPO Name & Target OU** | `LocalAdminGPO` linked to `OU=JJComputers,DC=justjuice,DC=io` (Computer Configuration) |
| **Restricted Groups Policy** | `JUSTJUICE\Sysadmins` -> Member of `BUILTIN\Administrators` and `BUILTIN\Remote Desktop Users` |
| **Backup Location** | `C:\GPOBackup\` (UUID `{99344018-298D-4D4A-94C3-579649B601EF}`) |

## Implementation Summary

1. **Tier II Group & User Provisioning:** Created `Sysadmins` Global Security Group and `mbolton` inside `JJStaff > Sysadmins`, added `mbolton` to `Sysadmins`, and validated via PowerShell (`Get-ADGroup`, `Get-ADUser`, `Get-ADGroupMember`).
2. **Restricted Groups Configuration:** Built `LocalAdminGPO` under `Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups`, adding `JUSTJUICE\Sysadmins` as a member of local `Administrators` and `Remote Desktop Users`, and linked it to `JJComputers` (because Computer Configuration policies apply to computer objects, not user OUs).
3. **GPO Disaster Recovery Drill:**
   - Backed up `LocalAdminGPO` to `C:\GPOBackup\` and verified the backup GUID via `Get-ChildItem C:\GPOBackup\`.
   - Simulated catastrophic accidental deletion by deleting `LocalAdminGPO` in GPMC.
   - Restored the object via **Manage Backups**, inspected settings via generated RSOP preview, and **manually re-linked** `LocalAdminGPO` to `JJComputers` (reinforcing that GPMC Restore recovers the GPO object, not its OU links).
4. **Scalable Multi-User Verification (`JJ-WINCLIENT-01`):**
   - Verified `justjuice\mbolton` opened an elevated **Administrator: Windows PowerShell** session after `gpupdate /force`.
   - Onboarded a second Tier II admin (`justjuice\jpitts`) into `Sysadmins` with zero endpoint changes and confirmed immediate elevated Administrator PowerShell access.

## Operational Takeaways

- Computer-side Restricted Groups policies must be linked to computer OUs (`JJComputers`); linking them to a user OU (`Sysadmins`) has no effect.
- Always test GPO restore procedures and remember to recreate OU links after restoring a deleted GPO object.

## Verified Lab Evidence

### Figure 1: PowerShell Get-ADGroup sysadmins confirming Sysadmins Global Security Group
![PowerShell Get-ADGroup sysadmins confirming Sysadmins Global Security Group](./images/01-get-adgroup-sysadmins.png)

### Figure 2: PowerShell Get-ADUser mbolton confirming Michael Bolton created in Sysadmins OU
![PowerShell Get-ADUser mbolton confirming Michael Bolton created in Sysadmins OU](./images/02-get-aduser-mbolton.png)

### Figure 3: PowerShell Get-ADGroupMember confirming mbolton added to Sysadmins SG
![PowerShell Get-ADGroupMember confirming mbolton added to Sysadmins SG](./images/03-get-adgroupmember-sysadmins.png)

### Figure 4: GPMC Settings tab verifying Restricted Groups placing JUSTJUICE\Sysadmins into local Administrators and Remote Desktop Users
![GPMC Settings tab verifying Restricted Groups placing JUSTJUICE\Sysadmins into local Administrators and Remote Desktop Users](./images/04-gpo-localadmingpo-restricted-groups.png)

### Figure 5: PowerShell Get-ChildItem C:\GPOBackup\ verifying GPO backup GUID before simulated deletion
![PowerShell Get-ChildItem C:\GPOBackup\ verifying GPO backup GUID before simulated deletion](./images/05-gpo-backup-uuid.png)

### Figure 6: GPMC confirming LocalAdminGPO restored from backup and manually re-linked to JJComputers OU
![GPMC confirming LocalAdminGPO restored from backup and manually re-linked to JJComputers OU](./images/06-gpo-restored-and-relinked-jjcomputers.png)

### Figure 7: Elevated Administrator PowerShell confirmed on JJ-WINCLIENT-01 for justjuice\mbolton
![Elevated Administrator PowerShell confirmed on JJ-WINCLIENT-01 for justjuice\mbolton](./images/07-mbolton-admin-powershell-whoami.png)

### Figure 8: Scalable group-based validation: elevated Administrator PowerShell confirmed for second sysadmin justjuice\jpitts
![Scalable group-based validation: elevated Administrator PowerShell confirmed for second sysadmin justjuice\jpitts](./images/08-jpitts-admin-powershell-whoami.png)
