# Extracted Screenshots for `02-secondary-dc-and-replication`

Total screenshots included: **4**

- `01-aduc-domain-controllers-gc.png`: ADUC Domain Controllers OU confirming JJ-DC-01 and JJ-DC-02 both operating as Global Catalog (GC) servers
- `02-dcdiag-health-check.png`: dcdiag output confirming partition checks, LocatorCheck, and Intersite tests passed on JJ-DC-02
- `03-repadmin-showrepl.png`: repadmin /showrepl confirming successful RPC inbound replication across all 5 AD partitions from JJ-DC-01
- `04-repadmin-replsum.png`: repadmin /replsum verifying 0/5 replication failures across JJ-DC-01 and JJ-DC-02
