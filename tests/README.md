<div align="center">

# Tests
 
**Last updated:** 2026-12-02
 
This folder holds the test cases and results for the lab. Ranging from tests against the overall build to its network configurations.

</div>

<br>
<div align="center">

# Types of test

</div>
 
| Types | Covers |
|---|---|
| 1. Build Tests (BT) | Host, service, and tooling checks: reboot persistence, Wazuh port exposure, SSH (Secure Shell) key login, capture tooling, time sync, Tailscale access, packet capture export, and rollback |
| 2. Network Tests (NT) | Segmentation and connectivity checks: attacker and target isolation, IPv6 (Internet Protocol version 6) policy, Wazuh agent reporting, and the host-to-guest connectivity ladder |
 

<br>
<div align="center">

# Lists of Tests

</div>


**1. Build Tests**

<div align="center">

| ID | Title             |
|------|------------------------|
| [BT-01](../tests/BT01.md)    | Reboot persistence     |
| [BT-02](../tests/BT02.md)    | Wazuh exposure    |
| [BT-03](../tests/BT03.md)    | SSH |
| [BT-04](../tests/BT04.md) | Capture tooling |
| [BT-05](../tests/BT05.md)    | Time sync |
| [BT-06](../tests/BT06.md) | Tailscale |
| [BT-07](../tests/BT07.md)    | Pcap export |
| [BT-08](../tests/BT08.md)    | Rollback |

</div>

<br>

**2. Network Tests**

<div align="center">

| ID | Title             |
|------|------------------------|
| [NT-01](../tests/NT01.md)    | Isolation     |
| [NT-02](../tests/NT02.md)    | IPv6    |
| [NT-03](../tests/NT03.md)    | Agents |
| [NT-04](../tests/NT04.md) | Connectivity ladder |

</div>

<br>

<br>
<div align="center">

# Result Labels

</div>
 
- **Pending:** not run yet.
- **Partial:** Some parts of the test have been tested and passed.
- **Pass:** every pass criterion was met, and the evidence is linked.
- **Fail:** at least one criterion was not met. The issue is logged in [mitigations/](../mitigations/).
A component is **Verified** in the [status table](../README.md#status) only after its tests show Pass.
 
<br>
<div align="center">

# Test Entry Format

</div>
 
Each test uses the same fields:
 
- **ID and name**
- **Covers:** the component under test
- **Setup:** the state the lab must be in before the run
- **Steps:** what to do, in order
- **Pass criteria:** the observable result that counts as a pass
- **Result, date, evidence:** filled in after the run, with a link to a sanitized log or screenshot