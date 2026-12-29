# Module 04: Redundant DNS Architecture, Reverse Lookup Zones, Scavenging, and BPA

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 5 (*DNS is Ready to Rock!*).

## Lab Objective

Harden and engineer the `justjuice.io` DNS infrastructure to enterprise standards: implement Microsoft-recommended cross-DC DNS client ordering, build Reverse Lookup Zones (RLZs) for both internal subnets, convert infrastructure server records to static before enabling 7-day Aging and Scavenging, create replicated static A/PTR records for non-Windows network devices, and audit compliance using the DNS Best Practices Analyzer (BPA).

## Environment Specifics

| Parameter | Configuration |
| :--- | :--- |
| **`JJ-DC-01` DNS Order** | Preferred: `10.10.49.145` (`JJ-DC-02`), Alternate: `127.0.0.1` |
| **`JJ-DC-02` DNS Order** | Preferred: `10.10.49.144` (`JJ-DC-01`), Alternate: `127.0.0.1` |
| **Reverse Lookup Zones** | `49.10.10.in-addr.arpa` (`10.10.49.0/24`) and `1.16.172.in-addr.arpa` (`172.16.1.0/24`) |
| **Scavenging Policy** | Zone-level & Server-level automatic scavenging enabled (7-day interval) |
| **Manual Static Record** | `Router.justjuice.io` -> `10.10.49.1` (A + auto-generated PTR, replicated across both DCs) |

## Implementation Summary

1. **Cross-DC Redundant DNS Ordering:** Configured each Domain Controller to query its partner DC first and its own loopback (`127.0.0.1`) second to prevent boot-time AD replication islands and logon delays. Verified with `Get-NetIPConfiguration -All`.
2. **Dual-Subnet Reverse Lookup Zones & PTR Validation:**
   - Created AD-integrated RLZs for `10.10.49.x` and `172.16.1.x`.
   - Triggered dynamic PTR registration (`ipconfig /registerdns` and A-record PTR sync for `JJ-DHCP-01`) and verified reverse resolution with `nslookup 10.10.49.145` and `nslookup 172.16.1.21`.
3. **DNS Hygiene (Static Protection + Aging & Scavenging):**
   - Enabled **Advanced View** in DNS Manager to inspect timestamps and built-in system zones.
   - Converted `JJ-DHCP-01`'s dynamic A record to **static** (unchecking *Delete this record when it becomes stale*) so scavenging would never delete critical infrastructure.
   - Enabled 7-day Aging on the `justjuice.io` FLZ and 7-day automatic scavenging on both `JJ-DC-01` and `JJ-DC-02`.
4. **Manual Infrastructure Record & BPA Compliance:**
   - Added static Host (A) + PTR records for `Router` (`10.10.49.1`) on `JJ-DC-01`, confirmed AD replication to `JJ-DC-02`, and verified bidirectional `nslookup`.
   - Audited DNS standards via Server Manager GUI BPA on `JJ-DC-02` and PowerShell on `JJ-DC-01`:
     ```powershell
     Invoke-BPAModel -ModelId "Microsoft/Windows/DNSServer"
     Get-BpaResult -ModelId "Microsoft/Windows/DNSServer"
     ```

## Operational Takeaways

- Never enable DNS scavenging before auditing static infrastructure records; stamped server records can be silently purged and break core services.
- Combining Forward and Reverse Lookup Zones with BPA auditing ensures reliable name resolution for logging, monitoring, and compliance frameworks.

## Verified Lab Evidence

### Figure 1: Get-NetIPConfiguration on JJ-DC-02 showing cross-DC primary DNS (10.10.49.144) and loopback secondary (127.0.0.1)
![Get-NetIPConfiguration on JJ-DC-02 showing cross-DC primary DNS (10.10.49.144) and loopback secondary (127.0.0.1)](./images/01-dc02-redundant-dns-order.png)

### Figure 2: Get-NetIPConfiguration on JJ-DC-01 showing cross-DC primary DNS (10.10.49.145) and loopback secondary (127.0.0.1)
![Get-NetIPConfiguration on JJ-DC-01 showing cross-DC primary DNS (10.10.49.145) and loopback secondary (127.0.0.1)](./images/02-dc01-redundant-dns-order.png)

### Figure 3: nslookup 10.10.49.145 confirming reverse PTR resolution to JJ-DC-02.justjuice.io
![nslookup 10.10.49.145 confirming reverse PTR resolution to JJ-DC-02.justjuice.io](./images/03-nslookup-rlz-dc02.png)

### Figure 4: nslookup 172.16.1.21 confirming reverse PTR resolution via the 1.16.172.in-addr.arpa zone
![nslookup 172.16.1.21 confirming reverse PTR resolution via the 1.16.172.in-addr.arpa zone](./images/04-nslookup-rlz-dhcp01.png)

### Figure 5: JJ-DC-02 DNS Properties showing automatic scavenging of stale records enabled with a 7-day period
![JJ-DC-02 DNS Properties showing automatic scavenging of stale records enabled with a 7-day period](./images/05-dc02-dns-scavenging-7days.png)

### Figure 6: Forward and reverse nslookup verification for manually created Router record (10.10.49.1)
![Forward and reverse nslookup verification for manually created Router record (10.10.49.1)](./images/06-nslookup-router-forward-reverse.png)

### Figure 7: Server Manager DNS Best Practices Analyzer (BPA) scan output on JJ-DC-02
![Server Manager DNS Best Practices Analyzer (BPA) scan output on JJ-DC-02](./images/07-dns-bpa-gui-dc02.png)

### Figure 8: PowerShell Get-BpaResult Microsoft/Windows/DNSServer compliance output on JJ-DC-01
![PowerShell Get-BpaResult Microsoft/Windows/DNSServer compliance output on JJ-DC-01](./images/08-dns-bpa-powershell-dc01.png)
