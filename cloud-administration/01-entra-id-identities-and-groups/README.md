# Module 01: Managing Microsoft Entra ID Identities and B2B Collaboration

> **Lab Reference:** Cloud II: Introduction to Public Cloud, Lab Report #1 / Lab #1 (*Manage Entra ID Identities*, Score: **100%**).

## Lab Objective

Provision internal cloud identities and external B2B guest accounts in Microsoft Entra ID, organize users into role-ready security groups (`IT Lab Administrators`), and verify guest invitation redemption and tenant access.

## Environment Specifics

| Component | Configuration |
| :--- | :--- |
| **Entra ID Tenant** | `First AAD` (`firstaad58234812.onmicrosoft.com`, temporary lab tenant) |
| **Security Group** | `IT Lab Administrators` |
| **Members Validated** | Internal user `az104-user1` and external B2B guest `Jmateo` (`<REDACTED_EMAIL>`) |

## Implementation Summary

1. **User & B2B Guest Provisioning:** Created internal user `az104-user1` and invited an external user (`Jmateo`) via Entra ID B2B collaboration.
2. **Invitation Redemption:** Accepted the Microsoft Entra organization invitation and confirmed active sign-in within the My Account portal showing the `IT Lab Administrator` title.
3. **Group Membership Governance:** Created the `IT Lab Administrators` security group and verified both internal and external accounts as direct members so downstream RBAC permissions follow group-based best practices rather than direct individual assignment.

## Security & Governance Takeaways

- Assigning permissions to Entra ID security groups rather than individual users simplifies onboarding/offboarding and reduces privilege creep.
- Auditing B2B guest accounts and restricting guest invite settings prevents unintended external exposure.

## Verified Lab Evidence

> **Privacy Note:** Screenshots `01` through `03` below include an email address used during the B2B guest invitation lab. Keep the repository **Private** or blur/crop that address before publishing publicly (see `../SECURITY_SANITIZATION_CHECKLIST.md`).

### Figure 1: External B2B guest user logged into Microsoft My Account portal as IT Lab Administrator
![External B2B guest user logged into Microsoft My Account portal as IT Lab Administrator](./images/01-entra-external-guest-portal.png)

### Figure 2: Microsoft Entra ID B2B organization invitation from First AAD tenant
![Microsoft Entra ID B2B organization invitation from First AAD tenant](./images/02-entra-b2b-invitation-email.png)

### Figure 3: Microsoft Entra ID IT Lab Administrators security group showing internal and external guest members
![Microsoft Entra ID IT Lab Administrators security group showing internal and external guest members](./images/03-entra-it-lab-admins-group.png)
