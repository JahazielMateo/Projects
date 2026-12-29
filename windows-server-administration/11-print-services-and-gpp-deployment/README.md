# Module 11: Centralized Print Services, Access Controls, and GPP Item-Level Targeting

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 12 (*Just Juice Prints?*).

## Lab Objective

Deploy centralized enterprise print management (`Print-Server` and `Print-LPD-Service`), provision department-specific shared printers (`SalesPrinter1` and `ExecutivesPrinter1`), enforce granular security permissions (`Manage documents`) and business-hours printing schedules, and automate zero-touch client deployment using **Group Policy Preferences (GPP)** with **Run in logged-on user's security context** and **Item-Level Targeting**.

## Environment Specifics

| Printer Share | Target Security Group | Access Control / Permissions | Availability Schedule | GPP Deployment Action |
| :--- | :--- | :--- | :--- | :--- |
| **`SalesPrinter1`** | `JUSTJUICE\Sales` (`pgibbons`) | Standard Print permission | Business Hours (`8:30 AM` to `6:30 PM`) | `Update` (User context + Item-Level Targeting) |
| **`ExecutivesPrinter1`** | `JUSTJUICE\Executives` (`blumbergh`) | `Print` + `Manage documents` (Allow) | 24/7 Always Available (`12:00 AM` to `12:00 AM`) | `Update` (User context + Item-Level Targeting) |

## Implementation Summary

1. **Print and Document Services Role Installation:** Installed `Print-Services`, `Print-Server`, `Print-LPD-Service` (for Unix/Linux LPD interoperability), and `RSAT-Print-Services` (intentionally excluding Internet Printing / IIS to minimize attack surface) and confirmed via `Get-WindowsFeature`.
2. **Driver & Shared Printer Configuration:** Installed the `Generic / Text Only` driver in Print Management MMC and created `SalesPrinter1` and `ExecutivesPrinter1` with structured location and change-control comments.
3. **Delegated Permissions & Availability Windows:**
   - Added `JUSTJUICE\Executives` to `ExecutivesPrinter1` Security properties with **Manage documents** enabled so executives can manage their own print queues.
   - Restricted `SalesPrinter1` on the Advanced tab to `8:30 AM - 6:30 PM` while keeping `ExecutivesPrinter1` available 24/7.
4. **GPP Shared Printer Deployment & Client Validation:**
   - Configured `Sales Print` and `Executives Printer` GPPs under `User Configuration > Preferences > Control Panel Settings > Printers` using **Update** action, **Run in logged-on user's security context** (critical because the local SYSTEM account cannot map user-scoped shared network printers), and Security Group Item-Level Targeting.
   - Verified automatic deployment and exact schedule enforcement on `JJ-WINCLIENT-01` for both `pgibbons@justjuice.io` and `blumbergh@justjuice.io`.

## Operational Takeaways

- Group Policy Preferences with Item-Level Targeting deliver dynamic resources cleanly without proliferating unnecessary OUs.
- Enabling *Run in logged-on user's security context* is mandatory for shared printer GPPs; otherwise installation fails silently under `SYSTEM`.

## Verified Lab Evidence

### Figure 1: PowerShell Get-WindowsFeature verifying Print-Services, Print-Server, Print-LPD-Service, and RSAT-Print-Services
![PowerShell Get-WindowsFeature verifying Print-Services, Print-Server, Print-LPD-Service, and RSAT-Print-Services](./images/01-print-server-role-installed.png)

### Figure 2: Print Management MMC and SalesPrinter1 Properties showing Generic/Text Only driver, Location, and Comment
![Print Management MMC and SalesPrinter1 Properties showing Generic/Text Only driver, Location, and Comment](./images/02-print-mgmt-salesprinter1-properties.png)

### Figure 3: ExecutivesPrinter1 Properties confirming department location and deployment metadata
![ExecutivesPrinter1 Properties confirming department location and deployment metadata](./images/03-executivesprinter1-properties.png)

### Figure 4: ExecutivesPrinter1 Security tab granting JUSTJUICE\Executives Print and Manage documents permissions
![ExecutivesPrinter1 Security tab granting JUSTJUICE\Executives Print and Manage documents permissions](./images/04-executivesprinter1-security-manage-docs.png)

### Figure 5: GPME confirming Sales Print GPP configured with Update action, user security context, and item-level targeting
![GPME confirming Sales Print GPP configured with Update action, user security context, and item-level targeting](./images/05-gpp-sales-printer-item-targeting.png)

### Figure 6: GPME confirming Executives Printer GPP configured with Update action and Executives SG targeting
![GPME confirming Executives Printer GPP configured with Update action and Executives SG targeting](./images/06-gpp-executives-printer-item-targeting.png)

### Figure 7: Windows 11 Printers & scanners verifying SalesPrinter1 automatically deployed for Peter Gibbons
![Windows 11 Printers & scanners verifying SalesPrinter1 automatically deployed for Peter Gibbons](./images/07-pgibbons-salesprinter1-deployed.png)

### Figure 8: SalesPrinter1 Advanced tab verifying printing availability restricted to 8:30 AM to 6:30 PM
![SalesPrinter1 Advanced tab verifying printing availability restricted to 8:30 AM to 6:30 PM](./images/08-salesprinter1-business-hours.png)

### Figure 9: Windows 11 Printers & scanners verifying ExecutivesPrinter1 automatically deployed for Bill Lumbergh
![Windows 11 Printers & scanners verifying ExecutivesPrinter1 automatically deployed for Bill Lumbergh](./images/09-blumbergh-executivesprinter1-deployed.png)

### Figure 10: ExecutivesPrinter1 Advanced tab confirming 24/7 availability (12:00 AM to 12:00 AM)
![ExecutivesPrinter1 Advanced tab confirming 24/7 availability (12:00 AM to 12:00 AM)](./images/10-executivesprinter1-always-available.png)
