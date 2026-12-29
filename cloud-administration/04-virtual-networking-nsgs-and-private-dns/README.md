# Module 04: Azure Virtual Networking, NSGs, ASGs, and Private DNS Zones

> **Lab Reference:** Cloud II: Introduction to Public Cloud, Lab Report #2 / Lab #5 (*Implement Virtual Networking*, Score: **100%**).

## Lab Objective

Architect segmented Azure Virtual Networks (`CoreServicesVnet` and `ManufacturingVnet`), account for Azure's subnet IP reservation model, implement micro-segmented Layer 4 filtering with Network Security Groups (`myNSGSecure`) and Application Security Groups (`ASG-WEB`), override default outbound internet access, and configure internal name resolution via an **Azure Private DNS Zone**.

## Environment Specifics

| Virtual Network / Resource | Address Space / Configuration |
| :--- | :--- |
| **`CoreServicesVnet`** | `SharedServicesSubnet` (`10.20.10.0/24`), `DatabaseSubnet` (`10.20.20.0/24`) |
| **`ManufacturingVnet`** | `SensorSubnet1` (`10.30.20.0/24`), `SensorSubnet2` (`10.30.21.0/24`) |
| **`myNSGSecure` (Inbound)** | Priority `100`: `AllowASG` (`TCP 80, 443` from `ASG-WEB` -> `Any`, Allow) |
| **`myNSGSecure` (Outbound)** | Priority `4096`: `DenyInternetOutbound` (`Any` -> `Internet`, Deny, overriding default priority `65001`) |
| **Private DNS Zone** | `private.contoso.com` with A record `sensorvm` -> `10.1.1.4` (TTL `3600`) |

## Implementation Summary

1. **Multi-VNet Segmentation & Azure IP Reservation Analysis:** Provisioned both VNets and four `/24` subnets. Verified why each `/24` subnet displays **251 available IPs** instead of 254: Azure reserves **5 IPs** per subnet (`.0` network address, `.1` default gateway, `.2` and `.3` Azure DNS mapping, and `.255` broadcast address).
2. **NSG & ASG Micro-Segmentation:** Built `myNSGSecure` using `ASG-WEB` to allow HTTP/HTTPS (`80, 443`) inbound cleanly without hardcoding VM IP addresses, and added an explicit outbound `DenyInternetOutbound` rule at priority `4096` to block default egress to the Internet.
3. **Private DNS Zone Provisioning:** Created `private.contoso.com` and registered the internal `sensorvm` A record (`10.1.1.4`) to enable private, non-routable hostname resolution across linked VNets.

## Security & Architecture Takeaways

- Using Application Security Groups (`ASG-WEB`) decouples firewall rules from static IP assignments, making cloud micro-segmentation maintainable at scale.
- Azure default NSG rules allow outbound Internet traffic (`AllowInternetOutBound` at `65001`); zero-trust workloads must explicitly override it with lower-numbered `Deny` rules.

## Verified Lab Evidence

### Figure 1: CoreServicesVnet segmented into SharedServicesSubnet (10.20.10.0/24) and DatabaseSubnet (10.20.20.0/24)
![CoreServicesVnet segmented into SharedServicesSubnet (10.20.10.0/24) and DatabaseSubnet (10.20.20.0/24)](./images/01-coreservicesvnet-subnets.png)

### Figure 2: ManufacturingVnet segmented into SensorSubnet1 (10.30.20.0/24) and SensorSubnet2 (10.30.21.0/24) showing 251 available IPs
![ManufacturingVnet segmented into SensorSubnet1 (10.30.20.0/24) and SensorSubnet2 (10.30.21.0/24) showing 251 available IPs](./images/02-manufacturingvnet-subnets.png)

### Figure 3: myNSGSecure Inbound rules allowing TCP 80/443 from Application Security Group ASG-WEB at priority 100
![myNSGSecure Inbound rules allowing TCP 80/443 from Application Security Group ASG-WEB at priority 100](./images/03-nsg-inbound-asg-web-rules.png)

### Figure 4: myNSGSecure Outbound rules overriding default Internet egress with DenyInternetOutbound at priority 4096
![myNSGSecure Outbound rules overriding default Internet egress with DenyInternetOutbound at priority 4096](./images/04-nsg-outbound-deny-internet.png)

### Figure 5: Private DNS Zone private.contoso.com showing A record for sensorvm (10.1.1.4) and SOA metadata
![Private DNS Zone private.contoso.com showing A record for sensorvm (10.1.1.4) and SOA metadata](./images/05-private-dns-zone-recordsets.png)
