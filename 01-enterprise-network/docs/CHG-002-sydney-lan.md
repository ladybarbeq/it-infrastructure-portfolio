# CHG-002 — Sydney LAN Deployment

| Field | Details |
|---|---|
| Date | 2026-12-02 |
| Environment | Cisco Packet Tracer — personal lab |
| Status | Implemented; additional acceptance evidence to archive |
| Devices | R-SYD-01, SW-SYD-01, three Sydney PCs |
| Dependency | CHG-001 addressing and segmentation design |
| Risk | Low (isolated simulation) |

## Objective and scope
Replicate the Melbourne departmental LAN design at Sydney using a separate site-specific IPv4 address range. Reuse VLAN IDs without extending Layer 2 broadcast domains between offices.

## Implementation

| VLAN | Name | Subnet | Router interface | Default gateway |
|---|---|---|---|---|
| 10 | STAFF | 10.20.10.0/24 | Gi0/0.10 | 10.20.10.1 |
| 20 | IT | 10.20.20.0/24 | Gi0/0.20 | 10.20.20.1 |
| 30 | GUEST | 10.20.30.0/24 | Gi0/0.30 | 10.20.30.1 |

1. Create departmental VLANs and configure access ports on SW-SYD-01.
2. Configure Gi0/1 as an 802.1Q trunk to the router.
3. Configure Gi0/0.10, Gi0/0.20 and Gi0/0.30 on R-SYD-01 with the designated gateway addresses.
4. Configure DHCP pools SYD-STAFF, SYD-IT and SYD-GUEST with .1–.20 reserved in each subnet.
5. Configure the endpoints to obtain addressing automatically.

The exact switch port assignments, DHCP exclusions and pool names should be checked against the running configuration before publication.

## Verification

| Check | Result | Evidence |
|---|---|---|
| Staff DHCP | Pass — CLI observed: 10.20.10.21 | [Sydney DHCP](../evidence/sydney-dhcp.txt) |
| IT DHCP | Pass — CLI observed: 10.20.20.21 | Same as above |
| Guest DHCP | Pass — CLI observed: 10.20.30.21 | Same as above |
| All three LAN subnets installed as connected routes | Pass — CLI observed | `show ip route` on R-SYD-01 |
| VLAN membership and trunk settings | Awaiting archived CLI | `show vlan brief`, `show interfaces trunk` |
| Endpoint gateway and inter-VLAN connectivity | Awaiting recorded test results | Endpoint `ipconfig` and `ping` |

## Rollback plan
Restore the pre-Sydney lab copy if available, or remove the Sydney-specific LAN configuration while retaining the Melbourne baseline. If WAN routing has already been enabled, coordinate removal of Sydney route advertisements to avoid stale assumptions about reachability. Rollback was not executed.

## Outcome
All three Sydney DHCP allocations and connected LAN routes were confirmed in the supplied router output. Local end-to-end tests and switch configuration outputs should be archived to close the remaining evidence gaps.
