# Module 06: Azure Traffic Management (Layer 4 Load Balancer & Layer 7 Application Gateway)

> **Lab Reference:** Cloud II: Introduction to Public Cloud, Lab Report #2 / Lab #7 (*Implement Traffic Management*, Score: **100%**).

## Lab Objective

Compare and validate both Layer 4 and Layer 7 traffic distribution in Microsoft Azure: deploy an **Azure Load Balancer** to distribute HTTP traffic across redundant web backend VMs (`az104-06-vm0` and `az104-06-vm1`), and configure an **Azure Application Gateway** to perform intelligent Layer 7 URL path-based routing (`/image/` vs. `/video/`) to distinct backend pools.

## Environment Specifics

| Traffic Service | OSI Layer | Frontend Endpoint (Sandbox) | Verified Backend Routing Behavior |
| :--- | :--- | :--- | :--- |
| **Azure Load Balancer (`az104-lb`)** | Layer 4 (TCP/UDP) | `20.85.177.224` | Alternated HTTP requests across `az104-06-vm0` and `az104-06-vm1` |
| **Azure Application Gateway** | Layer 7 (HTTP/HTTPS) | `52.188.218.66` | `/image/` -> `az104-06-vm1` (`Image from: az104-06-vm1`); `/video/` -> `az104-06-vm2` (`Video from: az104-06-vm2`) |

## Implementation Summary

1. **Layer 4 High Availability (Azure Load Balancer):** Configured frontend IP, backend pool, health probes, and load-balancing rules; verified traffic distribution by hitting `http://20.85.177.224` and observing responses shift between `Hello World from az104-06-vm0` and `Hello World from az104-06-vm1`.
2. **Layer 7 Path-Based Routing (Azure Application Gateway):** Configured HTTP listeners, backend pools, and URL path-based routing rules; verified `/image/` requests routed cleanly to `az104-06-vm1` while `/video/` requests routed to `az104-06-vm2`.

## Security & Architecture Takeaways

- Choose **Azure Load Balancer** for ultra-low-latency Layer 4 TCP/UDP distribution, and **Azure Application Gateway** when workloads require Layer 7 intelligence (URL path routing, TLS termination, cookie affinity, or integrated Web Application Firewall / WAF).

## Verified Lab Evidence

### Figure 1: Azure Load Balancer public frontend (20.85.177.224) routing HTTP request to backend pool member az104-06-vm0
![Azure Load Balancer public frontend (20.85.177.224) routing HTTP request to backend pool member az104-06-vm0](./images/01-azure-lb-response-vm0.png)

### Figure 2: Azure Load Balancer distributing refreshed HTTP session to backend pool member az104-06-vm1
![Azure Load Balancer distributing refreshed HTTP session to backend pool member az104-06-vm1](./images/02-azure-lb-response-vm1.png)

### Figure 3: Azure Application Gateway Layer 7 URL path-based routing directing /image/ traffic to az104-06-vm1
![Azure Application Gateway Layer 7 URL path-based routing directing /image/ traffic to az104-06-vm1](./images/03-app-gateway-path-routing-image.png)

### Figure 4: Azure Application Gateway Layer 7 URL path-based routing directing /video/ traffic to az104-06-vm2
![Azure Application Gateway Layer 7 URL path-based routing directing /video/ traffic to az104-06-vm2](./images/04-app-gateway-path-routing-video.png)
