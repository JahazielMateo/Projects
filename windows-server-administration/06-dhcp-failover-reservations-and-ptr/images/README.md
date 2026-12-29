# Extracted Screenshots for `06-dhcp-failover-reservations-and-ptr`

Total screenshots included: **9**

- `01-dc02-dhcp-role-installed.png`: Get-WindowsFeature confirming DHCP Server and RSAT-DHCP installed on JJ-DC-02
- `02-dc02-dhcp-authorized.png`: Server Manager notification confirming post-deployment DHCP authorization completed on JJ-DC-02
- `03-failover-scope-10-10-49-standby.png`: Scope 10.10.49.0 Failover Properties on JJ-DC-02 confirming Hot Standby mode (Normal, 5% reserved)
- `04-failover-scope-172-16-1-standby.png`: Scope 172.16.1.0 Failover Properties on JJ-DC-02 confirming Hot Standby mode (Normal, 5% reserved)
- `05-failover-test-primary-down-ping.png`: Simulated outage verification: ping jj-dhcp-01 timing out while primary DHCP server is powered off
- `06-failover-test-release-renew.png`: ipconfig /release and /renew restoring 10.10.49.2 seamlessly via Hot Standby partner JJ-DC-02
- `07-dhcp-reservation-winclient01.png`: Manual DHCP Reservation binding 10.10.49.4 to JJ-WINCLIENT-01 MAC address f6d00dd542d6
- `08-stale-ptr-record-before-cleanup.png`: Stale PTR record for old lease IP 10.10.49.2 identified in 49.10.10.in-addr.arpa prior to cleanup
- `09-clean-rlz-ptr-after-cleanup.png`: Reverse Lookup Zone 49.10.10.in-addr.arpa after stale PTR removal showing only 10.10.49.4
