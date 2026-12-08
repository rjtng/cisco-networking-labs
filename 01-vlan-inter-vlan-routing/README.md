# 01 - VLAN Configuration, Inter-VLAN Routing & Hardening

Multi-VLAN network built in Cisco Packet Tracer for two departments, **Sales** and **IT**. Both VLANs span two switches, and one router performs inter-VLAN routing using 802.1Q subinterfaces (router-on-a-stick). The network is then hardened with restricted trunks, a non-default native VLAN, a management VLAN with SSH, port security, shut-down unused ports, and DHCP.

![Network topology](topology.png)

## Objectives

- Create VLANs on two switches and assign access ports
- Configure 802.1Q trunks between the switches and to the router
- Configure router subinterfaces for inter-VLAN routing
- Serve addresses to both VLANs with DHCP on the router
- Secure the switches: management VLAN, SSH, port security, unused ports, native VLAN
- Verify connectivity within and across VLANs

## Network Design

**Devices:** 1x Cisco 1941 router (R1), 2x Cisco 2960 switches (SW0, SW1), 10x PCs

| VLAN | Name       | Purpose                              | Subnet          | Gateway                   |
|------|------------|--------------------------------------|-----------------|---------------------------|
| 10   | SALES      | Users (DHCP)                         | 192.168.10.0/24 | 192.168.10.1 (Gi0/0.10)   |
| 20   | IT         | Users (DHCP)                         | 192.168.20.0/24 | 192.168.20.1 (Gi0/0.20)   |
| 99   | MANAGEMENT | Device management (static addresses) | 192.168.99.0/24 | 192.168.99.1 (Gi0/0.99)   |
| 999  | BLACKHOLE  | Native VLAN and parking for unused ports | none        | none (R1 Gi0/0.999 native, no IP) |

**Management addresses:** R1 `192.168.99.1`, SW0 `192.168.99.2`, SW1 `192.168.99.3`

### Links

| Link                           | Mode           | Allowed VLANs | Native VLAN |
|--------------------------------|----------------|---------------|-------------|
| R1 Gi0/0 - SW0 Fa0/1           | Trunk (802.1Q) | 10, 20, 99    | 999         |
| SW0 Fa0/2 - SW1 Fa0/24         | Trunk (802.1Q) | 10, 20, 99    | 999         |

### Host Placement

| PCs        | Switch / ports | VLAN     | Addressing                         |
|------------|----------------|----------|------------------------------------|
| PC1, PC2   | SW0 Fa0/3-4    | 10 SALES | DHCP, 192.168.10.10 and up         |
| PC3-PC5    | SW0 Fa0/5-7    | 20 IT    | DHCP, 192.168.20.10 and up         |
| PC6-PC8    | SW1 Fa0/1-3    | 10 SALES | DHCP, 192.168.10.10 and up         |
| PC9, PC10  | SW1 Fa0/4-5    | 20 IT    | DHCP, 192.168.20.10 and up         |

R1 is the DHCP server. Addresses .1 to .9 of each user subnet are excluded so they stay free for gateways and static devices.

## Hardening Summary

| Improvement | What was done |
|-------------|---------------|
| Restricted trunks | `switchport trunk allowed vlan 10,20,99` on every trunk port |
| Native VLAN | Changed from VLAN 1 to unused VLAN 999 on every trunk; R1 uses `encapsulation dot1Q 999 native` |
| Unused ports | Shut down and moved to VLAN 999 (SW0 Fa0/8-24, Gi0/1-2; SW1 Fa0/6-23, Gi0/1-2) |
| Port security | Access ports limited to 1 sticky MAC address, violation action `shutdown` (SW0 Fa0/3-7, SW1 Fa0/1-5) |
| Management VLAN and SSH | VLAN 99 with an SVI on each switch, SSH version 2 with local users, `transport input ssh` on the VTY lines |
| DHCP | R1 serves pools `SALES` and `IT` instead of static PC addressing |

The credentials in the configs are throwaway lab values for a simulator, and secrets are stored hashed.

## Key Configuration

Full running configs are in [`configs/`](configs/).

**R1** (router-on-a-stick, DHCP, SSH):

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
interface GigabitEthernet0/0.999
 encapsulation dot1Q 999 native
!
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9
ip dhcp pool SALES
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool IT
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
!
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
```

**SW0** (VLANs, trunks, management, port security, unused ports):

```
vlan 99
 name MANAGEMENT
vlan 999
 name BLACKHOLE
!
interface range FastEthernet0/1 - 2
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 999
 switchport mode trunk
!
interface range FastEthernet0/3 - 7
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
!
interface range FastEthernet0/8 - 24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 ip address 192.168.99.2 255.255.255.0
ip default-gateway 192.168.99.1
```

VLAN definitions are stored in `vlan.dat`, so they do not appear in `show running-config`. SW1 follows the same pattern with its own ports and the address `192.168.99.3`.

## Verification

Ping tests between PCs in different VLANs, including across switches:

| Source (VLAN, switch) | Destination (VLAN, switch) | Result     |
|-----------------------|----------------------------|------------|
| PC1 (10, SW0)         | PC10 (20, SW1)             | Successful |
| PC2 (10, SW0)         | PC9 (20, SW1)              | Successful |
| PC8 (10, SW1)         | PC3 (20, SW0)              | Successful |

<details>
<summary><code>show interfaces trunk</code> on SW0</summary>

```
Port        Mode         Encapsulation  Status        Native vlan
Fa0/1       on           802.1q         trunking      999
Fa0/2       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/1       10,20,99
Fa0/2       10,20,99

Port        Vlans allowed and active in management domain
Fa0/1       10,20,99
Fa0/2       10,20,99
```
</details>

<details>
<summary><code>show port-security</code> on SW0</summary>

```
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
        Fa0/3        1          1                 0         Shutdown
        Fa0/4        1          1                 0         Shutdown
        Fa0/5        1          1                 0         Shutdown
        Fa0/6        1          1                 0         Shutdown
        Fa0/7        1          1                 0         Shutdown
```
</details>

<details>
<summary><code>show ip interface brief</code> on R1</summary>

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up
GigabitEthernet0/0.99  192.168.99.1    YES manual up                    up
GigabitEthernet0/0.999 unassigned      YES unset  up                    up
```
</details>

<details>
<summary><code>show ip dhcp binding</code> on R1</summary>

```
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.10    0005.5E94.5602           --                     Automatic
192.168.10.11    0001.966C.93C4           --                     Automatic
192.168.10.12    0004.9A68.0B7B           --                     Automatic
192.168.10.13    00E0.B080.D0B2           --                     Automatic
192.168.10.14    00E0.8F98.DB60           --                     Automatic
192.168.20.10    000A.41A5.9B8A           --                     Automatic
192.168.20.11    0002.17D7.CD40           --                     Automatic
192.168.20.12    00E0.8F45.531C           --                     Automatic
192.168.20.13    0060.3E78.AD4C           --                     Automatic
192.168.20.14    0001.C9A5.EAEA           --                     Automatic
```
</details>

## What I Learned

- Hosts in different VLANs cannot talk directly. Traffic has to pass through a Layer 3 device, and each router subinterface acts as the default gateway for its VLAN.
- Hosts in the same VLAN on different switches only communicate if the trunk between the switches allows that VLAN.
- Changing the native VLAN has to match on both ends of every trunk, including a `native` subinterface on the router.
- A dedicated management VLAN keeps device administration separate from user traffic, and SSH replaces unencrypted remote access.
- Port security, shutting down unused ports and restricting trunks all reduce the attack surface of a switch.
- Running DHCP on the router removes manual addressing on the PCs.

## Possible Further Improvements

- Add an ACL on `Gi0/0.99` so only the IT subnet can reach the management VLAN
- Enable DHCP snooping and Dynamic ARP Inspection on the access ports
- Add a second router or HSRP for gateway redundancy

## Files

| File | Description |
|------|-------------|
| `vlan-inter-vlan-routing.pkt` | Packet Tracer project (open with Cisco Packet Tracer) |
| `topology.png` | Network topology |
| `configs/` | Running configs for R1, SW0 and SW1 |
| `screenshots/` | Supporting screenshots |