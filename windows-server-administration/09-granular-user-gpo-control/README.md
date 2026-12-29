# Module 09: Granular Executive Group Policy Control (`NoGraphingCalc`)

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 10 (*GPO Revival: Precision Control for Executives*).

## Lab Objective

Deliver surgical, least-disruptive endpoint governance for an executive user (`blumbergh`): rather than removing the entire Windows Calculator app, locate and configure a granular User Configuration Administrative Template policy (`NoGraphingCalc`) that disables only Graphing mode while preserving Standard and Scientific calculator functionality across any domain workstation.

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Target OU & Security Group** | `OU=Executives,OU=JJStaff,DC=justjuice,DC=io` / Global Security Group `Executives` |
| **Target Domain User** | Bill Lumbergh (`blumbergh@justjuice.io`), member of `Executives` SG |
| **GPO Name & Policy Path** | `NoGraphingCalc` -> `User Configuration > Administrative Templates > Windows Components > Calculator` |
| **Policy Setting** | **Allow Graphing Calculator** = `Disabled` (documented via GPO Comment) |

## Implementation Summary

1. **AD Environment Preparation:** Created the `Executives` Global Security Group and `blumbergh` account inside `JJStaff > Executives` and verified membership with `Get-ADGroup`, `Get-ADUser`, and `Get-ADGroupMember`.
2. **Independent Policy Discovery & Documentation:** Located `Allow Graphing Calculator` under `Windows Components/Calculator`, set it to **Disabled** inside `NoGraphingCalc` linked to `Executives`, added the administrative comment, and verified under the GPMC Settings tab.
3. **Client-Side Enforcement Verification:** Logged into `JJ-WINCLIENT-01` as `justjuice\blumbergh`, refreshed policy with `gpupdate`, verified Graphing mode appeared greyed out in Windows Calculator while Standard and Scientific modes remained usable, and confirmed context with `whoami`.

## Architectural Distinction

Whereas Modules 07 and 08 blocked entire applications (`Microsoft Store`, `Control Panel`), Module 09 enforces **feature-level surgical control** inside an application under **User Configuration**, so the restriction follows the executive across workstations without interrupting core work or impacting other users sharing the PC.

## Verified Lab Evidence

### Figure 1: PowerShell Get-ADGroup executives confirming Executives Global Security Group
![PowerShell Get-ADGroup executives confirming Executives Global Security Group](./images/01-get-adgroup-executives.png)

### Figure 2: PowerShell Get-ADUser blumbergh confirming Bill Lumbergh in Executives OU
![PowerShell Get-ADUser blumbergh confirming Bill Lumbergh in Executives OU](./images/02-get-aduser-blumbergh.png)

### Figure 3: PowerShell Get-ADGroupMember confirming blumbergh membership in Executives SG
![PowerShell Get-ADGroupMember confirming blumbergh membership in Executives SG](./images/03-get-adgroupmember-executives.png)

### Figure 4: GPMC Settings tab showing Allow Graphing Calculator set to Disabled with documentation comment
![GPMC Settings tab showing Allow Graphing Calculator set to Disabled with documentation comment](./images/04-gpo-nographingcalc-settings-comment.png)

### Figure 5: Windows Calculator showing Graphing mode disabled while Standard/Scientific remain active for justjuice\blumbergh
![Windows Calculator showing Graphing mode disabled while Standard/Scientific remain active for justjuice\blumbergh](./images/05-blumbergh-graphing-disabled-whoami.png)
