# Extracted Screenshots for `02-reconnaissance-and-osint`

Total screenshots included: **15**

- `01-wayback-machine-chuckeasttom.png`: Archive.org Wayback Machine historical capture timeline for chuckeasttom.com
- `02-netcraft-network-report.png`: Netcraft Site Report showing hosting provider, nameservers, and IPv4 delegation
- `03-netcraft-ip-delegation.png`: Netcraft IPv4 delegation hierarchy and SSL/TLS posture
- `04-superscan-host-discovery.png`: SuperScan 4.1 host discovery run against resolved IP
- `05-wireshark-follow-tcp-stream.png`: Wireshark Follow TCP Stream reconstructing client-server conversation
- `06-wireshark-stream-and-frames.png`: Wireshark packet list correlated with TCP stream and IPv4 headers
- `07-wireshark-protocol-layers.png`: Wireshark protocol encapsulation breakdown (Ethernet II, IPv4, TCP)
- `08-wireshark-filter-tcp-443.png`: Wireshark display filter tcp.port == 443 isolating TLS handshakes
- `09-nmap-timing-t5-scan.png`: Nmap -T5 fast timing scan identifying 9 open TCP ports on 192.168.0.12
- `10-nmap-timing-t1-stealth.png`: Nmap -T1 sneaky timing scan progress comparison
- `11-nmap-protocol-so-and-window-sw.png`: Nmap -sO IP protocol scan and -sW TCP window scan on 192.168.0.12
- `12-nmap-window-scan-sw.png`: Nmap -sW TCP window scan reporting all 1,000 ports filtered
- `13-nmap-syn-ss-and-protocol-so.png`: Nmap -sS SYN stealth scan and -sO IP protocol scan outputs
- `14-nmap-xml-output-split.png`: Split Nmap -sS and -sO commands exporting owasp_syn.xml and owasp_proto.xml
- `15-recon-ng-subdomains.png`: Recon-ng hackertarget module enumerating chuckeasttom.com subdomains
