# CHG-001 — Melbourne LAN Deployment

| Field | Details |
|---|---|
| Date | 2026-12-02 |
| Environment | Cisco Packet Tracer — personal lab |
| Status | Implemented; local acceptance checklist reported complete |
| Devices | R-MEL-01, SW-MEL-01, three Melbourne PCs |
| Risk | Low (isolated simulation) |

## Objective and scope
Establish three departmental broadcast domains at Melbourne HQ, provide automatic IPv4 addressing and enable inter-VLAN routing. Access restrictions and WAN routing are outside this change.

## Implementation

| VLAN | Name | Subnet | Router interface | Default gateway |
|---|---|---|---|---|
| 10 | STAFF | 10.10.10.0/24 | Gi0/0.10 | 10.10.10.1 |
| 20 | IT | 10.10.20.0/24 | Gi0/0.20 | 10.10.20.1 |
| 30 | GUEST | 10.10.30.0/24 | Gi0/0.30 | 10.10.30.1 |

1. Create VLANs and assign departmental access ports on SW-MEL-01.
2. Configure Gi0/1 as an 802.1Q trunk allowing VLANs 10, 20 and 30.
3. Enable R-MEL-01 Gi0/0 and configure one tagged subinterface per VLAN.
4. Configure local DHCP pools MEL-STAFF, MEL-IT and MEL-GUEST, excluding .1–.20 in each /24 subnet.
5. Set endpoints to DHCP and verify addressing and local connectivity.

The port assignments in the addressing plan are the intended mapping; confirm against the saved switch configuration.

## Verification

| Check | Result | Evidence |
|---|---|---|
| VLAN membership, trunk and router subinterfaces | Pass — operator reported | `show vlan brief`, `show interfaces trunk`, `show ip interface brief` |
| Staff DHCP | Pass — CLI observed: 10.10.10.21 | [Melbourne DHCP](../evidence/melbourne-dhcp.txt) |
| IT DHCP | Pass — CLI observed: 10.10.20.21 | Same as above |
| Guest DHCP | Pass — CLI observed: 10.10.30.21 | Same as above |
| Gateway and inter-VLAN reachability | Pass — operator reported | Endpoint ping output to be archived |

## Rollback plan
Restore the pre-change Packet Tracer copy if available. Otherwise, remove only the newly introduced DHCP pools, exclusions, subinterfaces and VLAN/trunk settings as appropriate, returning the devices to their previous state. This would interrupt the new LAN services. Rollback was not executed in this lab record.

## Outcome
The Melbourne DHCP server allocated addresses in all three intended subnets. The local acceptance checklist was reported complete. Guest-to-corporate access remains intentionally unrestricted until CHG-004.
