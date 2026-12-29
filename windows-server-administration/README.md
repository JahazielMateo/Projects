# Microsoft Windows Server Administration Portfolio (`justjuice.io`)

> **Controlled Lab Environment Notice:** All Active Directory Domain Services (AD DS), DNS, DHCP Failover, Group Policy, and Print Services deployments documented in this portfolio were engineered inside an isolated **Windows Server 2022 / Windows 11** enterprise virtualization lab (Xen / XCP-ng) as part of **Microsoft II: Administering Windows Server** at **New Brunswick Community College (NBCC), Saint John**. All lab credentials have been sanitized (`<REDACTED_LAB_PASSWORD>`) for clean portfolio publishing.

**Author:** Jahaziel Mateo  
**Credentials:** CompTIA Security+ (SY0-701) | CompTIA Network+ | (ISC)2 Certified in Cybersecurity (CC) | Microsoft SC-900 | Microsoft AZ-900 | Cisco Networking Fundamentals  
**Program:** Postgraduate Diploma in Information Technology: Cybersecurity, NBCC Saint John  
**Links:** [LinkedIn](https://www.linkedin.com/in/mateojaha) | [GitHub](https://github.com/mateojaha)

---

## Executive Index

This folder sits alongside [`../endpoint-protection/`](../endpoint-protection/) and [`../ethical-hacking/`](../ethical-hacking/) inside my central `projects` repository, showcasing core enterprise Windows Server 2022 infrastructure design, high availability, PowerShell automation, and granular Group Policy administration for the simulated **`justjuice.io`** corporate domain.

| Module | Lab Reference & Topic | Key Technologies & Cmdlets | Verified Screenshots |
| :--- | :--- | :--- | :--- |
| [01-adds-forest-and-primary-dc](./01-adds-forest-and-primary-dc/) | Lab 02: AD DS Forest Creation & Primary DC (`JJ-DC-01`) | AD DS, DNS, `Install-ADDSForest`, Server Manager, ADUC | 2 embedded |
| [02-secondary-dc-and-replication](./02-secondary-dc-and-replication/) | Lab 03: Secondary DC Promotion (`JJ-DC-02`) & Replication Health | `sysprep`, `Install-ADDSDomainController`, `dcdiag`, `repadmin`, Global Catalog | 4 embedded |
| [03-ou-design-users-and-prestaging](./03-ou-design-users-and-prestaging/) | Lab 04: OU Architecture, PowerShell Users & Computer Pre-Staging | ADUC, `New-ADOrganizationalUnit`, `New-ADUser`, `New-ADComputer` | 5 embedded |
| [04-redundant-dns-scavenging-and-bpa](./04-redundant-dns-scavenging-and-bpa/) | Lab 05: Redundant DNS, Reverse Lookup Zones, Scavenging & BPA | `Get-NetIPConfiguration`, RLZs/PTRs, Aging & Scavenging, `Invoke-BPAModel` | 8 embedded |
| [05-dhcp-scopes-backups-and-domain-join](./05-dhcp-scopes-backups-and-domain-join/) | Lab 06: AD-Authorized DHCP, Dual Scopes, Backups & Client Domain Join | DHCP Server, Scopes/Exclusions, `Backup-DhcpServer`, Domain Join | 13 embedded |
| [06-dhcp-failover-reservations-and-ptr](./06-dhcp-failover-reservations-and-ptr/) | Lab 07: Hot Standby DHCP Failover, Outage Testing, Reservations & PTR Cleanup | Hot Standby Failover, `Invoke-DhcpServerv4FailoverReplication`, `Get-NetAdapter`, DNS Cleanup | 9 embedded |
| [07-gpo-deployment-and-modeling](./07-gpo-deployment-and-modeling/) | Lab 08: ADAC PowerShell History, `MSStoreBlock` GPO & Policy Modeling | ADAC, GPMC, Group Policy Modeling Wizard, `Get-GPO`, `gpupdate` | Checklist ready |
| [08-powershell-ad-and-control-panel-gpo](./08-powershell-ad-and-control-panel-gpo/) | Lab 09: Pure PowerShell AD Provisioning & Scoped `Control Panel Block` GPO | `New-ADGroup`, `New-ADUser`, `Add-ADGroupMember`, Scoped User GPOs | Checklist ready |
| [09-granular-user-gpo-control](./09-granular-user-gpo-control/) | Lab 10: Granular Executive Control (`NoGraphingCalc` User GPO) | Surgical User Configuration GPO, GPO Commenting, `gpupdate`, `whoami` | Checklist ready |
| [10-print-and-document-services](./10-print-and-document-services/) | Lab 12: Print and Document Services & LPD Deployment | `Print-Services`, `Print-Server`, `Print-LPD-Service`, Print Management MMC | 1 embedded |

---

## Infrastructure Topology (`justjuice.io`)

The lab simulates a multi-subnet enterprise Windows environment built for redundancy, structured delegation, and operational resilience:

| Hostname | Operating System | Subnet / IPv4 | Installed Roles & Responsibilities |
| :--- | :--- | :--- | :--- |
| **`JJ-DC-01`** | Windows Server 2022 Standard | `10.10.49.144/24` | Primary Domain Controller, Global Catalog, AD-Integrated DNS (Primary) |
| **`JJ-DC-02`** | Windows Server 2022 Standard | `10.10.49.145/24` | Secondary Domain Controller, Global Catalog, Redundant DNS, Hot Standby DHCP Failover Partner |
| **`JJ-DHCP-01`** | Windows Server 2022 Standard | `172.16.1.21/24` | Member Server, Primary AD-Authorized DHCP Server (2 Subnets), Print and Document Services |
| **`JJ-WINCLIENT-01`** | Windows 11 Client | `10.10.49.2` -> `10.10.49.4` (Reserved) | Domain-joined workstation for DHCP failover testing, DNS validation, and GPO enforcement |
| **Default Gateways** | Virtual Router (`Router.justjuice.io`) | `10.10.49.1` / `172.16.1.1` | Inter-subnet routing and external lab connectivity |

---

## Core Skill Demonstrations

- **Active Directory Architecture & Redundancy:** Multi-DC forest deployment (`justjuice.io`), Global Catalog redundancy, Sysprep SID generalization, replication diagnostics (`dcdiag`, `repadmin`), structured OU hierarchy (`JJServers`, `JJStaff`, `JJComputers`), and computer account pre-staging.
- **Enterprise Networking Services (DNS & DHCP):** Cross-DC DNS ordering, dual-subnet Reverse Lookup Zones (`49.10.10.in-addr.arpa`, `1.16.172.in-addr.arpa`), static server record protection, 7-day DNS Aging & Scavenging, Microsoft Best Practices Analyzer (BPA) compliance, AD-authorized DHCP scopes with exclusions, automated backups (`Backup-DhcpServer`), and live-tested **Hot Standby DHCP Failover**.
- **PowerShell Automation & Precision Group Policy:** Transitioning from GUI consoles (ADUC/ADAC) to repeatable PowerShell provisioning (`Install-ADDSDomainController`, `New-ADOrganizationalUnit`, `New-ADUser`, `New-ADGroup`, `Add-ADGroupMember`), Group Policy Modeling pre-deployment simulation, documented GPO comments, and surgical User Configuration lockdowns (`MSStoreBlock`, `Control Panel Block`, `NoGraphingCalc`).

---

## Repository Navigation

```text
windows-server-administration/
├── .gitignore
├── README.md
├── 01-adds-forest-and-primary-dc/
├── 02-secondary-dc-and-replication/
├── 03-ou-design-users-and-prestaging/
├── 04-redundant-dns-scavenging-and-bpa/
├── 05-dhcp-scopes-backups-and-domain-join/
├── 06-dhcp-failover-reservations-and-ptr/
├── 07-gpo-deployment-and-modeling/
├── 08-powershell-ad-and-control-panel-gpo/
├── 09-granular-user-gpo-control/
└── 10-print-and-document-services/
```
