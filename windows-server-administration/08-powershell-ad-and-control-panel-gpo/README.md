# Module 08: Pure PowerShell AD Provisioning and Scoped Control Panel GPO

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 9 (*GPO Part Deux*).

## Lab Objective

Move entirely from GUI consoles to PowerShell for Active Directory object provisioning (reusing ADAC PowerShell history syntax and Distinguished Names), deploy a department-scoped `Control Panel Block` GPO linked directly to `JJStaff > Marketing`, and validate both positive enforcement (Marketing user blocked) and negative scope testing (Sales user unaffected).

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Target OU & Security Group** | `OU=Marketing,OU=JJStaff,DC=justjuice,DC=io` / Global Security Group `Marketing` |
| **Target Domain User** | Bob Slydell (`bslydell`), member of `Marketing` SG |
| **Control Test User** | Peter Gibbons (`pgibbons`, `Sales` OU) used for negative scope verification |
| **GPO Name & Node** | `Control Panel Block` -> `User Configuration > Administrative Templates > Control Panel` |
| **Policy Setting** | **Prohibit access to Control Panel and PC Settings** = `Enabled` (documented via GPO Comment) |

## Implementation Workflow

1. **Pure PowerShell AD Provisioning:**
   ```powershell
   $mktPath = "OU=Marketing,OU=JJStaff,DC=justjuice,DC=io"
   New-ADGroup -Name "Marketing" -GroupScope Global -GroupCategory Security -Path $mktPath
   New-ADUser -Name "Bob Slydell" -GivenName "Bob" -Surname "Slydell" `
     -DisplayName "Bob Slydell" -SamAccountName "bslydell" `
     -UserPrincipalName "bslydell@justjuice.io" -Path $mktPath `
     -AccountPassword (ConvertTo-SecureString "<REDACTED_LAB_PASSWORD>" -AsPlainText -Force) `
     -PasswordNeverExpires $true -Enabled $true
   Add-ADGroupMember -Identity "Marketing" -Members "bslydell"
   ```
   Verified every step with `Get-ADGroup marketing`, `Get-ADUser bslydell`, and `Get-ADGroupMember -Identity "marketing"`.
2. **Direct Create-and-Link GPO Deployment:** Created `Control Panel Block` directly on `JJStaff > Marketing` (*Create a GPO in this domain, and Link it here*), enabled *Prohibit access to Control Panel and PC Settings*, and added the administrative documentation comment.
3. **Dual-User Scope Validation on `JJ-WINCLIENT-01`:**
   - **Positive Test (`bslydell`):** Ran `gpupdate`, verified Windows Control Panel was blocked, and confirmed identity with `whoami`.
   - **Negative Test (`pgibbons`):** Logged off `bslydell`, signed in as `pgibbons`, ran `whoami` and `gpupdate`, and verified Control Panel opened normally because `pgibbons` resides in `Sales`, not `Marketing`.

## Operational Takeaways

- Negative testing (confirming out-of-scope users are *not* restricted) is just as critical as positive testing to prevent accidental domain-wide lockouts.
- Provisioning groups, users, and memberships via PowerShell with explicit Distinguished Names eliminates manual placement errors.

## Screenshot Checklist

Upload sanitized captures to `./images/` when exporting your Lab 9 submission screenshots:
- `01-ps-marketing-group-user-member.png`: PowerShell creation & verification of `Marketing`, `bslydell`, and group membership
- `02-gpo-control-panel-block-settings.png`: GPMC Settings tab showing policy enabled with comment
- `03-bslydell-control-panel-blocked.png`: Blocked Control Panel + `whoami` as `justjuice\bslydell`
- `04-pgibbons-control-panel-allowed.png`: Open Control Panel + `whoami` / `gpupdate` as `justjuice\pgibbons`
