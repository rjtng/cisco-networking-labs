# 02 - VoIP Network Design for a Small Office Call Center

A Cisco Packet Tracer design for a small office call center, with data and voice endpoints, a central VoIP gateway running Cisco CallManager Express (CME), OSPF routing and a QoS policy on the WAN.

![Network topology](topology.png)

## Objectives

**General objective:** To design and develop an optimized Cisco-based Voice over Internet Protocol (VoIP) network for a small office call center with approximately 130 employees, in order to improve network performance, enhance call quality, and ensure scalability and reliability of communication.

**Specific objectives:**

1. Design a structured VoIP network architecture using Cisco devices that can efficiently support 130 users, including computers and IP phones.
2. Implement bandwidth management and traffic prioritization techniques to reduce network congestion during peak usage and system updates.
3. Configure Quality of Service (QoS) mechanisms to ensure high-quality voice communication with minimal latency, jitter, and packet loss.
4. Simulate and evaluate the proposed VoIP network design using Cisco Packet Tracer in terms of performance, reliability, and scalability.
5. Compare the performance of the proposed network design with the existing setup to determine improvements in call quality and overall network efficiency.

## Equipment

| Device | Model | Quantity |
|---|---|---|
| Router | Cisco 2911 | 4 |
| Switch | Cisco Catalyst 2960-24TT | 5 |
| IP phone | Cisco 7960 | 5 |
| PC | PC-PT | 120 |

## Design

R1 is the hub: it connects to R2, R3 and R4 over point-to-point WAN links, serves two local LANs and acts as the VoIP gateway/CME server.

### LAN addressing

| Network | Router | Switch | Endpoints |
|---|---|---|---|
| 192.168.10.0/24 (VLAN 10, data) | R1 | SW1 | 20 PCs |
| 192.168.20.0/24 (VLAN 20, voice) | R1 | SW1 | 5 IP phones |
| 192.168.30.0/24 | R1 | SW2 | 25 PCs |
| 192.168.40.0/24 | R3 | SW4 | 25 PCs |
| 192.168.50.0/24 | R4 | SW5 | 25 PCs |
| 192.168.60.0/24 | R2 | SW3 | 25 PCs |

### WAN links

| Link | Network | R1 interface | R1 address | Branch address (Serial0/0/0) |
|---|---|---|---|---|
| R1 - R2 | 10.1.1.0/30 | Serial0/0/0 | 10.1.1.1 | 10.1.1.2 |
| R1 - R3 | 10.1.2.0/30 | Serial0/0/1 | 10.1.2.1 | 10.1.2.2 |
| R1 - R4 | 10.1.3.0/30 | Serial0/1/0 | 10.1.3.1 | 10.1.3.2 |

## Key technologies

- **VLANs:** separate data (VLAN 10) and voice (VLAN 20) traffic on SW1
- **DHCP:** address assignment from R1 for its local LANs
- **Cisco CME:** call control for the IP phones, hosted on R1
- **OSPF (Area 0):** dynamic routing between all four routers
- **QoS:** priority queuing for voice on R1's WAN interfaces

## R1 configuration highlights

Full configurations: [R1](configs/R1.txt), [R2](configs/R2.txt), [R3](configs/R3.txt), [R4](configs/R4.txt)

R2, R3 and R4 each serve one LAN with DHCP and reach the rest of the network through OSPF over a serial link to R1.

### Inter-VLAN routing (router-on-a-stick)

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

R1 also provides DHCP for 192.168.10.0, 192.168.20.0 and 192.168.30.0. The voice pool uses option 150 to point the phones to CME at 192.168.20.1.

### Call control (CME)

```
telephony-service
 max-ephones 5
 max-dn 5
 ip source-address 192.168.20.1 port 2000
 auto assign 1 to 5
```

The five phones use extensions 1001 to 1005.

### Quality of Service

```
class-map match-all VOICE
 match ip dscp ef
!
policy-map QOS_POLICY
 class VOICE
  priority 512
 class class-default
  fair-queue
```

The policy is applied outbound on R1's three WAN interfaces (`service-policy output QOS_POLICY`). Traffic marked DSCP EF gets a 512 kbps priority queue, enough for about six G.711 calls. All other traffic is fair-queued.

## Verification

| Check | Command or test |
|---|---|
| VLANs and trunk on SW1 | `show vlan brief`, `show interfaces trunk` |
| OSPF neighbors and routes | `show ip ospf neighbor`, `show ip route ospf` |
| Phone registration on R1 | `show ephone` |
| QoS policy on WAN interfaces | `show policy-map interface` |
| End-to-end connectivity | Ping between PCs on different LANs |
| Voice | Place a call between two IP phones |

## Scope and limitations

- Packet Tracer is suited to checking configuration and connectivity. It does not give reliable latency, jitter or packet loss measurements, so those need an emulator such as GNS3, EVE-NG or Cisco Modeling Labs, or physical equipment.
- All five IP phones are on SW1, so calls between them stay on the local LAN and do not use the WAN priority queue.
- R2, R3 and R4 have no QoS policy, so traffic from the branches to R1 is not prioritized.
- CME is limited to five phones and five extensions (`max-ephones`, `max-dn`).
- All five switches use all 26 ports. Adding endpoints requires another switch, or connecting PCs through the IP phones' PC ports.

## How to open

Download the `.pkt` file in this folder and open it in Cisco Packet Tracer.
