# Module 06: Hot Standby DHCP Failover, Outage Testing, Reservations, and Stale PTR Cleanup

> **Lab Reference:** Microsoft II: Administering Windows Server, Lab 7 (*DHCP and DNS Combined!*).

## Lab Objective

Deliver high availability for IP addressing by configuring **Hot Standby DHCP Failover** between `JJ-DHCP-01` (Primary) and `JJ-DC-02` (Standby), proving resilience during a simulated primary server outage, binding a deterministic IP reservation via MAC address, replicating failover scopes, and manually purging stale Reverse Lookup Zone PTR records left behind after IP reassignment.

## Environment Specifics

| Parameter | Configuration |
| :--- | :--- |
| **Failover Relationship** | `jj-dhcp-01.justjuice.io` (Active) <-> `jj-dc-02.justjuice.io` (Standby) |
| **Failover Mode** | Hot Standby (5% addresses reserved for standby, MCLT 1 hr, State Switchover disabled, Message Authentication enabled) |
| **Protected Scopes** | `10.10.49.0/24` and `172.16.1.0/24` |
| **Client Reservation** | `JJ-WINCLIENT-01` -> `10.10.49.4` bound to MAC `f6d00dd542d6` (DHCP only) |

## Implementation Summary

1. **Standby Partner Deployment:** Installed and AD-authorized the DHCP Server role on `JJ-DC-02` (`Get-WindowsFeature` confirmed `DHCP` and `RSAT-DHCP` installed).
2. **Hot Standby Failover Configuration:** Linked both IPv4 scopes into a Hot Standby failover relationship from `JJ-DHCP-01` to `JJ-DC-02` and verified **Normal** state on both scopes inside `JJ-DC-02`'s DHCP Manager.
3. **Live Outage Failover Test:**
   - Powered off primary server `JJ-DHCP-01` and confirmed unreachability from `JJ-WINCLIENT-01` (`ping jj-dhcp-01 -n 2` timed out).
   - Executed `ipconfig /release` followed by `ipconfig /renew`; `JJ-WINCLIENT-01` seamlessly reacquired `10.10.49.2/24` with full gateway and DNS options from standby partner `JJ-DC-02`.
4. **DHCP Reservations & Scope Replication:**
   - Retrieved client NIC MAC address (`Get-NetAdapter`) and created a manual reservation assigning `10.10.49.4` to `JJ-WINCLIENT-01`, then tested lease-to-reservation conversion (confirming reservation IP changes require deleting and recreating the reservation).
   - Documented failover scope replication (`Replicate Failover Scopes` or scheduled PowerShell `Invoke-DhcpServerv4FailoverReplication -Force`) since reservations do not automatically replicate across failover partners.
5. **Stale Reverse DNS (PTR) Remediation:**
   - Moving `JJ-WINCLIENT-01` from `10.10.49.2` to reserved IP `10.10.49.4` updated the Forward Lookup Zone A record via Dynamic DNS, but left behind an orphaned PTR record (`2.49.10.10.in-addr.arpa`) in `49.10.10.in-addr.arpa`.
   - Located, documented, and manually purged the stale `10.10.49.2` PTR record, leaving only the valid `10.10.49.4` PTR entry.

## Operational Takeaways

- Unvalidated redundancy is an assumption; simulating an outage via power-off and `ipconfig /release` + `/renew` proves real continuity.
- Changing client IP assignments can leave stale PTR records in Reverse Lookup Zones until scavenging runs, requiring proactive verification during server or reservation changes.

## Verified Lab Evidence

### Figure 1: Get-WindowsFeature confirming DHCP Server and RSAT-DHCP installed on JJ-DC-02
![Get-WindowsFeature confirming DHCP Server and RSAT-DHCP installed on JJ-DC-02](./images/01-dc02-dhcp-role-installed.png)

### Figure 2: Server Manager notification confirming post-deployment DHCP authorization completed on JJ-DC-02
![Server Manager notification confirming post-deployment DHCP authorization completed on JJ-DC-02](./images/02-dc02-dhcp-authorized.png)

### Figure 3: Scope 10.10.49.0 Failover Properties on JJ-DC-02 confirming Hot Standby mode (Normal, 5% reserved)
![Scope 10.10.49.0 Failover Properties on JJ-DC-02 confirming Hot Standby mode (Normal, 5% reserved)](./images/03-failover-scope-10-10-49-standby.png)

### Figure 4: Scope 172.16.1.0 Failover Properties on JJ-DC-02 confirming Hot Standby mode (Normal, 5% reserved)
![Scope 172.16.1.0 Failover Properties on JJ-DC-02 confirming Hot Standby mode (Normal, 5% reserved)](./images/04-failover-scope-172-16-1-standby.png)

### Figure 5: Simulated outage verification: ping jj-dhcp-01 timing out while primary DHCP server is powered off
![Simulated outage verification: ping jj-dhcp-01 timing out while primary DHCP server is powered off](./images/05-failover-test-primary-down-ping.png)

### Figure 6: ipconfig /release and /renew restoring 10.10.49.2 seamlessly via Hot Standby partner JJ-DC-02
![ipconfig /release and /renew restoring 10.10.49.2 seamlessly via Hot Standby partner JJ-DC-02](./images/06-failover-test-release-renew.png)

### Figure 7: Manual DHCP Reservation binding 10.10.49.4 to JJ-WINCLIENT-01 MAC address f6d00dd542d6
![Manual DHCP Reservation binding 10.10.49.4 to JJ-WINCLIENT-01 MAC address f6d00dd542d6](./images/07-dhcp-reservation-winclient01.png)

### Figure 8: Stale PTR record for old lease IP 10.10.49.2 identified in 49.10.10.in-addr.arpa prior to cleanup
![Stale PTR record for old lease IP 10.10.49.2 identified in 49.10.10.in-addr.arpa prior to cleanup](./images/08-stale-ptr-record-before-cleanup.png)

### Figure 9: Reverse Lookup Zone 49.10.10.in-addr.arpa after stale PTR removal showing only 10.10.49.4
![Reverse Lookup Zone 49.10.10.in-addr.arpa after stale PTR removal showing only 10.10.49.4](./images/09-clean-rlz-ptr-after-cleanup.png)
