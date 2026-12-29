# Module 10: Print and Document Services Deployment

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 12 (*Just Juice Prints?*).

## Lab Objective

Deploy centralized enterprise print management on member server `JJ-DHCP-01` by installing the **Print and Document Services** role (`Print-Server` and `Print-LPD-Service` for cross-platform Unix/Linux Line Printer Daemon compatibility) alongside Print Management RSAT tools, and inspecting/adding print drivers in the Print Management MMC.

## Environment Specifics

| Parameter | Configuration |
| :--- | :--- |
| **Target Print Server** | `JJ-DHCP-01` (Windows Server 2022 Standard) |
| **Installed Role Services** | `Print-Services`, `Print-Server`, `Print-LPD-Service`, `RSAT-Print-Services` |
| **Management Console** | Print Management MMC (`printmanagement.msc`) |

## Implementation Summary

1. **Role & LPD Service Installation:** Installed Print and Document Services including Print Server, LPD Service, and management tools, then validated installation status via PowerShell:
   ```powershell
   Get-WindowsFeature | Where-Object {$_.InstallState -eq "Installed"}
   ```
2. **Print Management MMC & Driver Inspection:** Opened Print Management from Server Manager Tools, expanded `Print Servers > JJ-DHCP-01 > Drivers`, audited default installed drivers (identifying XPS vs. non-XPS drivers), and walked through the **Add Printer Driver Wizard** to support managed print queue deployment.

## Operational Takeaways

- Centralizing print queues on a dedicated print server enables driver standardization, Group Policy printer deployment, and Print Spooler attack-surface isolation (keeping Print Spooler disabled on Domain Controllers to mitigate vulnerabilities such as PrintNightmare).
- Including `Print-LPD-Service` allows heterogeneous Linux/Unix hosts to submit print jobs to centralized Windows print queues.

## Verified Lab Evidence

### Figure 1: PowerShell Get-WindowsFeature verifying Print-Services, Print-Server, and Print-LPD-Service installed
![PowerShell Get-WindowsFeature verifying Print-Services, Print-Server, and Print-LPD-Service installed](./images/01-print-server-role-installed.png)
