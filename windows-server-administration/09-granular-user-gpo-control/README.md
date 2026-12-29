# Module 09: Granular Executive Group Policy Control (`NoGraphingCalc`)

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 10 (*GPO Revival: Precision Control for Executives*).

## Lab Objective

Demonstrate surgical, least-disruptive endpoint governance for an executive VIP user (`blumbergh`): rather than removing the entire Windows Calculator application, locate and enable a granular User Configuration Administrative Template policy (`NoGraphingCalc`) that disables only Graphing mode while keeping standard Calculator functionality intact across any domain workstation where the user signs in.

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Target OU & Security Group** | `OU=Executives,OU=JJStaff,DC=justjuice,DC=io` / Global Security Group `Executives` |
| **Target Domain User** | Bill Lumbergh (`blumbergh`), member of `Executives` SG |
| **GPO Name & Link** | `NoGraphingCalc` linked to `JJStaff > Executives` |
| **Policy Scope** | **User Configuration** (follows the user across workstations without affecting other users on the same PC) |

## Implementation Workflow

1. **AD Environment Preparation:** Created the `Executives` Global Security Group and `blumbergh` user account inside `JJStaff > Executives` and added `blumbergh` to `Executives`. Verified with `Get-ADGroup executives`, `Get-ADUser blumbergh`, and `Get-ADGroupMember -Identity "executives"`.
2. **Independent Policy Discovery & Documentation:**
   - Searched `User Configuration > Administrative Templates` inside Group Policy Management Editor to locate the granular Windows Calculator graphing restriction (`Allow graphing calculator` = Disabled / blocked).
   - Configured the setting inside `NoGraphingCalc`, documented the business purpose and date in the GPO comment field, and verified visibility under the GPMC **Settings** tab.
3. **Client-Side Verification (`JJ-WINCLIENT-01`):**
   - Signed in as `blumbergh`, refreshed policies with `gpupdate`, launched Windows Calculator to verify Graphing mode was unavailable while Standard/Scientific modes remained usable, and verified identity via `whoami`.

## Architectural Distinction: Granular Feature Control vs. Broad App Lockdowns

Unlike Labs 8 (`MSStoreBlock`) and 9 (`Control Panel Block`), which blocked entire applications or administrative consoles for departmental groups, Lab 10 applies a **surgical feature-level restriction** inside a single application. Because it is configured under **User Configuration** and linked to `JJStaff > Executives`, the restriction follows the executive across any domain-joined PC without degrading productivity or impacting non-executive users sharing the same hardware.

## Screenshot Checklist

Upload sanitized captures to `./images/` when exporting your Lab 10 submission screenshots:
- `01-executives-group-user-member.png`: `Get-ADGroup executives`, `Get-ADUser blumbergh`, and `Get-ADGroupMember`
- `02-gpo-nographingcalc-settings-comment.png`: GPMC Settings tab showing policy configured with comment
- `03-blumbergh-calc-graphing-blocked-whoami.png`: Windows Calculator with Graphing mode disabled + `whoami` as `justjuice\blumbergh`
