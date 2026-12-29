# 03 - pfSense Enterprise HA Firewall Architecture (NB Coast & Central Railway)

| Field | Details |
| :--- | :--- |
| **Scenario** | NB Coast & Central Railway - Hawkes Bend Junction Network Refresh (`nbcoast.io`) |
| **Infrastructure** | Xen / XCP-NG Data Center, Dual pfSense `2.9.0-RELEASE` Firewalls (`nbcc-hb-fw1`, `nbcc-hb-fw2`), Windows Server 2022 AD/DNS, Linux Operational Hosts |
| **Redundancy Model** | Dual-ISP Uplinks (Moncton PE & Fredericton PE on `AS 65500` LlamaNet) + CARP First-Hop Redundancy (`.1` VIPs across `LAN`, `YARD`, `CTC`) |
| **Verification Tools** | `tcpdump` (Xen console), `Track Walker`, Live `Maritime Rail Dispatch` (`dispatch.maritimerail.ca`) |

---

## Executive Summary

This three-lab engineering project built and hardened a resilient multi-zone perimeter for **Hawkes Bend Junction** behind two manually synchronized **pfSense** firewalls (`nbcc-hb-fw1` and `nbcc-hb-fw2`). It covers initial console provisioning, **CARP** gateway failover, `tcpdump` packet-level troubleshooting, alias-driven least-privilege egress filtering across **LAN**, **YARD**, and **CTC** zones, WAN NAT port forwarding, and end-to-end validation through live automated inspection services.

---

## 1. Network Architecture & Addressing Plan

![NB Coast and Central Railway Hawkes Bend Junction Network Topology](images/01-nb-coast-central-topology.png)

### Zone & High-Availability Addressing

| Interface / Zone | Subnet | CARP VIP (Gateway) | `nbcc-hb-fw1` (MASTER) | `nbcc-hb-fw2` (BACKUP) | Core Hosts & Services |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`WAN` (`xn0`)** | Dual LlamaNet Uplinks | *None (separate PEs)* | `65.66.142.170` (Moncton PE) | `65.55.56.x` (Fredericton PE) | Outbound internet + inbound NAT to Yard Office |
| **`LAN` (`xn1`)** | `172.30.44.0/27` | `172.30.44.1` (`LAN@1`) | `172.30.44.2` | `172.30.44.3` | `nbcc-domain-01` (`.10` AD/DNS), `nbcc-sql-01` (`.11` MariaDB `3306`), `nbcc-ipmon-01` (`.12`), `nbcc-trackwalker-01` (`.21`), `nbcc-field-01` (`.30`) |
| **`YARD` (`xn2`)** | `172.30.134.0/26` | `172.30.134.1` (`YARD@2`) | `172.30.134.2` | `172.30.134.3` | `nbcc-yardoffice-01` (`.11` ports `80`, `4400`, `443`), `nbcc-trackwalker-02` (`.21`), `nbcc-yardclerk-01` (`.29` writes SQL `3306`) |
| **`CTC` (`xn3`)** | `172.30.144.0/24` | `172.30.144.1` (`CTC@3`) | `172.30.144.2` | `172.30.144.3` | `nbcc-controlpoint-01` (`.5`, SSH from `nbcc-field-01` only), `nbcc-trackwalker-03` (DHCP `.64-.92`, DNS `65.155.25.6`) |

---

## 2. Core Firewall Hardening & Architecture Concepts

* **Console Provisioning & Setup Wizard:** Mapped Xen virtual interfaces (`xn0` -> `WAN`, `xn1` -> `LAN`, `xn2` -> `OPT1/YARD`, `xn3` -> `OPT2/CTC`), set static zone IPs, configured FQDN (`nbcc-hb-fw1.nbcoast.io`), internal DNS (`172.30.44.10`), NTP (`ntp.llamanet.io`, `America/Halifax`), and rotated default credentials.
* **Why RFC 1918 Cannot Be Blindly Blocked Inbound:** In enterprise and multi-AS lab topologies where transit, lab management, or upstream links traverse private RFC 1918 space (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), enabling "Block private networks" on WAN/transit interfaces drops legitimate management and upstream routing traffic.
* **Unicast Reverse Path Forwarding (`uRPF` - `RFC 3704`):** Verifies that an incoming packet's source IP matches a valid return route back out the same interface it arrived on, dropping spoofed packets early.
* **Anti-Lockout Rule:** Automatically permits administrative WebGUI/SSH access (`TCP 80`, `443`, `22`) to the `LAN` address so misconfigured rules cannot lock administrators out of management.
* **CARP High Availability:** Virtual IPs (`.1`) configured on `LAN`, `YARD`, and `CTC` with `nbcc-hb-fw1` as **MASTER** and `nbcc-hb-fw2` as **BACKUP**. Because config sync was intentionally omitted, every alias and rule was mirrored identically across both firewalls.
* **Packet-Level Troubleshooting (`tcpdump`):** Verified why `nbcc-yardclerk-01` (`172.30.134.29`) experienced 100% ping loss to `172.30.134.2` using `tcpdump -e -n -ttt -vvv -i xn2 icmp` on the Xen firewall console, confirming echo requests arrived on `xn2` and were dropped by OPT1's default-deny policy until explicit ICMP rules were added.

---

## 3. Alias-Driven Least-Privilege Rulesets

All rules were organized with color-coded pfSense separators (**ICMP**, **DNS**, **Egress TCP**, **NTP**, **SQL**, **Default Deny**) and consistent logging descriptions so every block/permit event is auditable in pfSense Firewall Logs.

### A. WAN Inbound NAT Rule
Permits external Maritime Rail inspectors (`inspect-01` / `inspect-02` / `inspect-03` in `AS 65502`) to reach `Yard_Office` (`nbcc-yardoffice-01`) strictly on `YARDOFFICE_PORTS` (`TCP 80` Car Inventory, `TCP 4400` AEI Train Reader, `TCP 443` Scale House):

![pfSense WAN interface rules showing inbound NAT for YARDOFFICE_PORTS](images/02-fw1-wan-nat-rules.png)

### B. LAN Interface Rules (`nbcc-hb-fw1`)
* **Monitoring:** Permits `NBCC_IPMON` (`172.30.44.12`) unrestricted monitoring access (`IPv4 *`).
* **ICMP:** Allows gateway pings (`172.30.44.1`), permits only `LAN_ICMP_HOST` (`ipmon-01` & `domain-01`) to ping `INTERNAL_NETS` (`172.30.0.0/16`), blocks all other internal ICMP, and allows external ICMP.
* **Egress TCP (`HTTP`, `HTTPS`, `SSH`):** Permits `LAN -> YARD`, blocks `LAN -> INTERNAL_NETS` (preventing unauthorized lateral access to `CTC`), and permits external egress.
* **DNS & NTP:** Restricts external DNS to `NBCC_DOMAIN -> LLAMANET_DNS` (`65.155.25.6`) while blocking rogue DNS, and permits NTP (`UDP 123`) strictly externally.

![pfSense LAN interface rules on nbcc-hb-fw1 (172.30.44.2)](images/03-fw1-lan-rules.png)

### C. YARD Interface Rules (`nbcc-hb-fw1`)
* **DNS Fix (Yardmaster Blues Incident):** Resolved `dispatch.maritimerail.ca` lookup failure by allowing `YARD subnets -> NBCC_DOMAIN` on `DNS` ports while explicitly blocking all other DNS destinations.
* **Egress TCP (`HTTP` & `SSH` Only, No `HTTPS`):** Permits `YARD -> NBCC_IPMON` (`YARD_EGRESS_TCP`), blocks all other internal TCP (`INTERNAL_NETS`), and permits external HTTP/SSH for Yardmaster check-ins.
* **Database Access:** Allows only `YARD_SQL_HOSTS` (`nbcc-yardclerk-01`) to write car movements to `NBCC_SQL` (`172.30.44.11`) on TCP port `3306`.
* **ICMP & NTP:** Restricts ICMP strictly to the YARD gateway/VIP (`172.30.134.1`) and restricts NTP (`UDP 123`) to external servers only.

![pfSense YARD interface rules on nbcc-hb-fw1 (172.30.44.2)](images/04-fw1-yard-rules.png)

### D. CTC Interface Rules (`nbcc-hb-fw1` & `nbcc-hb-fw2` Parity)
Mirrored identically on both `nbcc-hb-fw1` (`172.30.44.2`) and `nbcc-hb-fw2` (`172.30.44.3`): restricts ICMP to the CTC gateway and `CTC_VIP`, forwards DNS exclusively to `LLAMANET_DNS`, blocks internal lateral web/SSH except `NBCC_IPMON`, enforces external-only NTP, and closes with an explicit logged `DENY - DEFAULT DENY FOR CTC`.

![pfSense CTC interface rules on primary firewall nbcc-hb-fw1 (172.30.44.2)](images/05-fw1-ctc-rules.png)

![pfSense CTC interface rules mirrored on backup firewall nbcc-hb-fw2 (172.30.44.3)](images/06-fw2-ctc-rules.png)

---

## 4. Live Operational Verification (`Maritime Rail Dispatch`)

Once DNS resolution, least-privilege egress rules, and WAN NAT mappings were deployed on both firewalls, `nbcc-yardoffice-01` checked in automatically every 60 seconds and passed all external inspector probes across both uplinks:

* **Primary Uplink (`hb-fw1` - `65.66.142.170`):** Status **Up**, Database **OK**, Car Inventory (`80`) **Pass**, Train Reader (`4400`) **Pass**, Scale House (`443`) **Pass**.
* **Secondary Uplink (`hb-fw2` - `65.55.56.x`):** Status **Up**, Database **OK**, live telemetry confirming active car weigh-ins (`car NBCC 3302 weighed, 89.3 tonnes`) and train passes (`train G455, 9 cars`).

![Maritime Rail Dispatch confirming hb-fw1 (65.66.142.170) check-in and all 3 service inspections passing](images/07-dispatch-checkins-hb-fw1.png)

![Maritime Rail Dispatch confirming hb-fw2 (65.55.56.x) check-in and passing inspections](images/08-dispatch-checkins-hb-fw2.png)

![Detailed Maritime Rail inspection log for nbcc-yardoffice-01 via hb-fw2 showing Car Inventory, Train Reader, and Scale House passing](images/09-dispatch-inspection-detail-hb-fw2.png)
