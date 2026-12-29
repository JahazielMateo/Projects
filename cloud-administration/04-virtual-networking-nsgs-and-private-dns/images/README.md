# Extracted Screenshots for `04-virtual-networking-nsgs-and-private-dns`

Total screenshots included: **5**

- `01-coreservicesvnet-subnets.png`: CoreServicesVnet segmented into SharedServicesSubnet (10.20.10.0/24) and DatabaseSubnet (10.20.20.0/24)
- `02-manufacturingvnet-subnets.png`: ManufacturingVnet segmented into SensorSubnet1 (10.30.20.0/24) and SensorSubnet2 (10.30.21.0/24) showing 251 available IPs
- `03-nsg-inbound-asg-web-rules.png`: myNSGSecure Inbound rules allowing TCP 80/443 from Application Security Group ASG-WEB at priority 100
- `04-nsg-outbound-deny-internet.png`: myNSGSecure Outbound rules overriding default Internet egress with DenyInternetOutbound at priority 4096
- `05-private-dns-zone-recordsets.png`: Private DNS Zone private.contoso.com showing A record for sensorvm (10.1.1.4) and SOA metadata
