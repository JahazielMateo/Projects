# Module 02: Azure Subscriptions, Management Groups, and RBAC Auditing

> **Lab Reference:** Cloud II: Introduction to Public Cloud, Lab Report #1 / Lab #2 (*Manage Subscriptions and RBAC*, Score: **100%**).

## Lab Objective

Implement hierarchical access control in Microsoft Azure by organizing subscriptions under a Management Group, assigning least-privilege **Virtual Machine Contributor** access to a security group (`IT Helpdesk`) using time-bound eligibility, authoring a custom role definition, and auditing all RBAC changes in the Azure Activity Log.

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Management Group** | `az104-mg158236326` |
| **Assigned Group & Role** | `IT Helpdesk` -> `Virtual Machine Contributor` (Eligible time-bound) |
| **Audited Operations** | `Create or update custom role definition`, `Write Role eligibility schedule request`, `Create role assignment` |

## Implementation Summary

1. **Group-Based RBAC Architecture:** Confirmed best-practice principle of assigning Azure RBAC roles to security groups (`IT Helpdesk`) rather than individual user accounts.
2. **Management Group Role Assignment:** Assigned `Virtual Machine Contributor` at the Management Group scope with time-bound eligibility, demonstrating Just-In-Time (JIT) / Privileged Identity Management principles that reduce standing privileges.
3. **Activity Log Governance Audit:** Filtered the Management Group Activity Log to confirm successful execution and initiator tracking for custom role definitions, eligibility schedules, and role assignments.

## Security & Governance Takeaways

- Applying RBAC at the Management Group level ensures consistent inheritance across multiple child subscriptions.
- Filtering Azure Activity Logs (or forwarding them to Microsoft Sentinel / Log Analytics) provides tamper-evident accountability for every privilege change.

## Verified Lab Evidence

### Figure 1: Management group IAM role assignment granting IT Helpdesk eligible time-bound Virtual Machine Contributor access
![Management group IAM role assignment granting IT Helpdesk eligible time-bound Virtual Machine Contributor access](./images/01-management-group-rbac-assignment.png)

### Figure 2: Azure Activity Log auditing custom role definition, role eligibility schedule request, and role assignment operations
![Azure Activity Log auditing custom role definition, role eligibility schedule request, and role assignment operations](./images/02-activity-log-rbac-audit.png)
