# Module 01: AD DS Forest Creation and Primary Domain Controller

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 2 (*One Domain to Rule Them All*).

## Lab Objective

Transform a standalone Windows Server 2022 host (`JJ-DC-01`) into the primary Domain Controller and DNS server for a brand-new Active Directory forest (`justjuice.io`), validating domain identity, NetBIOS naming, DNS loopback configuration, and post-promotion account behavior.

## Environment Specifics

| Parameter | Configuration |
| :--- | :--- |
| **Server Hostname** | `JJ-DC-01` (Windows Server 2022 Standard) |
| **IPv4 Address / Gateway** | `10.10.49.144/24` / Gateway `10.10.49.1` |
| **Forest & Root Domain** | `justjuice.io` (NetBIOS: `JUSTJUICE`, Functional Level: Windows Server 2016) |
| **Roles Configured** | Active Directory Domain Services (AD DS) + DNS Server |

## Implementation Summary

1. **Pre-Promotion Verification:** Verified static IPv4 configuration, hostname (`JJ-DC-01`, as renaming a Domain Controller after promotion is unsupported in production), Remote Desktop access, and Atlantic Time (`UTC-04:00`).
2. **Forest Promotion:** Promoted `JJ-DC-01` via Server Manager Post-Deployment Configuration (equivalent PowerShell automation command):
   ```powershell
   Install-ADDSForest `
     -DomainName "justjuice.io" `
     -DomainMode WinThreshold `
     -DomainNetbiosName "JUSTJUICE"
   ```
3. **DNS and Account Architecture Validation:**
   - Confirmed expected first-DC DNS delegation warning and verified primary DNS transitioned to `127.0.0.1` post-promotion.
   - Confirmed that upon DC promotion, local SAM user accounts are removed from the server and the local Administrator becomes the Domain Administrator.
   - Verified `JJ-DC-01` inside `justjuice.io` via Server Manager and Active Directory Users and Computers (ADUC).

## Operational Takeaways

- **AD DS and DNS Coupling:** Active Directory depends on DNS SRV records for domain discovery, Kerberos authentication, and Group Policy processing.
- **Permanent Naming Decisions:** Hostname and NetBIOS domain names must be locked down prior to promotion to avoid complex migration or rebuild work.

## Verified Lab Evidence

### Figure 1: Server Manager Local Server properties confirming JJ-DC-01 promoted to justjuice.io (10.10.49.144)
![Server Manager Local Server properties confirming JJ-DC-01 promoted to justjuice.io (10.10.49.144)](./images/01-jj-dc-01-server-manager.png)

### Figure 2: Active Directory Users and Computers showing the initialized justjuice.io domain containers
![Active Directory Users and Computers showing the initialized justjuice.io domain containers](./images/02-aduc-domain-structure.png)
