# Changelog

## [1.0.0] — 2026-12-02

### Added

- Melbourne and Sydney branch network infrastructure.
- Staff, IT and Guest VLANs at both sites.
- IEEE 802.1Q trunk connections.
- Router-on-a-stick inter-VLAN routing.
- Local DHCP services for six departmental subnets.
- Point-to-point serial WAN connectivity.
- Single-area OSPFv2 dynamic routing.

### Verified

- DHCP address allocation across all six subnets.
- OSPF neighbour adjacency in FULL state.
- OSPF route learning on the Sydney router.
- Directly connected Sydney LAN and WAN networks.

### Known Limitations

- Guest access to corporate networks is not yet restricted.
- No redundant WAN path is implemented.
- External internet connectivity and NAT are not configured.
- Network monitoring and alerting are not implemented.

### Next Release — v1.1.0

- Implement extended ACLs.
- Restrict guest access to corporate subnets.
- Perform security acceptance and regression testing.
- Document configuration changes and rollback procedures.

## [1.1.0] - 2026-12-03

### Added

- Named extended ACLs on Melbourne and Sydney routers.
- Inbound traffic filtering on Guest VLAN subinterfaces.
- Local and inter-site corporate network protection.
- ACL verification evidence and security acceptance results.

### Verified

- All 15 security acceptance tests passed.
- Guest access to Staff and IT subnets blocked.
- Corporate connectivity remains operational.
- Guest DHCP renewal successful.
- OSPF adjacency remains in the FULL state.

### Known Limitations

- Stateless ACL filtering.
- Guest-to-Guest connectivity remains permitted.
- Management-plane hardening remains pending.

### Next Release - v1.2.0

- Brisbane branch deployment.
- Redundant WAN connectivity.
- OSPF path selection and failover testing.

---