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

R1 is the hub: it connects to R2, R3 and R4 over point-to-point WAN links, serves two local LANs and acts as the VoIP gateway/CME server. Four IP phones are on SW1. The fifth is on R2's LAN (SW3), with a PC connected through it, and registers with CME across the WAN.

### LAN addressing

| Network | Router | Switch | Endpoints |
|---|---|---|---|
| 192.168.10.0/24 (VLAN 10, data) | R1 | SW1 | 20 PCs |
| 192.168.20.0/24 (VLAN 20, voice) | R1 | SW1 | 4 IP phones |
| 192.168.30.0/24 | R1 | SW2 | 25 PCs |
| 192.168.40.0/24 | R3 | SW4 | 25 PCs |
| 192.168.50.0/24 | R4 | SW5 | 25 PCs |
| 192.168.60.0/24 | R2 | SW3 | 25 PCs, 1 IP phone |

### WAN links

| Link | Network | R1 interface | R1 address | Branch address (Serial0/0/0) |
|---|---|---|---|---|
| R1 - R2 | 10.1.1.0/30 | Serial0/0/0 | 10.1.1.1 | 10.1.1.2 |
| R1 - R3 | 10.1.2.0/30 | Serial0/0/1 | 10.1.2.1 | 10.1.2.2 |
| R1 - R4 | 10.1.3.0/30 | Serial0/1/0 | 10.1.3.1 | 10.1.3.2 |

## Key technologies

- **VLANs:** separate data (VLAN 10) and voice (VLAN 20) traffic on SW1
- **DHCP:** each router assigns addresses for its local LANs
- **Cisco CME:** call control for the IP phones, hosted on R1
- **OSPF (Area 0):** dynamic routing between all four routers
- **QoS:** DSCP trust on SW1 and priority queuing for voice on both ends of every WAN link

## R1 configuration highlights

Full configurations: [R1](configs/R1.txt), [R2](configs/R2.txt), [R3](configs/R3.txt), [R4](configs/R4.txt), [SW1](configs/SW1.txt)

R2, R3 and R4 each serve one LAN with DHCP and reach the rest of the network through OSPF over a serial link to R1. R2's DHCP pool also sends option 150, so a phone on its LAN can register with CME.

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

The same policy is applied outbound (`service-policy output QOS_POLICY`) on both ends of all three WAN links. Traffic marked DSCP EF gets a 512 kbps priority queue, enough for about six G.711 calls. All other traffic is fair-queued.

## SW1 configuration highlights

```
mls qos
!
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
 spanning-tree portfast
 mls qos trust dscp
!
interface GigabitEthernet0/1
 switchport trunk allowed vlan 10,20
 switchport mode trunk
 mls qos trust dscp
```

The 25 access ports (Fa0/1-24 and Gi0/2) share this setup, so each can take a PC, an IP phone or both. Gi0/1 is the trunk to R1, limited to VLANs 10 and 20. All ports trust DSCP so that voice markings are preserved.

## Verification

| Check | Command or test |
|---|---|
| VLANs and trunk on SW1 | `show vlan brief`, `show interfaces trunk` |
| OSPF neighbors and routes | `show ip ospf neighbor`, `show ip route ospf` |
| Phone registration on R1 | `show ephone` |
| QoS policy on WAN interfaces | `show policy-map interface` |
| End-to-end connectivity | Ping between PCs on different LANs |
| Voice | Place a call between two IP phones |

## Results

`show ephone` on R1 shows all five phones registered:

| Extension | IP address | Location |
|---|---|---|
| 1001 | 192.168.20.14 | SW1 |
| 1002 | 192.168.20.13 | SW1 |
| 1003 | 192.168.20.15 | SW1 |
| 1004 | 192.168.20.12 | SW1 |
| 1005 | 192.168.60.36 | SW3 (R2's LAN) |

### Call across the WAN

Extension 1001 (SW1) called 1005 (R2's LAN), and both phones showed **Connected**.

![Extensions 1001 and 1005 connected](screenshots/wan-call-connected.png)

### QoS counters

`show policy-map interface serial0/0/0` on R1 (excerpt):

```
Service-policy output: QOS_POLICY
  Class-map: VOICE (match-all)
    0 packets, 0 bytes
    Match: ip dscp ef (46)
    Queueing
      Strict Priority
      Bandwidth 512 (kbps) Burst 12800 (Bytes)
  Class-map: class-default (match-any)
    336 packets, 31046 bytes
```

The policy is active on the WAN link, but the `VOICE` class counted no packets, so priority queuing was not verified in this simulation.

## Scope and limitations

- Packet Tracer is suited to checking configuration and connectivity. It does not give reliable latency, jitter or packet loss measurements, so those need an emulator such as GNS3, EVE-NG or Cisco Modeling Labs, or physical equipment.
- Only calls to or from extension 1005 cross the WAN.
- The WAN `VOICE` class counted no packets during testing, so priority queuing is configured but not verified.
- SW1 trusts DSCP on every access port, so markings set by PCs are trusted too.
- CME is limited to five phones and five extensions (`max-ephones`, `max-dn`).
- SW2 to SW5 use all 26 ports, and SW1 has one free. Adding endpoints requires another switch, or connecting PCs through the IP phones' PC ports.

## How to open

Download the `.pkt` file in this folder and open it in Cisco Packet Tracer.
