# Extracted Screenshots for `10-restricted-groups-and-gpo-dr`

Total screenshots included: **8**

- `01-get-adgroup-sysadmins.png`: PowerShell Get-ADGroup sysadmins confirming Sysadmins Global Security Group
- `02-get-aduser-mbolton.png`: PowerShell Get-ADUser mbolton confirming Michael Bolton created in Sysadmins OU
- `03-get-adgroupmember-sysadmins.png`: PowerShell Get-ADGroupMember confirming mbolton added to Sysadmins SG
- `04-gpo-localadmingpo-restricted-groups.png`: GPMC Settings tab verifying Restricted Groups placing JUSTJUICE\Sysadmins into local Administrators and Remote Desktop Users
- `05-gpo-backup-uuid.png`: PowerShell Get-ChildItem C:\GPOBackup\ verifying GPO backup GUID before simulated deletion
- `06-gpo-restored-and-relinked-jjcomputers.png`: GPMC confirming LocalAdminGPO restored from backup and manually re-linked to JJComputers OU
- `07-mbolton-admin-powershell-whoami.png`: Elevated Administrator PowerShell confirmed on JJ-WINCLIENT-01 for justjuice\mbolton
- `08-jpitts-admin-powershell-whoami.png`: Scalable group-based validation: elevated Administrator PowerShell confirmed for second sysadmin justjuice\jpitts
