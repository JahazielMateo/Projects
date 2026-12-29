# Module 02: Reconnaissance, OSINT, Traffic Analysis, and Nmap

> **Controlled Environment Notice:** Combines **Lab 02: Reconnaissance** (**100% / 13 of 13**), **Assignment 4** (passive OSINT, Wireshark, OWASP-BWA Nmap sweeps), and **Assignment 11 Part 1** (Recon-ng). Active scanning targeted only authorized isolated lab VMs (`192.168.0.12`, `NDG_EH_Pod16`, `NISGTC_EH_Pod16`). Passive OSINT queried only authorized public demonstration target `chuckeasttom.com`.

## Lab Objective

Master both passive information gathering and active network enumeration: analyze how Nmap detects exact OS builds and service versions, compare scan timing and Layer 3/Layer 4 scan modes, inspect encapsulated network traffic in Wireshark, automate subdomain discovery with Recon-ng, and test basic bind/reverse shell connectivity with Netcat inside an isolated pod.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Attack / Analysis VMs** | `Kali_Linux_EH_NDG_Pod16`, `VSJ_SECS1082_CYSTU216-Kali01`, `VSJ_SECS1082_CYSTU216-Win11A` |
| **Target Lab VMs** | `OWASP-BWA_EH_NDG_Pod16` (`192.168.0.12`), `OpenSUSE_EH_NDG_Pod16`, `NISGTC_EH_Pod16` hosts |
| **Tools Used** | Nmap, Zenmap, Amap, SuperScan 4.1, Wireshark, Recon-ng, Maltego, Netcraft, Archive.org Wayback Machine, Netcat |

## Methodology and Execution

### 1. Research: Nmap OS and Version Detection Mechanics
- **Service Version Detection (`-sV`):** Probes open TCP/UDP ports with structured payloads, matches responses against regex signature databases, and performs SSL/TLS inspection and RPC grinding to pinpoint software names and versions.
- **OS Detection (`-O`):** Compares TCP/IP stack quirks (TTL defaults, window sizes, option ordering, ECN negotiation, ICMP error quoting) against `nmap-os-db`.
  - *Windows 10 (1507):* Modern TCP stack, default TTL 128, SACK support, ECN behavior, plus SMB build discovery returning `10.0.10240`.
  - *Windows Server 2003 SP2:* Legacy NT 5.2 stack traits, older TCP options/window scaling, limited ECN negotiation, SMBv1 reporting build `3790 Service Pack 2`.

### 2. Passive OSINT Reconnaissance (`chuckeasttom.com`)
- **Wayback Machine (Archive.org):** Mapped historical redesigns and archived snapshots dating back to October 2001 (212 captures).
- **Netcraft Site Report:** Identified hosting infrastructure, nameservers, registrar, DNSSEC status, and IP delegation (`172.191.168.133`, AS8075) without sending packets to the target server.
- **Maltego:** Visualized domain relationships, mail routing (`MX` records), and linked external assets.
- **Recon-ng:** Automated subdomain enumeration, discovering records including `autodiscover`, `cpanel`, `cpcalendars`, `cpcontacts`, `vb`, and `webdisk` resolving to `172.191.168.133`.
- **SuperScan 4.1:** Verified active host discovery and listening status against the resolved IP in the lab workflow (ICMP blocked discovery test).

### 3. Live Packet Inspection in Wireshark
- Captured 2,166+ packets of live browser traffic to inspect protocol encapsulation from Layer 2 (Ethernet MAC headers) through Layer 3 (IPv4 addressing) and Layer 4 (TCP flags, sequence/ack numbers, TLSv1.3 SNI headers).
- Applied display filters (`dns`, `tcp.port == 443`) to isolate relevant streams and used **Follow TCP Stream** to reconstruct full client-server conversations.
- Correlated Wireshark ARP captures against active Nmap discovery scans inside `NISGTC_EH_Pod16`.

### 4. Active Nmap Timing, Window, and Protocol Scans (`192.168.0.12`)
- **Timing Comparison (`-T5` vs. `-T1`):** `-T5` completed a 1,000-port scan in ~2.41 seconds (high noise, IDS-triggering), identifying 9 open TCP ports (`22, 80, 139, 143, 443, 445, 5001, 8080, 8081`). `-T1` crawled at ~2.5% completion after 7+ minutes (estimated 4.5 hours) to evade rate-based detection.
- **TCP Window Scan (`-sW`):** Probed TCP window-size implementation quirks against `192.168.0.12` (reported all 1,000 ports filtered).
- **IP Protocol Scan (`-sO`) vs. SYN Scan (`-sS`):** Discovered `-sO` cannot be combined with `-sS` in a single command because `-sO` enumerates Layer 3 IP protocol numbers (identifying ICMP `1`, TCP `6`, UDP `17`) rather than Layer 4 TCP ports. Splitting them into separate commands (`-oX owasp_syn.xml` and `-oX owasp_proto.xml`) produced clean XML reports.
- **Amap & Netcat Lab:** Verified service banners with Amap and tested Netcat connectivity between `OpenSUSE_EH_NDG_Pod16` and `Kali_Linux_EH_NDG_Pod16`.

## Defensive Takeaways and Remediation

- **Reduce Public OSINT Footprint:** Minimize unnecessary exposed subdomains (e.g., unused `cpanel`/`webdisk` entries), strip verbose server headers, and keep DNS hygiene current.
- **Detect Active Scanning:** Deploy IDS/IPS signatures (e.g., Security Onion / Suricata) to flag rapid SYN sweeps (`-T4`/`-T5`), ARP sweeps, and abnormal IP protocol probes (`-sO`).
- **Egress and Ingress Filtering:** Block outbound unauthorized reverse-shell ports and apply default-deny host firewalls to shrink exposed attack surfaces.

## MITRE ATT&CK Mapping

- **TA0043** (Reconnaissance: **T1590** Gather Victim Network Information, **T1593** Search Open Websites/Domains)
- **T1046** (Network Service Discovery)
- **T1040** (Network Sniffing)

## Screenshot Checklist

Place sanitized captures inside `./images/`:
- `01-wayback-netcraft.png`: Archive.org & Netcraft OSINT findings
- `02-recon-ng-subdomains.png`: Recon-ng subdomain enumeration output
- `03-wireshark-layers-stream.png`: Encapsulation view + Follow TCP Stream + `tcp.port == 443` filter
- `04-nmap-timing-t1-t5.png`: `-T1` vs `-T5` comparison on `192.168.0.12`
- `05-nmap-sw-so-xml.png`: `-sW`, `-sO`, and split XML exports (`owasp_syn.xml`, `owasp_proto.xml`)
- `06-netcat-lab.png`: Isolated OpenSUSE/Kali Netcat lab validation
