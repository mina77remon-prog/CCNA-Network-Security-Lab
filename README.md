# Multi-Protocol Network Security Lab (CCNA, Cisco Packet Tracer)

## Objective
Design and secure the network of a company, GlobalCorp, with two branch offices, a central HQ, a server farm and an ISP:

- Give all PCs access to the ISP ("Internet") through the HQ backbone.
- Connect EIGRP, RIPv2 and OSPF **without route redistribution**, using static routes as the "glue".
- Protect the Finance department and the server farm with two ACLs.

## Topology
![Topology](topology.png)

| Device | Model | Role |
|---|---|---|
| R1 | 2911 | HQ router, HSRP active, NAT |
| R2 | 2911 | HQ router, HSRP standby, server gateway |
| R3 | 2911 | Branch A (Finance) |
| R4 | 2911 | Branch B (Sales) |
| R5 | 2911 | ISP, DHCP server |
| Switches | 2960-24TT | Core, Finance, Sales, Server |

## IP addressing
| Device | Interface | Address |
|---|---|---|
| R1 | G0/0 | 192.168.1.2/24 |
| R1 | G0/1 | DHCP from ISP |
| R1 | S0/0/0 | 10.1.1.1/30 |
| R2 | G0/0 | 192.168.1.3/24 |
| R2 | G0/1 | 192.168.20.1/24 |
| R2 | S0/0/0 | 10.2.2.1/30 |
| R3 | S0/0/0 | 10.1.1.2/30 |
| R3 | G0/0 | 192.168.3.1/24 |
| R4 | S0/0/0 | 10.2.2.2/30 |
| R4 | G0/0 | 192.168.4.1/24 |
| R5 | G0/1 | 203.0.113.1/24 |
| HSRP virtual IP | | 192.168.1.1 |
| PC1 / PC3 (Finance) | NIC | 192.168.3.10 / .11 |
| PC2 (Sales) | NIC | 192.168.4.10 |
| Server / Admin PC | NIC | 192.168.20.100 / .10 |

Each end device uses the `.1` address of its LAN as the default gateway.

## Technologies
- **OSPF area 0:** HQ core and server network.
- **EIGRP 100:** between R1 and Branch A.
- **RIPv2:** between R2 and Branch B.
- **Static and default routes:** join the three routing domains.
- **HSRP:** virtual gateway on the core segment (R1 priority 150, preempt). The branches connect to only one HQ router each, so it does not give them failover.
- **DHCP:** R5 assigns the address of R1's uplink.
- **NAT overload (PAT):** on R1, so private addresses can reach the ISP.

## Security policy
| ACL | Where | Effect |
|---|---|---|
| PROTECT_FINANCE | R3 G0/0 out | Sales cannot reach PC1; other traffic is allowed |
| SERVER_LOCKDOWN | R2 G0/1 out | PC1 cannot use HTTP (port 80) on the server; other traffic is allowed |

The Admin PC is on the same LAN as the server, so its traffic is not filtered. Because PROTECT_FINANCE also drops PC1's replies to Sales, PC1 cannot ping PC2.

## Tests and expected results
| From | Test | Expected |
|---|---|---|
| PC1 | ping 192.168.3.11 | Success |
| All PCs | ping 203.0.113.1 | Success |
| Admin PC | ping 192.168.3.10 | Success |
| PC2 | ping 192.168.3.11 | Success |
| PC2 | ping 192.168.3.10 | Destination host unreachable |
| PC1 | ping 192.168.20.100 | Success |
| PC1 | browse http://192.168.20.100 | Request timeout |
| PC3 | browse http://192.168.20.100 | Page opens |
| R1, R2 | `show standby brief` | Active / Standby |

## Files
- `project.pkt`: the Packet Tracer lab
- `configs.txt`: router commands
- `topology.png`: network diagram

## How to run
Open `project.pkt` in Cisco Packet Tracer, wait about a minute for routing to converge, then run the tests above.
