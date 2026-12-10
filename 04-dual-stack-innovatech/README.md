# 04 - Dual-Stack Network Design for Innovatech Solutions

A dual-stack (IPv4 and IPv6) network for Innovatech Solutions, an IT consulting firm with 50 employees. The IPv4 space is divided into one subnet per department with VLSM, each department also gets its own IPv6 /64, and a single router connects everything to the Internet. Each department sits in its own VLAN, and R1 routes between them with router-on-a-stick.

![Network topology](topology.png)

## Scenario

| Segment | Employees | Hosts required |
|---|---|---|
| Management / Executive | 5 | 10 |
| IT / Technical | 20 | 25 |
| Sales / General Staff | 25 | 30 |
| Servers / Core (file server, VoIP) | - | 5 |
| Inter-router link | - | 2 |

Requirements:

- IPv4 subnets carved from 192.168.10.0/24 with VLSM, and IPv6 subnets from 2001:DB8:ACAD::/48 with one /64 per segment
- Every segment is dual-stack, and traffic between segments is separated by subnetting and prefixing, with the router as the boundary
- A central file server and a VoIP phone system
- A single Internet connection, with static default routes for both IPv4 and IPv6
- At least three security measures that do not use ACLs, and an explanation of QoS for VoIP
- Router configuration with a hostname, MOTD banner, enable secret, IPv4 and IPv6 interface addresses

### Where each deliverable is covered

| Deliverable | Where |
|---|---|
| Network design | [Topology](#topology-and-equipment), [VLANs and switch ports](#vlans-and-switch-ports) |
| IP addressing and subnetting plan | [IPv4 VLSM](#ipv4-vlsm), [IPv6 plan](#ipv6-plan), [Address table](#address-table) |
| Security and services justification | [Services](#services), [Security measures](#security-measures-without-acls) |
| CLI configuration plan | [CLI configuration](#cli-configuration), [configs/](configs/) |
| Packet Tracer simulation | `innovatech-dual-stack.pkt`, [Results](#results) |

## Topology and equipment

| Device | Model | Role |
|---|---|---|
| ISP | Cisco 2911 router | Simulated Internet. A loopback (8.8.8.8 and 2001:4860:4860::8888) stands in for a public web server |
| R1-Innovatech | Cisco 2911 router | Gateway for all four segments and the single Internet edge |
| SW-Core (labelled SWITCH in the diagram) | Cisco Catalyst 2960-24TT | Connects the departments and the server, and trunks to R1 |
| Sales, IT/Technician, Management PC | PC-PT | One test PC per department |
| Server | Server-PT | Central file server |

## IPv4 VLSM

The plan starts from 192.168.10.0/24. Each segment needs its hosts, one address for the R1 gateway, and the network and broadcast addresses. Segments are sorted from largest to smallest, and each gets the smallest block that fits.

| Segment | Hosts needed | Plus gateway | Plus network and broadcast | Block size | Prefix |
|---|---|---|---|---|---|
| Sales / General Staff | 30 | 31 | 33 | 64 | /26 |
| IT / Technical | 25 | 26 | 28 | 32 | /27 |
| Management / Executive | 10 | 11 | 13 | 16 | /28 |
| Servers / Core | 5 | 6 | 8 | 8 | /29 |
| Inter-router link | 2 | - | 4 | 4 | /30 |

Sales needs 33 addresses, one more than a /27 holds, so it gets a /26. The link has no separate gateway because both ends are routers. Blocks are assigned back to back from 192.168.10.0, so none overlap:

| Segment | Network | Subnet mask | Usable range | Broadcast | Usable hosts |
|---|---|---|---|---|---|
| Sales / General Staff | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 - 192.168.10.62 | 192.168.10.63 | 62 |
| IT / Technical | 192.168.10.64/27 | 255.255.255.224 | 192.168.10.65 - 192.168.10.94 | 192.168.10.95 | 30 |
| Management / Executive | 192.168.10.96/28 | 255.255.255.240 | 192.168.10.97 - 192.168.10.110 | 192.168.10.111 | 14 |
| Servers / Core | 192.168.10.112/29 | 255.255.255.248 | 192.168.10.113 - 192.168.10.118 | 192.168.10.119 | 6 |
| Inter-router link | 192.168.10.120/30 | 255.255.255.252 | 192.168.10.121 - 192.168.10.122 | 192.168.10.123 | 2 |

192.168.10.124 to 192.168.10.255 (132 addresses) is unallocated and available for growth. The Servers subnet is exactly full: its 5 servers plus the gateway use all 6 usable addresses.

## IPv6 plan

2001:DB8:ACAD::/48 contains 65,536 /64 subnets. Each department takes one, using subnet IDs 1 to 4, and the router takes `::1` in each. The ISP link uses subnet ID `A`.

| Segment | IPv6 prefix | IPv6 gateway |
|---|---|---|
| Sales / General Staff | 2001:DB8:ACAD:1::/64 | 2001:DB8:ACAD:1::1 |
| IT / Technical | 2001:DB8:ACAD:2::/64 | 2001:DB8:ACAD:2::1 |
| Management / Executive | 2001:DB8:ACAD:3::/64 | 2001:DB8:ACAD:3::1 |
| Servers / Core | 2001:DB8:ACAD:4::/64 | 2001:DB8:ACAD:4::1 |
| Inter-router link | 2001:DB8:ACAD:A::/64 | R1 2001:DB8:ACAD:A::1, ISP 2001:DB8:ACAD:A::2 |

## VLANs and switch ports

Each department is a separate VLAN, so a broadcast in one never reaches another. The switch trunks all four VLANs to R1 over a single link, and R1 has one 802.1Q subinterface per VLAN.

| VLAN | Segment | Switch ports | R1 subinterface | IPv4 gateway | IPv6 gateway |
|---|---|---|---|---|---|
| 10 | Sales | Fa0/1 - Fa0/5 | Gi0/1.10 | 192.168.10.1 | 2001:DB8:ACAD:1::1 |
| 20 | IT | Fa0/6 - Fa0/10 | Gi0/1.20 | 192.168.10.65 | 2001:DB8:ACAD:2::1 |
| 30 | Management | Fa0/11 - Fa0/15 | Gi0/1.30 | 192.168.10.97 | 2001:DB8:ACAD:3::1 |
| 40 | Servers | Fa0/16 - Fa0/20 | Gi0/1.40 | 192.168.10.113 | 2001:DB8:ACAD:4::1 |

Fa0/21 - Fa0/24 are shut down, and Gi0/1 is the trunk to R1. The switch's own management address, `Vlan30` 192.168.10.98/28, sits in the Management VLAN.

## Address table

| Device | Interface | IPv4 address | IPv6 address |
|---|---|---|---|
| R1-Innovatech | Gi0/0 (to ISP) | 192.168.10.121/30 | 2001:DB8:ACAD:A::1/64 |
| R1-Innovatech | Gi0/1.10 (Sales) | 192.168.10.1/26 | 2001:DB8:ACAD:1::1/64 |
| R1-Innovatech | Gi0/1.20 (IT) | 192.168.10.65/27 | 2001:DB8:ACAD:2::1/64 |
| R1-Innovatech | Gi0/1.30 (Management) | 192.168.10.97/28 | 2001:DB8:ACAD:3::1/64 |
| R1-Innovatech | Gi0/1.40 (Servers) | 192.168.10.113/29 | 2001:DB8:ACAD:4::1/64 |
| ISP | Gi0/0 (to R1) | 192.168.10.122/30 | 2001:DB8:ACAD:A::2/64 |
| ISP | Loopback0 (simulated web server) | 8.8.8.8/32 | 2001:4860:4860::8888/128 |
| SW-Core | Vlan30 (management) | 192.168.10.98/28 | - |
| Server | NIC | 192.168.10.114/29 | 2001:DB8:ACAD:4::10/64 |

R1 has no DHCP pool, so the PCs and the server use static addresses inside their subnet, with the R1 subinterface as their default gateway. The server's gateways are 192.168.10.113 and 2001:DB8:ACAD:4::1.

## Services

- **File server:** a single server in the Servers VLAN (192.168.10.112/29, 2001:DB8:ACAD:4::/64) at 192.168.10.114 and 2001:DB8:ACAD:4::10. Every department reaches it through R1, and keeping it in its own subnet means user broadcast traffic stays off the server network.
- **VoIP:** the phone system's call control belongs in the same Servers segment, with IP phones in their department VLANs. The simulation does not include phones, so VoIP is covered as a design in the QoS section below.
- **Internet access:** one link from R1 to the ISP, reached by static default routes for both IPv4 and IPv6. The ISP has static routes back to 192.168.10.0/24 and 2001:DB8:ACAD::/48, so replies can return.

## Security measures without ACLs

The measures in this table do not use ACLs, and all of them are in the saved configurations. The one ACL in the network is an extra control that limits who can open an SSH session to R1, described below the table.

| Measure | Where | What it does |
|---|---|---|
| VLAN segmentation | SW-Core access ports, R1 `Gi0/1.10` - `Gi0/1.40` | Separates each department's broadcast domain, so traffic between departments must pass through R1 |
| Port security (sticky MAC) | SW-Core `Fa0/1` - `Fa0/20` (all access ports) | Learns the MAC address of the connected device and, with the default settings, allows one MAC per port and shuts the port if a different device is plugged in |
| Unused ports shut down | SW-Core `Fa0/21` - `Fa0/24` and `Gi0/2`, R1 `Gi0/2`, ISP `Gi0/1` - `Gi0/2` | Stops a rogue device from connecting to a spare port |
| Enable secret and hashed local account | R1 and SW-Core | Protects privileged mode and the `admin` login with hashed secrets. R1 also has `service password-encryption` |
| SSH-only remote access | R1 and SW-Core | SSH version 2 with a local login on the VTY lines and the console, Telnet refused, and idle sessions closed after 5 minutes |
| Trunk limited to the department VLANs | SW-Core `Gi0/1` | Allows only VLANs 10, 20, 30 and 40 on the link to R1 |
| Login banner | R1 | Warns that access is for authorized users only, and is shown when logging in over SSH |
| Management in its own VLAN | SW-Core `Vlan30`, VLAN 1 interfaces shut down | Keeps the switch's management address inside the Management segment and takes the default VLAN out of use. The switch has no default gateway, so it can only be reached from VLAN 30 |

The ACL `MGMT-ONLY` is applied to R1's VTY lines and permits only the Management subnet (192.168.10.96/28), so SSH to R1 from the Sales, IT or Servers segments is refused. It covers IPv4 only.

## QoS for VoIP

This is a design explanation. Packet Tracer does not model voice quality (delay, jitter and loss), so it is not a measured result. A priority-queue configuration with DSCP trust is built in [lab 02](../02-voip-call-center-qos/).

**Why it matters.** Voice shares the single Internet link and the switch trunk with file transfers. A large transfer can fill a queue and delay voice packets, and callers hear gaps or choppy audio. Common targets for good voice quality are about 150 ms one-way delay, 30 ms jitter and under 1% packet loss.

**How it would work:**

1. **Mark.** IP phones mark voice media as DSCP EF (46) and call signalling as CS3 (24). The access switch trusts those markings only on phone ports, and PC traffic stays at the default of 0.
2. **Classify.** R1 matches the markings on its Internet-facing interface. Using `match dscp` rather than `match ip dscp` covers both IPv4 and IPv6.
3. **Queue.** Voice goes into a priority queue (LLQ) that is served first and capped, so it cannot starve other traffic. Signalling gets a small guaranteed share, and everything else shares fairly.

**Sizing.** A G.711 call at 20 ms packetization is about 87 kbps on Ethernet over IPv4 and about 95 kbps over IPv6, because the IPv6 header is 20 bytes larger. A G.729 call is about 31 kbps over IPv4. As an example, 10 simultaneous G.711 calls over IPv6 need about 0.95 Mbps, so a 1 Mbps priority queue covers them.

```
class-map match-any VOICE
 match dscp ef
class-map match-any SIGNALING
 match dscp cs3
!
policy-map WAN-EDGE
 class VOICE
  priority 1000
 class SIGNALING
  bandwidth 64
 class class-default
  fair-queue
!
interface GigabitEthernet0/0
 service-policy output WAN-EDGE
```

This policy is not applied in the `.pkt` file.

## CLI configuration

Full configurations: [R1-Innovatech](configs/R1-Innovatech.txt), [ISP](configs/ISP.txt), [SW-Core](configs/SW-Core.txt)

### R1: identity and access

```
hostname R1-Innovatech
enable secret <your-password>
service password-encryption
banner motd ^C WARNING: Authorized Access Only. Innovatech Solutions. ^C
ipv6 unicast-routing
```

### R1: remote access (SW-Core uses the same lines, without the ACL)

```
ip domain-name innovatech.local
username admin secret <your-password>
ip ssh version 2
!
ip access-list standard MGMT-ONLY
 permit 192.168.10.96 0.0.0.15
!
line con 0
 login local
!
line vty 0 4
 access-class MGMT-ONLY in
 exec-timeout 5 0
 login local
 transport input ssh
```

The SSH key is created once with `crypto key generate rsa`, which does not appear in the saved configuration.

### R1: interfaces (ISP link and the Sales subinterface shown)

```
interface GigabitEthernet0/0
 description Connection to ISP
 ip address 192.168.10.121 255.255.255.252
 ipv6 address 2001:DB8:ACAD:A::1/64
!
interface GigabitEthernet0/1.10
 description Gateway for Sales Dept
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.192
 ipv6 address 2001:DB8:ACAD:1::1/64
```

`GigabitEthernet0/1.20`, `.30` and `.40` follow the same pattern for IT, Management and Servers.

### R1: default routes

```
ip route 0.0.0.0 0.0.0.0 192.168.10.122
ipv6 route ::/0 2001:DB8:ACAD:A::2
```

Both routes point at the ISP's address on the link, so R1 sends all other traffic to it.

### ISP: IPv6 routing and routes back to Innovatech

```
ipv6 unicast-routing
ip route 192.168.10.0 255.255.255.0 192.168.10.121
ipv6 route 2001:DB8:ACAD::/48 2001:DB8:ACAD:A::1
```

### SW-Core: VLANs, port security and trunk (Sales port and uplink shown)

```
interface FastEthernet0/1
 description Connects to Sales PCs
 switchport access vlan 10
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
!
interface GigabitEthernet0/1
 description Link to R1-Innovatech
 switchport trunk allowed vlan 10,20,30,40
 switchport mode trunk
!
interface Vlan30
 description Management IP
 ip address 192.168.10.98 255.255.255.240
```

## Results

### Routing tables

R1 has a connected and a local route for each of the four department subinterfaces and the ISP link, plus a static default route (`S*`) via the ISP at 192.168.10.122. The IPv6 table has the matching entries and a static `::/0` via 2001:DB8:ACAD:A::2.

![R1 IPv4 and IPv6 routing tables](screenshots/r1-routing-tables.png)

The ISP has the static routes back to `192.168.10.0/24` and `2001:DB8:ACAD::/48`, so return traffic can find its way.

![ISP IPv4 and IPv6 routing tables](screenshots/isp-routing-tables.png)

### IPv4 connectivity

Pings from the Sales PC (192.168.10.10):

| Test | What it proves | Result |
|---|---|---|
| `ping 192.168.10.114` (Server) | Routing from VLAN 10 to VLAN 40 through R1. TTL 127 means one router hop | 4 of 4 replies |
| `ping 8.8.8.8` (ISP loopback) | The default route out of R1, and the ISP's route back. TTL 254 | 4 of 4 replies |

![IPv4 ping tests from the Sales PC](screenshots/ipv4-ping-tests.png)

### IPv6 connectivity

Pings from a PC in each department to the server, plus one from Sales to the ISP's IPv6 loopback:

| From | To | What it proves | Result |
|---|---|---|---|
| Sales PC | 2001:DB8:ACAD:4::10 (Server) | Routing from VLAN 10 to VLAN 40 | 4 of 4 replies |
| IT/Technician PC | 2001:DB8:ACAD:4::10 (Server) | Routing from VLAN 20 to VLAN 40 | 4 of 4 replies |
| Management PC | 2001:DB8:ACAD:4::10 (Server) | Routing from VLAN 30 to VLAN 40 | 4 of 4 replies |
| Sales PC | 2001:4860:4860::8888 (ISP loopback) | The IPv6 default route out, and the ISP's route back | 4 of 4 replies |

![IPv6 ping tests from the Sales, Management and IT PCs](screenshots/ipv6-ping-tests.png)

R1's own checks show every interface up with its IPv6 address, successful pings to the server and the ISP, and the server, ISP and a Sales PC in its neighbor table:

![R1 IPv6 interfaces, pings and neighbors](screenshots/r1-ipv6-checks.png)

### Remote access

From the Management PC, `ssh -l admin 192.168.10.98` reaches SW-Core, and `ssh -l admin 192.168.10.97` reaches R1, which shows its login banner.

![SSH from the Management PC to SW-Core and R1](screenshots/ssh-management-pc.png)

R1 accepts SSH only from the Management subnet. The Management PC logs in to R1, and the Sales PC is refused when it tries R1's Sales gateway address (`ssh -l admin 192.168.10.1`):

![SSH to R1 from the Management PC is accepted, and from the Sales PC is refused](screenshots/ssh-access-control.png)

### Port security

All 20 access ports are secured with a limit of one MAC address and the shutdown action. Fa0/1 has already learned the Sales PC's MAC address.

![show port-security on SW-Core](screenshots/port-security.png)

## Scope and limitations

- The enable secret and the `admin` account share one lab password on both devices. A production network would use separate credentials, ideally with central authentication.
- The SSH access list is IPv4 only. Restricting SSH over IPv6 would need a matching IPv6 access list on the VTY lines.
- The trunk to R1 uses the default native VLAN (VLAN 1).
- There is a single router and a single ISP link, so either one failing cuts the whole site off from the Internet.

## How to open

Open `innovatech-dual-stack.pkt` in Cisco Packet Tracer. The enable secret and the `admin` password are not published in this repository.
