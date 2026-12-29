# Module 07: Group Policy Foundations, ADAC PowerShell History, and Policy Modeling

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 8 (*GPO Intro: Protecting Users From Themselves*).

## Lab Objective

Introduce centralized endpoint governance in `justjuice.io` by creating departmental security groups and user accounts in Active Directory Administrative Center (ADAC) while capturing its auto-generated PowerShell history, building and documenting a User Configuration Group Policy Object (`MSStoreBlock`), simulating policy impact with the **Group Policy Modeling Wizard**, and verifying live enforcement on `JJ-WINCLIENT-01`.

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Target OU & Security Group** | `OU=Sales,OU=JJStaff,DC=justjuice,DC=io` / Global Security Group `Sales` |
| **Target Domain User** | Peter Gibbons (`pgibbons`), member of `Sales` SG |
| **GPO Name & Node** | `MSStoreBlock` -> `User Configuration > Administrative Templates > Windows Components > Store` |
| **Policy Setting** | **Turn off the Store application** = `Enabled` (documented via GPO Comment) |

## Implementation Workflow

1. **ADAC Provisioning & PowerShell History Capture:** Created the `Sales` Global Security Group and `pgibbons` domain user inside `JJStaff > Sales`, added `pgibbons` to `Sales`, and exported ADAC's PowerShell History for reuse in pure CLI automation (Lab 9). Verified with `Get-ADGroup sales`, `Get-ADUser pgibbons`, and `Get-ADGroupMember -Identity "sales"`.
2. **GPO Creation, Documentation, and Linking:**
   - Created `MSStoreBlock` in the `Group Policy Objects` container prior to linking (safer staging practice), enabled *Turn off the Store application*, and added an administrative change-control comment.
   - Linked `MSStoreBlock` to `JJStaff > Sales` and verified metadata via `Get-GPO -Name "msstoreblock"`.
3. **Pre-Deployment Simulation (Group Policy Modeling):** Ran the Group Policy Modeling Wizard simulating `OU=Sales,OU=JJStaff,DC=justjuice,DC=io` (User container + `Sales` SG) against `OU=JJComputers,DC=justjuice,DC=io` to verify `MSStoreBlock` would apply cleanly before touching production endpoints.
4. **Live Client Enforcement:** Logged into `JJ-WINCLIENT-01` as `pgibbons`, refreshed policy via `gpupdate`, verified Microsoft Store access was blocked, and confirmed session context with `whoami`.

## Operational Takeaways

- Always model new GPOs before production rollout and include clear administrative comments so future engineers understand each policy's business justification.
- Reviewing each policy's Help text is essential: leaving *Turn off the Store application* disabled or unconfigured explicitly allows Store access.

## Screenshot Checklist

Upload sanitized captures to `./images/` when exporting your Lab 8 submission screenshots:
- `01-adac-sales-group-and-user.png`: `Get-ADGroup sales`, `Get-ADUser pgibbons`, and `Get-ADGroupMember`
- `02-gpo-msstoreblock-settings-comment.png`: GPMC Settings tab showing policy enabled with comment
- `03-gpo-linked-and-get-gpo.png`: GPMC link under `Sales` OU + `Get-GPO -Name "msstoreblock"`
- `04-gpo-modeling-summary.png`: Group Policy Modeling Wizard summary confirming `MSStoreBlock` applied
- `05-winclient01-store-blocked-whoami.png`: Blocked Microsoft Store app + `whoami` as `justjuice\pgibbons`
