# 04 - pfSense Segmented IT / OT / CONTROL Firewall Practical (`elfnet.io`)

| Field | Details |
| :--- | :--- |
| **Firewall Hostname** | `xmas-fw-01.elfnet.io` (pfSense `2.9.0-RELEASE` on Xen / XCP-NG) |
| **Zones Segmented** | `WAN` (`65.66.142.77/24`), `LAN` (`172.18.168.4/24`), `OT` (`172.18.19.4/22`), `CONTROL` (`172.18.119.4/22`) |
| **Automated Validation** | **25 / 25 Checks Passed** (`LAN` 9/9, `OT` 6/6, `CONTROL` 10/10) via `Prep & Landing` |
| **Live Production Verification** | `Santa's Workshop` Dashboard -> **`CLEAR FOR THE SLEIGH`** (`xmas-cheddy-5k.elfnet.io` -> `172.18.19.254`) |

---

## Executive Summary

This hands-on practical assessment required building a three-zone **IT / OT / CONTROL** industrial firewall from scratch in **Xen / XCP-NG** and **pfSense**. The objective was to strictly isolate the **Operational Technology (`OT`)** factory floor (housing the `xmas-cheddy-5k` industrial press) from general `LAN` workstations while permitting tightly scoped telemetry, DNS, SQL, and SCADA monitoring paths so the `CONTROL` dashboard (`Santa's Workshop`) operated cleanly without opening unnecessary lateral paths.

---

## 1. Bare-Metal Console Provisioning & Base Configuration

1. Connected to the unconfigured `XMAS-FW-FINAL-EXAM` VM console in Xen Orchestra (`10.155.202.254`), mapped all four virtual NICs (`xn0` WAN DHCP, `xn1` LAN, `xn2` OPT1, `xn3` OPT2), and assigned static gateway interfaces.
2. Completed the pfSense Setup Wizard, renamed `OPT1 -> OT` and `OPT2 -> CONTROL`, pointed internal DNS to `172.18.168.86`, and confirmed core services (`dpinger`, `ntpd`, `syslogd`, `unbound`) were green on the dashboard.

![Xen Orchestra console confirming WAN, LAN, OPT1, and OPT2 IP configuration on XMAS-FW-FINAL-EXAM](images/01-xen-console-interface-setup.png)

![pfSense Dashboard on xmas-fw-01.elfnet.io confirming renamed LAN, OT, and CONTROL interfaces and DNS 172.18.168.86](images/02-pfsense-dashboard-xmas-fw-01.png)

---

## 2. Multi-Zone Firewall Segmentation Rulesets

### A. `LAN` Zone (`172.18.168.4/24`)
Enforces strict east-west containment so general LAN hosts cannot probe or SSH into the OT factory floor or Control network, while preserving outbound internet access and required DNS/management paths:
* **ICMP:** Permits gateway echo requests (`LAN subnets -> LAN address`) and explicitly blocks all other ICMP (`LAN -> *`).
* **Zone Isolation (`INTERFACE RULES`):** Blocks `LAN subnets -> Block_OT_and_Control` and `LAN subnets -> CONTROL address` before permitting general outbound internet (`LAN subnets -> *`).
* **Explicit Default Deny:** Closes with a logged `BLOCK - DEFAULT DENY`.

![pfSense LAN interface rules enforcing OT and CONTROL zone isolation](images/03-pfsense-lan-rules.png)

### B. `OT` Zone (`172.18.19.4/22`)
Follows a strict Purdue-model industrial lockdown so OT equipment can only ping its own gateway and communicate over the approved SCADA monitoring API:
* **ICMP:** Allows `OT subnets -> OT address` echo requests and blocks all other ICMP (`BLOCK - DENY ALL OTHER ICMP TRAFFIC`).
* **SCADA Monitoring (`TCP RULES`):** Allows `OT subnets -> SCADA_MONITORING` strictly on `SCADA_MONITORING_PORT`.
* **Explicit Reject Default Deny:** Uses an explicit **Reject** (`non default deny any`) with logging enabled so unauthorized outbound TCP attempts (`22`, `3306`, `443`) fail fast (`refused`) rather than hanging industrial clients.

![pfSense OT interface rules enforcing SCADA monitoring and explicit reject default deny](images/04-pfsense-ot-rules.png)

### C. `CONTROL` Zone (`172.18.119.4/22`)
Permits the control-room dashboard (`XMAS_DASH`) and monitoring host (`IPMON`) to query required DNS, SQL, and OT press telemetry without exposing the rest of the LAN:
* **ICMP:** Allows `CONTROL subnets -> This Firewall (self)` echo requests (covering all three firewall gateway IPs) and blocks all other ICMP (`172.18.168.86` blocked).
* **Monitoring:** Permits `IPMON -> *`.
* **Scoped Services:**
  * `XMAS_DASH -> XMAS_DNS` on `DNS` (`UDP 53`)
  * `CONTROL subnets -> *` on `web_ssh_ports` (allowing authorized SSH/HTTPS)
  * `XMAS_DASH -> FINAL_ALIAS` on `FINAL_PORTS` (permitting dashboard reads from `Cheddy 5K` and `SQL`)
* **Default Deny:** Explicitly blocks unauthorized control-to-LAN SQL (`3306`) and HTTP (`80`) probes from non-dashboard hosts.

![pfSense CONTROL interface rules permitting IPMON, scoped DNS, and XMAS_DASH telemetry](images/05-pfsense-control-rules.png)

---

## 3. Automated Firewall Verification (`Prep & Landing` - 25/25 Passed)

Running the automated `Prep & Landing` zone test suite from inside each network verified both required permit paths and mandatory block paths:

### LAN Zone Validation (`9 of 9 passed`)
Confirmed gateway ping (`172.18.168.4`), DNS resolver (`172.18.168.86`), HTTPS/HTTP connectivity (`172.18.168.4:443`, `google.ca:443`, `10.155.200.24:80`), and 100% dropped traffic toward `OT` (`172.18.19.254` ping & SSH) and `CONTROL` (`172.18.119.92` ping & `172.18.119.77:80`).

![Prep and Landing LAN zone test confirming 9 of 9 firewall checks passed](images/06-prep-landing-lan-9of9.png)

### OT Zone Validation (`6 of 6 passed`)
Confirmed gateway ping (`172.18.19.4`) succeeded while all cross-zone pings (`172.18.168.86`, `172.18.119.77`) and outbound TCP probes (`SSH 22`, `MySQL 3306`, `1.1.1.1:443`) were explicitly refused.

![Prep and Landing OT zone test confirming 6 of 6 firewall checks passed](images/07-prep-landing-ot-6of6.png)

### CONTROL Zone Validation (`10 of 10 passed`)
Confirmed pings to all three firewall interfaces (`172.18.119.4`, `172.18.168.4`, `172.18.19.4`), direct DNS query and SSH to `172.18.168.86`, HTTPS to `google.ca:443`, and strict blocks on ping to `172.18.168.86` plus unauthorized `MySQL 3306` (`172.18.168.221`) and `HTTP 80` (`172.18.168.206`).

![Prep and Landing CONTROL zone test confirming 10 of 10 firewall checks passed](images/08-prep-landing-control-10of10.png)

---

## 4. End-to-End Production Dashboard Validation

Opening the live **Santa's Workshop** control dashboard confirmed all three critical application flows operated simultaneously through `xmas-fw-01.elfnet.io`:
1. **DNS Resolution (`elfnet.io`):** `xmas-cheddy-5k.elfnet.io` resolved cleanly to **`172.18.19.254`** (`RESOLVED`).
2. **OT Telemetry Feed:** Live speed reading from **Candy Cane Striper (`cheddy-5k`)** holding **`4771 rpm`**.
3. **Database Query (`SQL`):** Live **Good & Naughty List** standings streaming from HR SQL, displaying overall status **`CLEAR FOR THE SLEIGH`**.

![Santa's Workshop dashboard showing CLEAR FOR THE SLEIGH, 4771 rpm Cheddy 5K telemetry, HR SQL standings, and resolved DNS](images/09-santas-workshop-dashboard-clear.png)
