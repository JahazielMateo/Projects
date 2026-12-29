# 01 - Wireshark Packet Analysis & Network Forensics

| Field | Details |
| :--- | :--- |
| **Primary Tool** | Wireshark (display filters, TCP/HTTP stream reconstruction, Expert Info, protocol dissection) |
| **Scope** | Part 1: Network Forensics Case Study (`newpcap.pcap`) + Part 2: Core Protocol & Intrusion Triage Reference |
| **Key Protocols Analyzed** | TCP, HTTP, DNS, ARP, Ethernet II, sFlow (UDP 6343), Aruba Discovery Protocol (ADP), MSNMS (TCP 1863), YMSG |

---

## Executive Summary

This writeup documents two complementary network analysis workflows performed in **Wireshark**:
1. **End-to-End Network Forensics Case Study:** Tracing an anonymous email harassment threat back to a specific student host (`192.168.15.4`), identifying the operating system and browser fingerprint, correlating an open dorm Wi-Fi router, and attributing the activity to the exact perpetrator via unencrypted HTTP session cookies.
2. **Protocol Dissection & Intrusion Triage:** A structured technical summary of hands-on packet analysis exercises covering TCP error cascades, Linux backdoor creation over cleartext TCP, ARP/EtherType decoding, sFlow drop monitoring, and enterprise discovery protocols.

---

## Part 1: Network Forensics Case Study (Anonymous Threat Attribution)

### 1. Case Context & Starting Pivot

An instructor (`lilytuckrige@yahoo.com`) received anonymous harassing emails originating from a campus dormitory public IP address (`140.247.62.34`) where an unsecured Apple Wi-Fi router had been reported. The goal of the forensic investigation was to analyze the captured network traffic (`newpcap.pcap`) and determine which internal host and individual sent the messages.

### 2. Step 1 - Isolating Campus Traffic & Mapping Layer 2 Infrastructure

Filtering by the dormitory public IP from the email header established the network path and Layer 2 device identities:

```text
ip.addr == 140.247.62.34
```

Inspecting the Ethernet II and IPv4 headers in Frames `50499` and `50554` revealed:
* **Unsecured Apple Router MAC:** `00:17:f2:e2:c0:ce` (`Apple_e2:c0:ce`)
* **Upstream Network Switch MAC:** `00:1d:d9:2e:4f:60` (`HonHaiPr_2e:4f:60`)
* **Internal Gateway / Subnet:** `192.168.15.1` (private dorm subnet)
* **Suspect Internal Host IP:** `192.168.15.4` communicating with `140.247.62.34` on TCP port `8000`

![Wireshark filter ip.addr == 140.247.62.34 showing TCP traffic and Apple router MAC](images/01-ip-filter-tcp-traffic.png)

![Ethernet II header showing HonHai switch MAC and Apple router MAC addresses](images/02-ethernet-mac-addresses.png)

![Dormitory network topology showing hosts behind unsecured Apple Wi-Fi router](images/03-dorm-network-topology.jpg)

### 3. Step 2 - Pivoting on Target Keyword (`tuckrige`)

Because Layer 2/3 addresses alone do not identify the sender, the next pivot searched all captured packet payloads for the victim's surname:

```text
frame contains "tuckrige"
```

This returned three high-value packets directly involving `192.168.15.4`:
* **Frame `80614` (HTTP POST):** `192.168.15.4` -> `69.80.225.91` (`www.sendanonymousemail.net`)
* **Frame `83601` (HTTP POST):** `192.168.15.4` -> `69.25.94.22` (`www.willselfdestruct.com`)
* **Frame `90426` (YMSG):** Yahoo Messenger traffic to `192.168.15.4`

![Wireshark frame contains tuckrige filter isolating HTTP POST and YMSG evidence](images/04-frame-contains-tuckrige.png)

### 4. Step 3 - Reconstructing Anonymous Email Payloads & OS Fingerprinting

Following **TCP Stream `1701`** (`www.willselfdestruct.com`) and **TCP Stream `1631`** (`www.sendanonymousemail.net`) confirmed the exact harassing messages sent from `192.168.15.4`:
* **Recipient:** `to=lilytuckrige@yahoo.com`
* **Subject:** `you can't find us` (`you+can%27t+find+us`)
* **Message Body:** `"and you can't hide from us. Stop teaching. Start running."`
* **Endpoint Fingerprint (`User-Agent`):** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)` -> Identifies **Microsoft Internet Explorer 6.0** running on **Windows XP Service Pack 2**.

![Follow TCP Stream 1701 showing HTTP POST threat to willselfdestruct.com and MSIE 6.0 User-Agent](images/05-stream-1701-willselfdestruct.png)

![Follow TCP Stream 1631 showing HTTP POST to sendanonymousemail.net](images/06-stream-1631-sendanonymousemail.png)

### 5. Step 4 - Attributing Host `192.168.15.4` via Unencrypted Webmail Cookies

To tie host `192.168.15.4` to an identifiable user account during the same session window, traffic was filtered for Google webmail activity originating from that exact IP:

```text
ip.src == 192.168.15.4 && frame contains "gmail"
```

![Wireshark filter isolating HTTP Gmail requests from 192.168.15.4](images/07-gmail-http-requests.png)

Following **TCP Stream `1612`** (Frame `78990`, `192.168.15.4` -> `74.125.19.17`) and expanding the **Hypertext Transfer Protocol -> Cookie** headers exposed the exact authenticated Gmail identity alongside the identical `MSIE 6.0; Windows NT 5.1; SV1` User-Agent and Apple router MAC (`00:17:f2:e2:c0:ce`):

```text
Cookie pair: gmailchat=jcoachj@gmail.com/475090
```

![Follow TCP Stream 1612 exposing gmailchat=jcoachj@gmail.com in HTTP Cookie header](images/08-stream-1612-gmail-cookie.png)

### 6. Forensic Conclusion

| Evidence Element | Confirmed Finding |
| :--- | :--- |
| **Attributed Suspect** | **Johnny Coach** (`jcoachj@gmail.com`) |
| **Attacking Host & Fingerprint** | `192.168.15.4` running Windows XP SP2 (`Windows NT 5.1; SV1`) + Internet Explorer 6.0 |
| **Network Pivot Path** | Connected wirelessly to an open, password-free Apple Wi-Fi router (`00:17:f2:e2:c0:ce`) in Alice, Barbara, and Candice's dorm room |
| **Forensic Continuity** | Authenticated to `mail.google.com`, submitted anonymous threats via `sendanonymousemail.net` and `willselfdestruct.com` within the same session with no DHCP lease change or browser discrepancy |

---

## Part 2: Core Wireshark Dissection & Intrusion Triage Reference

Across three additional hands-on Wireshark analysis labs, the following defensive packet inspection techniques were practiced and validated:

### 1. Cleartext Intrusion & Backdoor Account Discovery
* **Stream & Sequence Tracking:** Located specific sessions by filtering raw TCP sequence numbers (`tcp.seq_raw == 3114686457`) to map directly to `tcp.stream eq 0`, then reconstructed cleartext ASCII sessions via **Follow -> TCP Stream**.
* **Attacker Command Timeline (`tcp.stream eq 1`):** Identified initial `SYN` epoch timestamp (`1461255864.227072000`), confirmed privilege level via `whoami` (`root`), extracted login telemetry via `finger` (`Apr 21 12:08` on `tty2`), and uncovered a newly created persistence account:
  * **Backdoor Command:** `adduser marcelle` with password `password`
  * **Password Hash Scheme:** Identified `$6$` prefix in `/etc/shadow` output (`marcelle:$6$jWMiRdjv$...`), confirming **SHA-512** cryptographic hashing.

### 2. TCP Anomaly & Performance Triage
* **Expert Info Filtering:** Applied `_ws.expert` and `_ws.expert.severity != ok` to isolate transport-layer faults.
* **Anomaly Breakdown:**
  * **TCP Out-of-Order:** Segments arriving outside expected sequence progression.
  * **TCP Dup ACK:** Receiver signaling a missing segment (triggering fast retransmit).
  * **TCP Retransmission / Spurious Retransmission:** Sender re-sending unacknowledged segments after timeout (or unnecessarily when original packets were merely delayed, degrading throughput).
  * **Root Cause Pattern:** Out-of-order arrivals triggered duplicate ACKs, cascading into repeated TCP retransmissions.

### 3. Layer 2, Telemetry & Application Protocol Dissection
* **ARP & EtherType Decoding:** Filtered `arp` to map `192.168.56.101` -> `08:00:27:fa:25:8e` and verified Ethernet II protocol type **`0x0800`** (`IPv4`).
* **Bidirectional Host Filtering:** Isolated specific host conversations with `ip.addr == 192.168.3.131 && ip.addr == 206.108.207.138`.
* **DNS Authoritative & Transaction Inspection:** Matched DNS transaction IDs (`0xb363`, `0x67d1`) to enumerate authoritative `.com` nameservers (`a` through `m.gtld-servers.net`) and resolve queried domains (`r.turn.com`).
* **Network Monitoring & Discovery Protocols:**
  * **InMon sFlow (UDP `6343`):** Dissected multi-vendor flow-sampling datagrams (`v5`), extracting sampling rate (`1 out of 60 packets`) and dropped-packet counts (`778,791` on sequence `1898189`).
  * **Aruba Discovery Protocol (ADP):** Identified Layer 2 proprietary discovery frames used by Aruba APs to locate wireless controllers (analogous to CDP/LLDP).
* **Legacy Cleartext Application Protocols:** Reconstructed HTTP ad-tracking flows (`application/x-shockwave-flash`, `atdmt.com` referers/cookies), `CSISHttpReq` API requests (`Cache-Control: no-cache`), and MSN Messenger (`msnms`, TCP port `1863`) chat sessions.
