# Extracted Screenshots for `04-redundant-dns-scavenging-and-bpa`

Total screenshots included: **8**

- `01-dc02-redundant-dns-order.png`: Get-NetIPConfiguration on JJ-DC-02 showing cross-DC primary DNS (10.10.49.144) and loopback secondary (127.0.0.1)
- `02-dc01-redundant-dns-order.png`: Get-NetIPConfiguration on JJ-DC-01 showing cross-DC primary DNS (10.10.49.145) and loopback secondary (127.0.0.1)
- `03-nslookup-rlz-dc02.png`: nslookup 10.10.49.145 confirming reverse PTR resolution to JJ-DC-02.justjuice.io
- `04-nslookup-rlz-dhcp01.png`: nslookup 172.16.1.21 confirming reverse PTR resolution via the 1.16.172.in-addr.arpa zone
- `05-dc02-dns-scavenging-7days.png`: JJ-DC-02 DNS Properties showing automatic scavenging of stale records enabled with a 7-day period
- `06-nslookup-router-forward-reverse.png`: Forward and reverse nslookup verification for manually created Router record (10.10.49.1)
- `07-dns-bpa-gui-dc02.png`: Server Manager DNS Best Practices Analyzer (BPA) scan output on JJ-DC-02
- `08-dns-bpa-powershell-dc01.png`: PowerShell Get-BpaResult Microsoft/Windows/DNSServer compliance output on JJ-DC-01
