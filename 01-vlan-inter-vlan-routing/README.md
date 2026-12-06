# 01 - VLAN Configuration & Inter-VLAN Routing

Multi-VLAN network built in Cisco Packet Tracer for two departments, Sales and IT.
Both VLANs span two switches, and a router performs inter-VLAN routing
(router-on-a-stick with 802.1Q subinterfaces).

<<<<<<< HEAD
![Topology](01-vlan-inter-vlan-routing/screenshots/topology.png)
![Topology](01-vlan-inter-vlan-routing/screenshots/topology1.png)
=======
![Topology](01-vlan-inter-vlan-routing\screenshots\topology.png)
![Topology](01-vlan-inter-vlan-routing\screenshots\topology1.png)
>>>>>>> 080347d6e9bcde0458a0ccf1c7d33bb1a257cec2

## Objectives
- Create VLANs on two switches and assign access ports
- Configure 802.1Q trunks between the switches and to the router
- Configure router subinterfaces for inter-VLAN routing
- Set static IP addresses and default gateways on all PCs
- Verify connectivity across VLANs

## Network Design
| VLAN | Name  | Subnet            | Gateway (subinterface) |
|------|-------|-------------------|------------------------|
| 10   | SALES | 192.168.10.0/24   | TODO                   |
| 20   | IT    | 192.168.20.0/24   | TODO                   |

**Devices:** 1x Cisco 1941 router, 2x Cisco 2960 switches, 10x PCs

**Cabling**
| From | To | Type |
|------|----|------|
| Router Gi0/0 | Switch0 Fa0/1 | Trunk |
| Switch0 Fa0/2 | Switch1 Fa0/24 | Trunk |
| Switch0 Fa0/3-7 | PCs | Access |
| Switch1 Fa0/1-5 | PCs | Access |

## IP Addressing
| Device | VLAN | IP Address | Gateway |
|--------|------|-----------|---------|
| PC1    | 10   | TODO      | TODO    |
| ...    |      |           |         |

## Verification
- `show vlan brief`: VLANs and port assignments
- `show interfaces trunk`: trunk ports and allowed VLANs
- `show ip interface brief` (router): subinterfaces up
- `ping` between PCs in different VLANs: successful (see `screenshots/`)

## Files
- `vlan-inter-vlan-routing.pkt`: Packet Tracer file (v TODO)
- `configs/`: running configs for Router0, Switch0, Switch1
- `screenshots/`: topology and ping results

## What I Learned
TODO: 2-3 sentences, e.g. why the trunk link needs to carry both VLANs,
and what happens to inter-VLAN traffic if the router subinterface is down.