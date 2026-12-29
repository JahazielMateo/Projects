# Module 03: Cloud Governance with Azure Policy, Tag Inheritance, and Resource Locks

> **Lab Reference:** Cloud II: Introduction to Public Cloud, Lab Report #1 / Lab #3 (*Manage Governance via Azure Policy*, Score: **100%**).

## Lab Objective

Enforce automated cloud compliance and accidental-deletion protection by deploying preventative **Azure Policy** guardrails at the resource group scope, verifying `Deny` enforcement on non-compliant deployments, automating tag inheritance (`Cost Center: 000`), and applying a **CanNotDelete** Resource Lock.

## Environment Specifics

| Governance Control | Scope & Configuration |
| :--- | :--- |
| **Policy Scope Supported** | Management Group, Subscription, and Resource Group (not RBAC roles) |
| **Preventative Policy** | `Require Cost Center tag` (`Deny` effect) tested on `az104-rg2` |
| **Automated Tag Inheritance** | Inherit `Cost Center: 000` from `az104-rg2` onto child storage account `klkstorage` (East US, RA-GRS) |
| **Deletion Protection** | `CanNotDelete` Resource Lock applied to `az104-rg2` |

## Implementation Summary

1. **Preventative Compliance (`Deny` Effect):** Attempted to deploy an untagged storage account (`jstorage`) inside `az104-rg2`; Azure Resource Manager rejected the deployment during validation with error `RequestDisallowedByPolicy`.
2. **Automated Tag Inheritance (`Modify` Effect):** Configured a tag-inheritance policy applying `Cost Center: 000` from resource group `az104-rg2` to child resources, deployed `klkstorage`, and verified the inherited tag on both the Tags blade and Overview blade.
3. **Resource Lock Validation:** Applied a Delete Resource Lock to `az104-rg2`, attempted to delete the resource group, and confirmed Azure blocked the operation (`Delete resource group az104-rg2 failed: The resource group az104-rg2 is locked and can't be deleted`).

## Security & Governance Takeaways

- Azure Policy acts as a preventative guardrail during deployment, while Resource Locks protect production resource groups even from users with Contributor or Owner RBAC roles until the lock is explicitly removed.
- Consistent `Cost Center` tagging enables accurate FinOps cost allocation and compliance reporting.

## Verified Lab Evidence

### Figure 1: Azure Policy enforcement blocking untagged storage account creation (Code: RequestDisallowedByPolicy)
![Azure Policy enforcement blocking untagged storage account creation (Code: RequestDisallowedByPolicy)](./images/01-azure-policy-block-untagged-storage.png)

### Figure 2: Azure Tags list view confirming Cost Center: 000 applied to resource group az104-rg2
![Azure Tags list view confirming Cost Center: 000 applied to resource group az104-rg2](./images/02-tag-inheritance-resource-list.png)

### Figure 3: Storage account klkstorage Tags blade verifying automatic inheritance of Cost Center: 000
![Storage account klkstorage Tags blade verifying automatic inheritance of Cost Center: 000](./images/03-storage-account-inherited-tag.png)

### Figure 4: Storage account klkstorage Overview confirming East US RA-GRS deployment with inherited Cost Center tag
![Storage account klkstorage Overview confirming East US RA-GRS deployment with inherited Cost Center tag](./images/04-storage-account-overview-tags.png)

### Figure 5: CanNotDelete Resource Lock blocking deletion of resource group az104-rg2
![CanNotDelete Resource Lock blocking deletion of resource group az104-rg2](./images/05-resource-lock-delete-blocked.png)
