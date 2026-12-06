# 01 - VLAN Configuration & Inter-VLAN Routing
 
Multi-VLAN network built in Cisco Packet Tracer for two departments, **Sales** and **IT**. Both VLANs span two switches, and one router performs inter-VLAN routing using 802.1Q subinterfaces (router-on-a-stick).
 
![Network topology](topology.png)
 
## Objectives
 
- Create VLANs 10 and 20 on two switches and assign access ports
- Configure 802.1Q trunks between the switches and to the router
- Configure router subinterfaces for inter-VLAN routing
- Set static IP addresses and default gateways on all PCs
- Verify connectivity within and across VLANs
 
## Network Design
 
**Devices:** 1x Cisco 1941 router, 2x Cisco 2960 switches, 10x PCs
 
| VLAN | Name  | Subnet          | Default gateway (router subinterface) |
|------|-------|-----------------|---------------------------------------|
| 10   | SALES | 192.168.10.0/24 | 192.168.10.1 (Gi0/0.10)               |
| 20   | IT    | 192.168.20.0/24 | 192.168.20.1 (Gi0/0.20)               |
 
### Links
 
| Link | Mode |
|------|------|
| Router Gi0/0 - Switch0 Fa0/1  | Trunk (802.1Q) |
| Switch0 Fa0/2 - Switch1 Fa0/24 | Trunk (802.1Q) |
 
### Host Placement
 
| PCs        | Switch / ports   | VLAN     | Host IPs |
|------------|------------------|----------|----------|
| PC1, PC2   | Switch0 Fa0/3-4  | 10 SALES | TODO     |
| PC3-PC5    | Switch0 Fa0/5-7  | 20 IT    | TODO     |
| PC6-PC8    | Switch1 Fa0/1-3  | 10 SALES | TODO     |
| PC9, PC10  | Switch1 Fa0/4-5  | 20 IT    | TODO     |
 
All PCs use static addressing with the subnet mask `255.255.255.0` and the default gateway of their VLAN.
 
## Key Configuration
 
Full running configs are in [`configs/`](configs/).
 
**Switches** (VLAN definitions are stored in `vlan.dat`, so they do not appear in `show running-config`):
 
```
vlan 10
 name SALES
vlan 20
 name IT
!
interface FastEthernet0/1
 switchport mode trunk
!
interface FastEthernet0/3
 switchport access vlan 10
 switchport mode access
```
 
**Router** (router-on-a-stick):
 
```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```
 
## Verification
 
`show vlan brief` and `show interfaces trunk` on both switches confirm the VLAN port assignments and that the trunk links carry VLANs 1, 10 and 20 using 802.1Q.
 
![VLAN and trunk verification](screenshots/vlan-trunk-verification.png)
 
Ping tests between PCs in different VLANs, including across switches:
 
| Source (VLAN, switch)  | Destination (VLAN, switch) | Result     |
|------------------------|----------------------------|------------|
| PC2 (10, Switch0)      | PC3 (20, Switch0)          | Successful |
| PC6 (10, Switch1)      | PC5 (20, Switch0)          | Successful |
| PC9 (20, Switch1)      | PC7 (10, Switch1)          | Successful |
| PC10 (20, Switch1)     | PC1 (10, Switch0)          | Successful |
 
![Ping tests](screenshots/ping-tests.png)
 
## What I Learned
 
- Hosts in different VLANs cannot talk directly. Traffic has to pass through a Layer 3 device, and each router subinterface acts as the default gateway for its VLAN.
- Hosts in the same VLAN on different switches only communicate if the trunk between the switches allows that VLAN.
- `show vlan brief` and `show interfaces trunk` are the fastest ways to confirm port assignments and trunk status.
 
## Possible Improvements
 
Not implemented in this lab, but worth doing in a production network:
 
- Restrict trunks to the VLANs they need (`switchport trunk allowed vlan 10,20`)
- Change the native VLAN from the default VLAN 1
- Shut down unused switch ports and add port security on access ports
- Add a management VLAN with SSH access instead of default settings
- Replace static PC addressing with DHCP
 
## Files
 
| File | Description |
|------|-------------|
| `vlan-inter-vlan-routing.pkt` | Packet Tracer project (open with Cisco Packet Tracer) |
| `topology.png` | Network topology |
| `configs/` | Running configs for the router and both switches |
| `screenshots/` | Verification and ping test results |
 