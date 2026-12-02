# Acceptance Test Report — Enterprise Network v1.0

**Date:** 2026-12-02  
**Environment:** Cisco Packet Tracer — personal lab  
**Scope:** CHG-001, CHG-002 and CHG-003 (pre-security baseline)

## Test status definitions
- **PASS (CLI):** supported by actual command output supplied during the lab review.
- **PASS (reported):** operator confirmed the Melbourne checklist was complete; individual raw outputs have not been supplied for independent review.
- **PENDING:** actual test result has not been supplied; update after running the test or locating existing evidence.

## Test matrix

| ID | Test / device | Expected result | Actual result | Status |
|---|---|---|---|---|
| T01 | MEL switch VLAN membership | VLANs 10/20/30 with intended access ports | Checklist complete | PASS (reported) |
| T02 | MEL trunk | Gi0/1 carries VLANs 10/20/30 | Checklist complete | PASS (reported) |
| T03 | MEL router subinterfaces | All three up/up | Checklist complete | PASS (reported) |
| T04 | MEL Staff DHCP | Valid address in 10.10.10.0/24, from .21 | 10.10.10.21 | PASS (CLI) |
| T05 | MEL IT DHCP | Valid address in 10.10.20.0/24, from .21 | 10.10.20.21 | PASS (CLI) |
| T06 | MEL Guest DHCP | Valid address in 10.10.30.0/24, from .21 | 10.10.30.21 | PASS (CLI) |
| T07 | MEL Staff to gateway and other local VLANs | Pings succeed | Checklist complete | PASS (reported) |
| T08 | SYD switch VLANs and trunk | Correct VLAN membership and trunk | Not supplied | PENDING |
| T09 | SYD router subinterfaces | All three up/up | Not supplied | PENDING |
| T10 | SYD Staff DHCP | Valid address in 10.20.10.0/24, from .21 | 10.20.10.21 | PASS (CLI) |
| T11 | SYD IT DHCP | Valid address in 10.20.20.0/24, from .21 | 10.20.20.21 | PASS (CLI) |
| T12 | SYD Guest DHCP | Valid address in 10.20.30.0/24, from .21 | 10.20.30.21 | PASS (CLI) |
| T13 | SYD Staff to gateway and other local VLANs | Pings succeed | Not supplied | PENDING |
| T14 | Serial link status and direct WAN ping | Both up/up; peer ping succeeds | Not supplied as separate test | PENDING |
| T15 | OSPF adjacency on Sydney | Neighbour 1.1.1.1 in FULL state | FULL/- via S0/3/0 | PASS (CLI) |
| T16 | Sydney routing table | Three Melbourne LANs learned via OSPF | All three installed, [110/65] via 10.255.0.1 | PASS (CLI) |
| T17 | Melbourne routing table | Three Sydney LANs learned via OSPF | Not supplied | PENDING |
| T18 | MEL Staff to SYD Staff/IT/Guest | All pings succeed | Not supplied | PENDING |
| T19 | SYD Staff to MEL Staff/IT/Guest | All pings succeed | Not supplied | PENDING |
| T20 | MEL Staff traceroute to SYD Staff | Path traverses both routers and reaches endpoint | Not supplied | PENDING |
| T21 | Endpoint masks and gateways | /24 mask and correct .1 gateway | MEL checklist reported complete; SYD not supplied | PENDING |

## Evidence index
- [Melbourne DHCP](../evidence/melbourne-dhcp.txt)
- [Sydney DHCP](../evidence/sydney-dhcp.txt)
- [OSPF neighbours](../evidence/ospf-neighbours.txt)
- [Routing tables](../evidence/routing-tables.txt)
- [Connectivity screenshot](../evidence/connectivity-tests.png)
- Additional VLAN, interface and endpoint logs may be archived separately.

The above evidence paths are intended filenames; ensure each file exists and contains actual results before publishing.

## Summary and release decision
- 8 tests passed based on supplied CLI evidence.
- 4 tests passed based on the operator's Melbourne checklist confirmation.
- 9 tests remain pending recorded results.
- No failed tests were reported in the supplied results.

The baseline configuration and supplied routing evidence can be archived now. Complete or document pending tests before marking the baseline fully accepted. Guest isolation, WAN failover, NAT and monitoring are not within the v1.0 acceptance scope and will be tested in later changes.
