<div align="center">

# Tests
 
**Last updated:** 2026-12-02
 
This folder holds the test cases and results for the lab. Ranging from tests against the overall build to its network configurations.

</div>

<br>
<div align="center">

# Files

</div>
 
| File | Covers |
|---|---|
| [build-tests.md](build-tests.md) | Host, services, and tooling: BT01, BT05 to BT09, BT11, BT12 |
| [network-tests.md](network-tests.md) | Segmentation and connectivity: BT02, BT03, BT04, BT10 |
 
<br>
<div align="center">

# Result Labels

</div>
 
- **Pending:** not run yet.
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