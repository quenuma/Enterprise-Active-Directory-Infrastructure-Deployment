
# Infrastructure Testing and Validation Evidence

### Objective

Validate the network infrastructure required to support
NMG's enterprise identity services.

### External Network Connectivity Test

**Command:** `ping 8.8.8.8`

**Expected Result:** Successful external IP connectivity.

**Actual Result:** Four packets received with 0% packet loss.

**Status:** Passed



### DNS Resolution Test

**Command:** `ping google.com`

**Expected Result:** Successful hostname resolution and external connectivity.

**Actual Result:** Hostname successfully resolved with 0% packet loss.

**Status:** Passed



### Final Network Connectivity Verification

Connectivity tests were executed to validate gateway communication, internet connectivity, and DNS resolution.

| Test | Actual Result | Status |
| --- | --- | --- |
| Gateway ICMP connectivity | 100% packet loss | Failed |
| External IP connectivity | 0% packet loss | Passed |
| External DNS resolution | Successful | Passed |



### Gateway ARP Verification

**Command:** `arp -a`

**Expected Result:** The gateway IP address resolves to a MAC address.

**Actual Result:** A dynamic ARP entry was identified
for gateway 192.168.100.1.

**Status:** Passed



### Validation Summary

External network connectivity and external DNS resolution
were successfully validated.

The gateway was successfully resolved through ARP;
however, ICMP echo requests to the gateway timed out.

Host firewall filtering is a potential cause and
requires further verification.

Active Directory domain DNS validation will be performed
following Domain Controller deployment.
