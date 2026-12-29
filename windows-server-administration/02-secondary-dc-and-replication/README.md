# Module 02: Secondary Domain Controller Promotion and AD Replication Health

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 3 (*Domaining Around the Block*).

## Lab Objective

Eliminate single-point-of-failure risk in `justjuice.io` by provisioning a dedicated domain administrator account (`nnetware`), generalizing a cloned Windows Server 2022 VM (`JJ-DC-02`) with Sysprep, promoting it to a redundant Global Catalog Domain Controller via PowerShell, and proving zero-error Active Directory replication.

## Environment Specifics

| Parameter | Configuration |
| :--- | :--- |
| **Primary DC** | `JJ-DC-01` (`10.10.49.144`) |
| **Secondary DC** | `JJ-DC-02` (`10.10.49.145`, Primary DNS pointed to `10.10.49.144` pre-promotion) |
| **Delegated Admin Account** | `justjuice\nnetware` (Member of Domain Admins, replacing built-in Administrator for daily operations) |
| **Verification Tools** | `sysprep.exe`, `Install-ADDSDomainController`, `dcdiag`, `repadmin /showrepl`, `repadmin /replsum` |

## Implementation Summary

1. **Pre-Change Health Baseline:** Audited `JJ-DC-01` using `dcdiag /v`, `repadmin /showrepl`, and `repadmin /replsum` before expanding the forest.
2. **Operational Security & SID Generalization:**
   - Created `nnetware` in Domain Admins to follow least-reliance on the built-in Administrator account.
   - Executed `C:\Windows\System32\Sysprep\sysprep.exe` (Generalize) on `JJ-DC-02` to assign a unique Security Identifier (SID) prior to domain promotion.
3. **PowerShell Domain Controller Promotion:** Pointed `JJ-DC-02` primary DNS to `10.10.49.144` and promoted via PowerShell with integrated DNS and Global Catalog:
   ```powershell
   Install-ADDSDomainController `
     -InstallDns `
     -Credential (Get-Credential "justjuice\nnetware") `
     -DomainName "justjuice.io" `
     -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<REDACTED_LAB_PASSWORD>" -Force)
   ```
4. **Post-Promotion Replication Verification:**
   - Confirmed both `JJ-DC-01` and `JJ-DC-02` appeared in the `Domain Controllers` OU with DC Type set to **GC** (Global Catalog).
   - Validated clean `dcdiag` partition tests (`DomainDnsZones`, `Schema`, `Configuration`, `justjuice`, `LocatorCheck`, `Intersite`).
   - Verified `repadmin /showrepl` (all 5 inbound RPC partitions succeeding from `JJ-DC-01`) and `repadmin /replsum` (`0/5` failures, `0%` error across both DCs).

## Operational Takeaways

- Always run `dcdiag` and `repadmin` both before and after introducing a new Domain Controller; broken replication does not self-heal.
- Using named Domain Admin accounts (`nnetware`) provides accountability and auditability over the default built-in Administrator account.

## Verified Lab Evidence

### Figure 1: ADUC Domain Controllers OU confirming JJ-DC-01 and JJ-DC-02 both operating as Global Catalog (GC) servers
![ADUC Domain Controllers OU confirming JJ-DC-01 and JJ-DC-02 both operating as Global Catalog (GC) servers](./images/01-aduc-domain-controllers-gc.png)

### Figure 2: dcdiag output confirming partition checks, LocatorCheck, and Intersite tests passed on JJ-DC-02
![dcdiag output confirming partition checks, LocatorCheck, and Intersite tests passed on JJ-DC-02](./images/02-dcdiag-health-check.png)

### Figure 3: repadmin /showrepl confirming successful RPC inbound replication across all 5 AD partitions from JJ-DC-01
![repadmin /showrepl confirming successful RPC inbound replication across all 5 AD partitions from JJ-DC-01](./images/03-repadmin-showrepl.png)

### Figure 4: repadmin /replsum verifying 0/5 replication failures across JJ-DC-01 and JJ-DC-02
![repadmin /replsum verifying 0/5 replication failures across JJ-DC-01 and JJ-DC-02](./images/04-repadmin-replsum.png)
