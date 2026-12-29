# Microsoft Azure Cloud Administration Portfolio (AZ-104 Track)

> **Controlled Sandbox Notice:** All identity, governance, virtual networking, intersite peering, and traffic-management labs documented in this folder were deployed inside temporary, authorized **Microsoft Azure (MSLearn / LODS)** sandbox subscriptions as part of **Cloud II: Introduction to Public Cloud** at **New Brunswick Community College (NBCC), Saint John** (both Lab Reports scored **100%**). All tenant names, subscription IDs, and public IPs belonged to ephemeral lab environments decommissioned immediately upon completion.

**Author:** Jahaziel Mateo  
**Credentials:** CompTIA Security+ (SY0-701) | CompTIA Network+ | (ISC)2 Certified in Cybersecurity (CC) | Microsoft SC-900 | Microsoft AZ-900 | Cisco Networking Fundamentals  
**Program:** Postgraduate Diploma in Information Technology: Cybersecurity, NBCC Saint John  
**Links:** [LinkedIn](https://www.linkedin.com/in/mateojaha) | [GitHub](https://github.com/mateojaha)

---

## Executive Index

This folder sits alongside [`../endpoint-protection/`](../endpoint-protection/), [`../ethical-hacking/`](../ethical-hacking/), and [`../windows-server-administration/`](../windows-server-administration/) inside my central `projects` repository, covering hands-on **Azure Administrator (AZ-104)** identity governance, network security, connectivity troubleshooting, and Layer 4 / Layer 7 traffic engineering (**21 verified screenshots** across 6 modules).

| Module | Lab Reference & Topic | Key Azure Services & Controls | Verified Result |
| :--- | :--- | :--- | :--- |
| [01-entra-id-identities-and-groups](./01-entra-id-identities-and-groups/) | Lab Report 1 / Lab #1: Manage Microsoft Entra ID Identities | Entra ID B2B External Guests, Security Groups (`IT Lab Administrators`) | 100% (3 screenshots) |
| [02-subscriptions-management-groups-rbac](./02-subscriptions-management-groups-rbac/) | Lab Report 1 / Lab #2: Manage Subscriptions & RBAC | Management Groups, Custom RBAC, Time-Bound Role Eligibility, Activity Log | 100% (2 screenshots) |
| [03-azure-policy-tags-and-locks](./03-azure-policy-tags-and-locks/) | Lab Report 1 / Lab #3: Manage Governance via Azure Policy | Azure Policy (`Deny` & `Modify` Tag Inheritance), `CanNotDelete` Resource Locks | 100% (5 screenshots) |
| [04-virtual-networking-nsgs-and-private-dns](./04-virtual-networking-nsgs-and-private-dns/) | Lab Report 2 / Lab #5: Implement Virtual Networking | VNets, Subnetting (5-IP Azure Reservation), NSGs, ASGs (`ASG-WEB`), Private DNS | 100% (5 screenshots) |
| [05-intersite-connectivity-and-network-watcher](./05-intersite-connectivity-and-network-watcher/) | Lab Report 2 / Lab #6: Implement Intersite Connectivity | VNet Peering, Azure Network Watcher Connection Troubleshoot, `Test-NetConnection` | 100% (2 screenshots) |
| [06-load-balancer-and-application-gateway](./06-load-balancer-and-application-gateway/) | Lab Report 2 / Lab #7: Implement Traffic Management | Azure Load Balancer (Layer 4), Azure Application Gateway (Layer 7 Path Routing) | 100% (4 screenshots) |

---

## Core Cloud Skill Demonstrations

- **Identity & Governance (Zero Trust Foundation):** Provisioning Entra ID users, external B2B guest access, group-based RBAC assignments at Management Group scope, time-bound role eligibility, Activity Log auditing, preventative Azure Policy guardrails (`RequestDisallowedByPolicy`), automated tag inheritance, and delete-protection resource locks.
- **Cloud Network Architecture & Micro-Segmentation:** Designing segmented multi-VNet address spaces (`10.20.0.0/16`, `10.30.0.0/16`), applying Application Security Groups (`ASG-WEB`) inside Network Security Groups (`myNSGSecure`), overriding default Azure Internet egress (`DenyInternetOutbound`), and managing internal resolution with Azure Private DNS (`private.contoso.com`).
- **Diagnostics & Resilient Traffic Engineering:** Diagnosing cross-VNet NSG and routing failures via Azure Network Watcher, validating intersite TCP connectivity via Run Command PowerShell, load-balancing web tiers at Layer 4 (Azure Load Balancer), and configuring URL path-based routing (`/image/`, `/video/`) at Layer 7 (Azure Application Gateway).

---

## Repository Navigation

```text
cloud-administration/
├── .gitignore
├── README.md
├── SECURITY_SANITIZATION_CHECKLIST.md
├── 01-entra-id-identities-and-groups/
├── 02-subscriptions-management-groups-rbac/
├── 03-azure-policy-tags-and-locks/
├── 04-virtual-networking-nsgs-and-private-dns/
├── 05-intersite-connectivity-and-network-watcher/
└── 06-load-balancer-and-application-gateway/
```
