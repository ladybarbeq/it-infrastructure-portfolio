# CHG-003 — Serial WAN and OSPF Routing

| Field | Details |
|---|---|
| Date | 2026-12-02 |
| Environment | Cisco Packet Tracer — personal lab |
| Status | Implemented; OSPF adjacency and Sydney route learning verified |
| Devices | R-MEL-01, R-SYD-01 |
| Dependencies | CHG-001 and CHG-002 |
| Risk | Low (isolated simulation) |

## Objective
Connect Melbourne and Sydney using a point-to-point serial WAN and exchange departmental IPv4 routes dynamically using OSPFv2.

## WAN and routing design

| Parameter | Melbourne | Sydney |
|---|---|---|
| Interface | Serial0/3/0 | Serial0/3/0 |
| WAN IPv4 address | 10.255.0.1/30 | 10.255.0.2/30 |
| Serial role (design) | DTE | DCE |
| Clock rate (design) | Provided by DCE | 64000 bps |
| Encapsulation (design) | Cisco HDLC | Cisco HDLC |
| OSPF process (design) | 1 | 1 |
| OSPF router ID (design) | 1.1.1.1 | 2.2.2.2 |
| OSPF area | 0 | 0 |

Confirm clocking, encapsulation, process IDs and passive interfaces against device configuration and operational outputs. Sydney's DCE role was indicated by the clock symbol in the initial topology.

## Implementation
1. Assign /30 addresses to both serial interfaces and enable them.
2. Set clocking on the DCE end and use matching serial encapsulation.
3. Enable OSPFv2 in area 0 on both routers with unique router IDs.
4. Include each site's three /24 LAN networks and the shared /30 WAN network in OSPF.
5. Set LAN interfaces passive and the WAN interface non-passive so routing updates are exchanged only where required.
6. Verify adjacency, learned routes and end-to-end reachability.

## Observed verification
R-SYD-01 reported neighbour `1.1.1.1` at `10.255.0.1` on `Serial0/3/0` in `FULL/-` state, consistent with a fully established point-to-point OSPF adjacency.

| Destination learned on R-SYD-01 | Route type | Administrative distance | Cost | Next hop |
|---|---|---:|---:|---|
| 10.10.10.0/24 | OSPF intra-area | 110 | 65 | 10.255.0.1 |
| 10.10.20.0/24 | OSPF intra-area | 110 | 65 | 10.255.0.1 |
| 10.10.30.0/24 | OSPF intra-area | 110 | 65 | 10.255.0.1 |

Sydney also reported its local LAN and WAN networks as connected. No gateway of last resort was configured at the time of verification, which is expected before the internet/NAT phase.

Evidence: [OSPF neighbours](../evidence/ospf-neighbours.txt), [routing tables](../evidence/routing-tables.txt) (to be archived). Melbourne's routing table and endpoint ping/traceroute results have not yet been supplied for review.

## Rollback plan
Restore the pre-WAN baseline if available. For a targeted rollback, remove the newly configured OSPF process if it is dedicated to this lab change and disable the serial interfaces. Preserve local VLAN and DHCP configurations. Expect inter-site connectivity to be lost. Rollback was not executed.

## Outcome and limitations
OSPF adjacency and route learning on Sydney are confirmed. Complete bidirectional endpoint testing before declaring the entire WAN acceptance suite passed. The baseline has a single WAN path, no guest ACLs and no internet connectivity.
