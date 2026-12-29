# Module 14 (Capstone): Incident Recovery, Remote RSOP, and Fine-Grained Password Policies

> **Capstone Reference:** Microsoft II: Administering Windows Server Final Project (*Just Juice Got Juice Jacked!*, Score: **100% / 14 of 14** rubric across Document Organization, Grammar, Professional Look, Critical Thinking, and Deep Dive Analysis). All lab passwords are sanitized as `<REDACTED_LAB_PASSWORD>`.

## Capstone Scenario and Objectives

Following a simulated security breach that compromised member server `JJ-DHCP-01` while `JJ-DC-01` and `JJ-DC-02` remained intact, this capstone executed a three-part production recovery and security hardening engagement:

1. **Method of Procedure (MOP) Server Rebuild:** Safely strip compromised roles, demote and purge stale Active Directory metadata for `JJ-DHCP-01`, reassign static networking (`10.10.49.126/24`), rejoin `justjuice.io`, reinstall and re-authorize DHCP, DNS, and Print/LPD Services, rebuild `JJ 10.10.49.x Scope` with exclusions and options, and verify active client leasing on `JJ-WINCLIENT-01`.
2. **Remote Group Policy Results (RSOP) via Starter GPO Firewall Rules:** Diagnose remote WMI/RPC failure (`The RPC server is unavailable`), deploy a Starter-GPO-derived policy (`GPRFirewallGPO`) linked to `JJComputers` to open the four required Windows Firewall inbound rules, and capture live RSOP data from the Domain Controller for `justjuice\pgibbons`.
3. **Fine-Grained Password Policies (FGPP):** Implement stricter password and lockout controls for privileged accounts in ADAC without altering the domain-wide Default Domain Policy, then validate resultant policy application via PowerShell (`Get-ADUserResultantPasswordPolicy` and `Get-ADFineGrainedPasswordPolicy`).

---

## Part 1: Illustrated Server Recovery MOP (`JJ-DHCP-01`)

| Phase | Recovery Actions Executed |
| :--- | :--- |
| **1. Decommission & Metadata Cleanup** | Removed `DHCP Server`, `DNS Server`, `Print Server`, and `LPD Service` roles; demoted server membership to `WORKGROUP`; deleted stale `JJ-DHCP-01` computer metadata in ADUC on `JJ-DC-01`. |
| **2. Clean Network & Domain Rejoin** | Configured static IPv4 (`10.10.49.126/24`, Gateway `10.10.49.1`, DNS `10.10.49.144` & `10.10.49.145`); rejoined `justjuice.io` using delegated admin `nnetware`. |
| **3. Role Restoration & Authorization** | Reinstalled `DHCP Server`, `DNS Server`, `Print and Document Services` (`Print Server` + `LPD Service`), and RSAT tools; re-authorized `JJ-DHCP-01` in AD DS. |
| **4. Scope Rebuild & Validation** | Rebuilt `JJ 10.10.49.x Scope` (`10.10.49.1` to `10.10.49.225 /24`), excluded `.1`, `.126`, and `.140-.160`, configured Router/DNS/Domain options, and confirmed `JJ-WINCLIENT-01` leased `10.10.49.4`. |

---

## Part 2: Remote Group Policy Results (RSOP) & Starter GPO Firewall Analysis

Attempting to run the **Group Policy Results Wizard** from a DC against `JJ-WINCLIENT-01` initially failed with `The RPC server is unavailable`. Creating `GPRFirewallGPO` from Microsoft's built-in **Group Policy Reporting Firewall Ports** Starter GPO and linking it to `JJComputers` automatically opened the four required Windows Defender Firewall inbound rules:

1. `Remote Event Log Management (NP-In)` *(uses TCP port `445`)*
2. `Remote Event Log Management (RPC)`
3. `Remote Event Log Management (RPC-EPMAP)`
4. `Windows Management Instrumentation (WMI-In)`

After running `gpupdate` on `JJ-WINCLIENT-01`, the Group Policy Results Wizard succeeded remotely and confirmed live **Applied GPOs** for `justjuice\pgibbons` (`Default Domain Policy`, `GPRFirewallGPO`, `LocalAdminGPO` under Computer Configuration; `MSStoreBlock` and `SalesPrint` under User Configuration).

---

## Part 3: Fine-Grained Password Policies (FGPP) in ADAC

Because the Default Domain Policy enforced only a 7-character minimum domain-wide, a stronger **Password Settings Object (PSO)** was configured inside ADAC (`Password Settings Container`):

| FGPP Parameter | Initial User Scope (`EAndersonPWPolicy`) | Updated Group Scope (`DomainAdminPWPolicy`) |
| :--- | :--- | :--- |
| **Target Principal** | `CN=Elliot Alderson,CN=Users,DC=justjuice,DC=io` (`ealderson`) | `CN=Domain Admins,CN=Users,DC=justjuice,DC=io` |
| **Precedence** | `1` | `1` |
| **Minimum Length / Complexity** | `10` characters / Complexity `True` / Reversible Encryption `False` | `10` characters / Complexity `True` / Reversible Encryption `False` |
| **Password History & Age** | History `24`, Min Age `1 day`, Max Age `42 days` | History `24`, Min Age `1 day`, Max Age `42 days` |
| **Account Lockout Policy** | Threshold `3` attempts, Observation Window `15 min`, Duration `15 min` | Threshold `3` attempts, Observation Window `15 min`, Duration `15 min` |

Validated both phases via PowerShell:
```powershell
Get-ADUserResultantPasswordPolicy -Identity ealderson
Get-ADFineGrainedPasswordPolicy -Identity "DomainAdminPWPolicy" -Properties AppliesTo, Description
```

## Verified Lab Evidence

### Figure 1: MOP Phase 1: Removing compromised DHCP Server and DNS Server roles on JJ-DHCP-01
![MOP Phase 1: Removing compromised DHCP Server and DNS Server roles on JJ-DHCP-01](./images/01-mop-remove-dhcp-dns-roles.png)

### Figure 2: MOP Phase 1: Removing Print Server and LPD Service roles prior to clean rebuild
![MOP Phase 1: Removing Print Server and LPD Service roles prior to clean rebuild](./images/02-mop-remove-print-services.png)

### Figure 3: MOP Phase 1: Demoting server to workgroup prior to Active Directory metadata cleanup
![MOP Phase 1: Demoting server to workgroup prior to Active Directory metadata cleanup](./images/03-mop-force-demotion.png)

### Figure 4: MOP Phase 1: Cleaning stale JJ-DHCP-01 object metadata in ADUC on JJ-DC-01
![MOP Phase 1: Cleaning stale JJ-DHCP-01 object metadata in ADUC on JJ-DC-01](./images/04-mop-aduc-metadata-cleanup.png)

### Figure 5: MOP Phase 2: Assigning rebuilt static IP 10.10.49.126/24 with DNS pointing to JJ-DC-01 (.144) and JJ-DC-02 (.145)
![MOP Phase 2: Assigning rebuilt static IP 10.10.49.126/24 with DNS pointing to JJ-DC-01 (.144) and JJ-DC-02 (.145)](./images/05-mop-static-ipv4-10-10-49-126.png)

### Figure 6: MOP Phase 2: Rejoining rebuilt JJ-DHCP-01 to the justjuice.io domain using nnetware
![MOP Phase 2: Rejoining rebuilt JJ-DHCP-01 to the justjuice.io domain using nnetware](./images/06-mop-rejoin-justjuice-domain.png)

### Figure 7: MOP Phase 3: Reinstalling DHCP Server, DNS Server, and Print and Document Services roles
![MOP Phase 3: Reinstalling DHCP Server, DNS Server, and Print and Document Services roles](./images/07-mop-reinstall-dhcp-dns-print.png)

### Figure 8: MOP Phase 3: Re-authorizing JJ-DHCP-01 in Active Directory via Post-Install Configuration Wizard
![MOP Phase 3: Re-authorizing JJ-DHCP-01 in Active Directory via Post-Install Configuration Wizard](./images/08-mop-dhcp-authorization.png)

### Figure 9: MOP Phase 4: Rebuilding JJ 10.10.49.x Scope address pool (10.10.49.1 to 10.10.49.225 /24)
![MOP Phase 4: Rebuilding JJ 10.10.49.x Scope address pool (10.10.49.1 to 10.10.49.225 /24)](./images/09-mop-dhcp-scope-range.png)

### Figure 10: MOP Phase 4: Excluding gateway (.1), rebuilt DHCP server (.126), and static server range (.140 to .160)
![MOP Phase 4: Excluding gateway (.1), rebuilt DHCP server (.126), and static server range (.140 to .160)](./images/10-mop-dhcp-scope-exclusions.png)

### Figure 11: MOP Phase 4: Verified Scope Options (Router 10.10.49.1, DNS Servers, Domain justjuice.io)
![MOP Phase 4: Verified Scope Options (Router 10.10.49.1, DNS Servers, Domain justjuice.io)](./images/11-mop-dhcp-scope-options.png)

### Figure 12: MOP Verification: JJ-WINCLIENT-01 actively leasing 10.10.49.4 from rebuilt JJ-DHCP-01
![MOP Verification: JJ-WINCLIENT-01 actively leasing 10.10.49.4 from rebuilt JJ-DHCP-01](./images/12-mop-dhcp-active-lease-restored.png)

### Figure 13: Group Policy Results (RSOP) confirming GPRFirewallGPO and Computer Configuration applied on JJ-WINCLIENT-01
![Group Policy Results (RSOP) confirming GPRFirewallGPO and Computer Configuration applied on JJ-WINCLIENT-01](./images/13-rsop-gp-results-computer-config.png)

### Figure 14: Group Policy Results (RSOP) confirming MSStoreBlock and SalesPrint applied for justjuice\pgibbons
![Group Policy Results (RSOP) confirming MSStoreBlock and SalesPrint applied for justjuice\pgibbons](./images/14-rsop-gp-results-user-config.png)

### Figure 15: PowerShell Get-ADUserResultantPasswordPolicy -Identity ealderson verifying EAndersonPWPolicy (10-char min, 3-attempt lockout)
![PowerShell Get-ADUserResultantPasswordPolicy -Identity ealderson verifying EAndersonPWPolicy (10-char min, 3-attempt lockout)](./images/15-fgpp-ealderson-resultant-policy.png)

### Figure 16: PowerShell Get-ADFineGrainedPasswordPolicy confirming DomainAdminPWPolicy applied to CN=Domain Admins
![PowerShell Get-ADFineGrainedPasswordPolicy confirming DomainAdminPWPolicy applied to CN=Domain Admins](./images/16-fgpp-domainadminpwpolicy.png)
