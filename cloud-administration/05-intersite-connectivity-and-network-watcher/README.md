# Module 05: Intersite Connectivity, VNet Peering, and Network Watcher Diagnostics

> **Lab Reference:** Cloud II: Introduction to Public Cloud, Lab Report #2 / Lab #6 (*Implement Intersite Connectivity*, Score: **100%**).

## Lab Objective

Diagnose cross-VNet isolation failures systematically using **Azure Network Watcher Connection Troubleshoot**, establish private low-latency intersite connectivity between virtual networks, and verify end-to-end TCP reachability using Azure VM Run Command PowerShell (`Test-NetConnection`).

## Environment Specifics

| Diagnostic / Validation Step | Observed Result |
| :--- | :--- |
| **Pre-Peering Diagnostics (`Network Watcher`)** | `CoreServicesVM` -> `ManufacturingVM`: Unreachable (`316/316` probes failed), Outbound NSG Deny (`CoreServicesVM-nsg`), Inbound NSG Deny (`ManufacturingVM-nsg`), Next Hop `None` |
| **Post-Peering Verification (`Run Command`)** | `Test-NetConnection 10.0.0.4 -port 3389` from `172.16.0.4` -> **`TcpTestSucceeded: True`** |

## Implementation Summary

1. **Root-Cause Connectivity Troubleshooting:** Executed Azure Network Watcher **Connection Troubleshoot** between `CoreServicesVM` and `ManufacturingVM`, capturing layered diagnostics across Connectivity, Outbound NSG, Inbound NSG, Next Hop routing, and port reachability. Confirmed isolated VNets return `Next hop type: None` alongside explicit NSG denials before peering and rule remediation.
2. **Intersite Peering & End-to-End Validation:** Configured intersite VNet connectivity and verified live TCP port `3389` reachability directly via Azure's agent-based **Run Command (`RunPowerShellScript`)** without exposing public RDP ports to the Internet.

## Security & Architecture Takeaways

- Azure Network Watcher isolates whether a failure stems from routing (`Next hop: None`), outbound NSGs, or inbound NSGs in seconds without deploying packet sniffers.
- Azure Run Command allows secure administrative verification inside isolated private subnets without requiring public IP addresses or open Internet RDP.

## Verified Lab Evidence

### Figure 1: Azure Network Watcher Connection Troubleshoot diagnosing NSG blocks and missing route between CoreServicesVM and ManufacturingVM
![Azure Network Watcher Connection Troubleshoot diagnosing NSG blocks and missing route between CoreServicesVM and ManufacturingVM](./images/01-network-watcher-connection-troubleshoot.png)

### Figure 2: Azure Run Command PowerShell Test-NetConnection confirming TCP 3389 connectivity (TcpTestSucceeded: True) across peered networks
![Azure Run Command PowerShell Test-NetConnection confirming TCP 3389 connectivity (TcpTestSucceeded: True) across peered networks](./images/02-test-netconnection-peering-3389.png)
