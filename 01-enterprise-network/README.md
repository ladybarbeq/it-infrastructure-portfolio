# Multi-Site Enterprise Network Infrastructure

**Project status:** In development — v1.0 baseline implemented  
**Environment:** Cisco Packet Tracer  
**Project type:** Personal Infrastructure Lab  
**Role:** Network Designer and Implementer

## Project Overview

This project simulates the design, implementation and operation of a multi-site enterprise network connecting Melbourne and Sydney branch offices.

The project demonstrates practical networking skills relevant to junior network engineering, infrastructure support and network operations roles.

The infrastructure is developed incrementally using change management, configuration baselines, acceptance testing and technical documentation.

## Business Requirements

- Provide network connectivity across multiple branch offices.
- Segment departmental traffic using VLANs.
- Automate endpoint IP address allocation.
- Enable inter-VLAN and inter-site communication.
- Implement dynamic routing between branch offices.
- Establish a scalable foundation for security, redundancy and network monitoring.

## Network Architecture

The current implementation consists of:

- 2 Cisco 2911 routers
- 2 Cisco 2960 switches
- 6 endpoint devices
- 6 departmental LAN subnets
- 1 point-to-point serial WAN connection
- Single-area OSPF routing

## Technologies Implemented

| Technology | Purpose |
|---|---|
| VLANs | Departmental network segmentation |
| IEEE 802.1Q | Trunking and VLAN identification |
| Router-on-a-stick | Inter-VLAN routing |
| DHCP | Dynamic IP address allocation |
| IPv4 subnetting | Structured network addressing |
| Serial WAN | Inter-site connectivity |
| OSPFv2 | Dynamic route exchange |

## IP Addressing

| Site | VLAN | Department | Subnet |
|---|---|---|---|
| Melbourne | 10 | Staff | 10.10.10.0/24 |
| Melbourne | 20 | IT | 10.10.20.0/24 |
| Melbourne | 30 | Guest | 10.10.30.0/24 |
| Sydney | 10 | Staff | 10.20.10.0/24 |
| Sydney | 20 | IT | 10.20.20.0/24 |
| Sydney | 30 | Guest | 10.20.30.0/24 |
| WAN | N/A | MEL–SYD | 10.255.0.0/30 |

## Implementation Milestones

| Change ID | Description | Status |
|---|---|---|
| CHG-001 | Melbourne LAN deployment | Completed |
| CHG-002 | Sydney LAN deployment | Implemented |
| CHG-003 | Serial WAN and OSPF routing | Implemented |
| CHG-004 | Extended ACLs and guest network restrictions | Planned |
| CHG-005 | Brisbane expansion and WAN redundancy | Planned |
| CHG-006 | Internet connectivity and NAT | Planned |
| CHG-007 | Layer 2 redundancy and network hardening | Planned |
| CHG-008 | Network monitoring and automation | Planned |

## Verification Results

The following results have been observed through Cisco IOS verification commands:

- Successful DHCP allocation across all six departmental subnets.
- Established OSPF adjacency in the FULL state.
- Successful dynamic learning of Melbourne LAN routes on the Sydney router.
- Connected routes for all Sydney departmental networks and the WAN subnet.

Additional end-to-end connectivity and configuration verification evidence is maintained in the project documentation.

## Key Skills Demonstrated

- Enterprise network design
- Cisco IOS configuration
- VLAN segmentation and trunking
- Dynamic routing
- DHCP administration
- Network verification and troubleshooting
- Technical documentation
- Configuration and change management

## Future Development

The next development phase will introduce extended access control lists to restrict guest access to corporate resources.

Subsequent phases will implement WAN failover, NAT/PAT, Layer 2 redundancy, infrastructure hardening and network monitoring.

## Disclaimer

This project is a simulated personal lab created for professional development. It does not represent a production network or a commercial client deployment.