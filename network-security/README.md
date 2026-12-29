# Network Security: Packet Forensics, Wireless Auditing & Firewall Engineering

This folder documents four hands-on network security projects completed across isolated virtualized and wireless lab environments, progressing from deep packet inspection and wireless cryptographic auditing to multi-zone enterprise and OT firewall architecture using **pfSense**.

> **Authorized Lab Scope Notice:** Every capture, wireless key-recovery demonstration, and firewall policy documented in this track was executed strictly inside instructor-authorized classroom and data-center lab environments against dedicated lab access points (`ByteBrew-Guest`, `ByteBrew-Admin`) and simulated networks (`nbcoast.io`, `elfnet.io`).

---

## Tools & Lab Infrastructure

| Tool / Component | Role in the Track |
| :--- | :--- |
| **Wireshark** | Deep packet inspection, TCP/HTTP/DNS/ARP/sFlow/ADP stream dissection, anomaly triage, and forensic attribution. |
| **VMware Workstation & Kali Linux** | Virtualized security lab workstation (`KaliNet`) with USB hardware passthrough for wireless packet capture and auditing. |
| **ALFA USB Wireless Adapter (Realtek RTL8812AU)** | External 802.11a/b/g/n/ac adapter supporting monitor mode and packet injection for authorized WEP/WPA2 testing. |
| **Aircrack-ng Suite & `rockyou.txt`** | Wireless auditing tools (`airmon-ng`, `airodump-ng`, `aireplay-ng`, `aircrack-ng`) used for AP discovery, ARP replay, EAPOL handshake capture, and offline key recovery. |
| **Xen / XCP-NG & Apache Guacamole** | Saint John academic data-center hypervisor and browser gateway hosting the multi-firewall pfSense, Active Directory, and Linux lab topologies. |
| **pfSense 2.9.0-RELEASE (FreeBSD)** | Enterprise perimeter and internal segmentation firewalls configured with CARP high availability, alias-driven least-privilege rules, NAT, and centralized logging. |
| **`tcpdump` & Zone Validation Suites** | Low-level firewall interface packet capture (`tcpdump -e -n -ttt -vvv`) paired with automated rule verification (`Track Walker`, `Maritime Rail Dispatch`, `Prep & Landing`). |

---

## Writeup Index

| # | Project / Writeup | Focus Area | Key Artifacts & Outcomes |
| :---: | :--- | :--- | :--- |
| **01** | **[Wireshark Packet Analysis & Network Forensics](./01-wireshark-packet-analysis-and-forensics/)** | Deep Packet Inspection & Incident Attribution | Protocol triage across TCP anomalies, Linux backdoor detection (`$6$` SHA-512), sFlow/ADP/DNS analysis, plus a full forensic PCAP investigation tracing anonymous threats across an unsecured Apple Wi-Fi router via HTTP cookies (8 screenshots). |
| **02** | **[Authorized WEP & WPA/WPA2-PSK Wireless Auditing](./02-wireless-security-wep-wpa2-auditing/)** | Wireless Cryptography & Blue Team Hardening | End-to-end lab guide recovering WEP keys via ARP replay (`483,479 IVs` -> `DE:FE:C8:ED:01`) and WPA-PSK credentials via EAPOL handshake capture + `rockyou.txt` (`chunkymonkey`), followed by enterprise Wi-Fi mitigations (21 screenshots). |
| **03** | **[pfSense Enterprise HA Firewall Architecture (NB Coast & Central)](./03-pfsense-enterprise-firewall-architecture/)** | Dual-Firewall HA, CARP & Least-Privilege Egress | Multi-AS railroad topology (`LAN`, `YARD`, `CTC`) behind dual pfSense firewalls (`nbcc-hb-fw1`, `nbcc-hb-fw2`) with CARP VIPs, NAT port forwarding, alias-based egress controls, DNS troubleshooting, and live Dispatch verification (9 screenshots). |
| **04** | **[pfSense Segmented IT / OT / CONTROL Practical (`elfnet.io`)](./04-pfsense-segmented-ot-control-practical/)** | OT / SCADA Segmentation & Automated Validation | Bare-metal Xen console provisioning to full least-privilege `LAN`, `OT`, and `CONTROL` rulesets on `xmas-fw-01.elfnet.io`, achieving 100% pass rates across all 25 automated firewall checks (9/9 LAN, 6/6 OT, 10/10 CONTROL) and live telemetry validation (9 screenshots). |

## Core Skills Demonstrated

* **Packet Forensics & Protocol Analysis:** TCP stream reconstruction, HTTP POST/Cookie correlation, User-Agent OS fingerprinting, Ethernet/ARP analysis, TCP error diagnosis, DNS/sFlow/ADP inspection.
* **Wireless Security Assessment:** Monitor mode configuration, 802.11 target profiling, WEP IV statistical weaknesses, WPA 4-way EAPOL handshake mechanics, deauthentication detection, and WPA3/802.1X hardening.
* **Firewall & Network Segmentation Engineering:** Multi-zone pfSense deployment (`WAN`, `LAN`, `YARD`/`OT`, `CTC`/`CONTROL`), CARP first-hop redundancy, alias-based ruleset governance, explicit default-deny enforcement, NAT forwarding, `uRPF` (`RFC 3704`), and live `tcpdump` troubleshooting.
