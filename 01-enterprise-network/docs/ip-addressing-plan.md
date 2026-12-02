# IPv4 Addressing Plan — v1.0

**Date:** 2026-12-02  
**Scope:** Melbourne HQ and Sydney branch, Cisco Packet Tracer personal lab.

## Design principles
- Use private IPv4 addresses and a unique subnet for each site and department.
- Reuse departmental VLAN IDs across sites without bridging them over the routed WAN.
- Use /24 LAN networks and a /30 point-to-point WAN network.
- Reserve .1–.20 within each LAN for gateways and future infrastructure. DHCP is intended to allocate .21–.254.

## LAN addressing

| Site | VLAN | Department | Network/prefix | Gateway | DHCP range | Observed lease |
|---|---:|---|---|---|---|---|
| MEL | 10 | STAFF | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.21–10.10.10.254 | 10.10.10.21 |
| MEL | 20 | IT | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.21–10.10.20.254 | 10.10.20.21 |
| MEL | 30 | GUEST | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.21–10.10.30.254 | 10.10.30.21 |
| SYD | 10 | STAFF | 10.20.10.0/24 | 10.20.10.1 | 10.20.10.21–10.20.10.254 | 10.20.10.21 |
| SYD | 20 | IT | 10.20.20.0/24 | 10.20.20.1 | 10.20.20.21–10.20.20.254 | 10.20.20.21 |
| SYD | 30 | GUEST | 10.20.30.0/24 | 10.20.30.1 | 10.20.30.21–10.20.30.254 | 10.20.30.21 |

All LANs use mask 255.255.255.0, wildcard 0.0.0.255, 254 usable host addresses and 234 intended DHCP addresses after exclusions. The .0 and .255 addresses are the network and broadcast addresses, respectively. Actual leases may change.

## WAN addressing

| Device | Interface | Address | Mask | Role (design) |
|---|---|---|---|---|
| R-MEL-01 | S0/3/0 | 10.255.0.1/30 | 255.255.255.252 | DTE |
| R-SYD-01 | S0/3/0 | 10.255.0.2/30 | 255.255.255.252 | DCE |

WAN network: `10.255.0.0/30`; broadcast: `10.255.0.3`; OSPF wildcard: `0.0.0.3`. No DHCP on the WAN.

## Device and port mapping (intended)

| Endpoint | Switch | Access port | VLAN | Addressing |
|---|---|---|---:|---|
| MEL-STAFF-01 (PC0) | SW-MEL-01 | Fa0/11 | 10 | DHCP |
| MEL-IT-01 (PC1) | SW-MEL-01 | Fa0/12 | 20 | DHCP |
| MEL-GUEST-01 (PC2) | SW-MEL-01 | Fa0/13 | 30 | DHCP |
| SYD-STAFF-01 (PC3) | SW-SYD-01 | Fa0/11 | 10 | DHCP |
| SYD-IT-01 (PC4) | SW-SYD-01 | Fa0/12 | 20 | DHCP |
| SYD-GUEST-01 (PC5) | SW-SYD-01 | Fa0/13 | 30 | DHCP |

At each site, switch Gi0/1 connects to router Gi0/0 as an 802.1Q trunk. Router subinterfaces `.10`, `.20` and `.30` provide VLAN gateways. Verify the exact access port mapping against Packet Tracer or `show vlan brief` because initial screenshot labels overlap.

## Future allocation
Reserve a separate site range for Brisbane in a later change (proposed 10.30.x.0/24). Additional WAN links, management networks and server segments will be documented when approved for implementation. No DNS server, internet default route or NAT service is included in this baseline.
