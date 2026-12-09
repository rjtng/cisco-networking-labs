# 01 - VLAN Configuration, Inter-VLAN Routing & Hardening

Multi-VLAN network built in Cisco Packet Tracer for two departments, **Sales** and **IT**. Both VLANs span two switches and are routed by a redundant pair of routers (router-on-a-stick with HSRP). The network is then hardened with restricted trunks, a non-default native VLAN, a management VLAN with SSH and an access list, port security, shut-down unused ports, DHCP, DHCP snooping and Dynamic ARP Inspection.

![Network topology](topology.png)

## Objectives

- Create VLANs on two switches and assign access ports
- Configure 802.1Q trunks between the switches and to the routers
- Configure router subinterfaces for inter-VLAN routing
- Provide gateway redundancy with HSRP and test a failover
- Serve addresses to both VLANs with DHCP on the router
- Secure the network: management VLAN, SSH, access list, port security, unused ports, native VLAN, DHCP snooping and DAI
- Verify connectivity within and across VLANs

## Network Design

**Devices:** 2x Cisco 1941 routers (R1, R2), 2x Cisco 2960 switches (SW0, SW1), 10x PCs

| VLAN | Name       | Purpose                                  | Subnet          | Virtual gateway (HSRP) |
|------|------------|------------------------------------------|-----------------|------------------------|
| 10   | SALES      | Users (DHCP)                             | 192.168.10.0/24 | 192.168.10.1           |
| 20   | IT         | Users (DHCP)                             | 192.168.20.0/24 | 192.168.20.1           |
| 99   | MANAGEMENT | Device management (static addresses)     | 192.168.99.0/24 | 192.168.99.1           |
| 999  | BLACKHOLE  | Native VLAN and parking for unused ports | none            | none                   |

**Device addresses**

| Device | VLAN 10       | VLAN 20       | VLAN 99       |
|--------|---------------|---------------|---------------|
| R1 (HSRP priority 110, preempt) | 192.168.10.2 | 192.168.20.2 | 192.168.99.4 |
| R2 (HSRP priority 100, preempt) | 192.168.10.3 | 192.168.20.3 | 192.168.99.5 |
| SW0    | -             | -             | 192.168.99.2  |
| SW1    | -             | -             | 192.168.99.3  |

### Links

| Link                    | Mode           | Allowed VLANs | Native VLAN |
|-------------------------|----------------|---------------|-------------|
| R1 Gi0/0 - SW0 Fa0/1    | Trunk (802.1Q) | 10, 20, 99    | 999         |
| SW0 Fa0/2 - SW1 Fa0/24  | Trunk (802.1Q) | 10, 20, 99    | 999         |
| R2 Gi0/0 - SW1 Fa0/23   | Trunk (802.1Q) | 10, 20, 99    | 999         |

### Host Placement

| PC   | Switch / port | VLAN     | DHCP address   |
|------|---------------|----------|----------------|
| PC1  | SW0 Fa0/3     | 10 SALES | 192.168.10.10  |
| PC2  | SW0 Fa0/4     | 10 SALES | 192.168.10.11  |
| PC3  | SW0 Fa0/5     | 20 IT    | 192.168.20.10  |
| PC4  | SW0 Fa0/6     | 20 IT    | 192.168.20.11  |
| PC5  | SW0 Fa0/7     | 20 IT    | 192.168.20.12  |
| PC6  | SW1 Fa0/1     | 10 SALES | 192.168.10.12  |
| PC7  | SW1 Fa0/2     | 10 SALES | 192.168.10.13  |
| PC8  | SW1 Fa0/3     | 10 SALES | 192.168.10.14  |
| PC9  | SW1 Fa0/4     | 20 IT    | 192.168.20.13  |
| PC10 | SW1 Fa0/5     | 20 IT    | 192.168.20.14  |

R1 is the DHCP server. Addresses .1 to .9 of each user subnet are excluded so they stay free for the virtual gateway and the router addresses.

## Hardening Summary

| Improvement | What was done |
|-------------|---------------|
| Restricted trunks | `switchport trunk allowed vlan 10,20,99` on every trunk port |
| Native VLAN | Changed from VLAN 1 to unused VLAN 999 on every trunk; routers use `encapsulation dot1Q 999 native` |
| Unused ports | Shut down and moved to VLAN 999 (SW0 Fa0/8-24, Gi0/1-2; SW1 Fa0/6-22, Gi0/1-2) |
| Port security | Access ports limited to 1 sticky MAC address, violation action `shutdown` (SW0 Fa0/3-7, SW1 Fa0/1-5) |
| Management VLAN and SSH | VLAN 99 with an SVI on each switch, SSH version 2 with local users, `transport input ssh` on the VTY lines |
| Management access list | Only the IT subnet can reach VLAN 99 (SSH and ping), and only IT and management hosts can open VTY sessions on the routers |
| Gateway redundancy | HSRP on all three router subinterface pairs, with preempt so R1 takes over again after recovery |
| DHCP | R1 serves pools `SALES` and `IT` instead of static PC addressing |
| DHCP snooping and DAI | Enabled on VLANs 10 and 20; uplinks and router ports are trusted, access ports are rate limited |

The credentials in the configs are throwaway lab values for a simulator, and secrets are stored hashed.

## Key Configuration

Full running configs are in [`configs/`](configs/).

**R1** (router-on-a-stick, HSRP, ACL, DHCP). R2 mirrors it with the addresses from the table above and the default priority:

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.2 255.255.255.0
 standby 20 ip 192.168.20.1
 standby 20 priority 110
 standby 20 preempt
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.4 255.255.255.0
 ip access-group MGMT-ACCESS out
 standby 99 ip 192.168.99.1
 standby 99 priority 110
 standby 99 preempt
interface GigabitEthernet0/0.999
 encapsulation dot1Q 999 native
!
ip access-list extended MGMT-ACCESS
 permit tcp 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255 eq 22
 permit icmp 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 deny ip any any
ip access-list standard VTY-ACCESS
 permit 192.168.20.0 0.0.0.255
 permit 192.168.99.0 0.0.0.255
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
 access-class VTY-ACCESS in
 login local
 transport input ssh
```

**SW0** (VLANs, trunks, management, port security, unused ports, snooping and DAI). SW1 follows the same pattern with its own ports and the address `192.168.99.3`:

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
 ip dhcp snooping trust
 ip arp inspection trust
!
interface range FastEthernet0/3 - 7
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 ip dhcp snooping limit rate 15
!
interface range FastEthernet0/8 - 24
 switchport mode access
 switchport access vlan 999
 shutdown
!
ip dhcp snooping
ip dhcp snooping vlan 10,20
no ip dhcp snooping information option
ip arp inspection vlan 10,20
!
interface Vlan99
 ip address 192.168.99.2 255.255.255.0
ip default-gateway 192.168.99.1
```

VLAN definitions are stored in `vlan.dat`, so they do not appear in `show running-config`.

## Verification

Ping tests between PCs in different VLANs, including across switches:

| Source (VLAN, switch) | Destination (VLAN, switch) | Result     |
|-----------------------|----------------------------|------------|
| PC1 (10, SW0)         | PC10 (20, SW1)             | Successful |
| PC2 (10, SW0)         | PC9 (20, SW1)              | Successful |
| PC8 (10, SW1)         | PC3 (20, SW0)              | Successful |

**Management access:** IT hosts can reach the management VLAN. PC3 pinged SW0 at 192.168.99.2 with 0% loss and logged in over SSH with `ssh -l admin 192.168.99.2`. PC4 logged in to R1 at 192.168.99.4 and PC9 logged in to R2 at 192.168.99.5.

**Access control:** a ping from a SALES host to 192.168.99.2 returned `Destination host unreachable`, and the `deny ip any any` line of `MGMT-ACCESS` on R1 counted 20 matches.

**HSRP failover:** a continuous ping from PC6 to PC10 (`ping -t 192.168.20.14`) lost one packet when R1's uplink was shut down, then resumed through R2. R2 changed from Standby to Active for groups 10, 20 and 99.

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
<summary><code>show standby brief</code> on R1 (normal operation)</summary>

```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gig         10   110 P Active  local           192.168.10.3    192.168.10.1
Gig         20   110 P Active  local           192.168.20.3    192.168.20.1
Gig         99   110 P Active  local           192.168.99.5    192.168.99.1
```
</details>

<details>
<summary><code>show standby brief</code> on R2 (after R1's uplink was shut down)</summary>

```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gig         10   100 P Active  local           unknown         192.168.10.1
Gig         20   100 P Active  local           unknown         192.168.20.1
Gig         99   100 P Active  local           unknown         192.168.99.1
```
</details>

<details>
<summary><code>show access-lists</code> on R1</summary>

```
Extended IP access list MGMT-ACCESS
    10 permit tcp 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255 eq 22 (49 match(es))
    20 permit icmp 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
    30 deny ip any any (20 match(es))
Standard IP access list VTY-ACCESS
    10 permit 192.168.20.0 0.0.0.255 (2 match(es))
    20 permit 192.168.99.0 0.0.0.255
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

<details>
<summary><code>show ip dhcp snooping binding</code> on SW1</summary>

```
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
00:04:9A:68:0B:7B   192.168.10.12    0           dhcp-snooping  10    FastEthernet0/1
00:E0:B0:80:D0:B2   192.168.10.13    0           dhcp-snooping  10    FastEthernet0/2
00:E0:8F:98:DB:60   192.168.10.14    0           dhcp-snooping  10    FastEthernet0/3
00:60:3E:78:AD:4C   192.168.20.13    0           dhcp-snooping  20    FastEthernet0/4
00:01:C9:A5:EA:EA   192.168.20.14    0           dhcp-snooping  20    FastEthernet0/5
Total number of bindings: 5
```
</details>

## What I Learned

- Hosts in different VLANs cannot talk directly. Traffic has to pass through a Layer 3 device, and each router subinterface acts as the gateway for its VLAN.
- Hosts in the same VLAN on different switches only communicate if the trunk between the switches allows that VLAN.
- Changing the native VLAN has to match on both ends of every trunk, including a `native` subinterface on each router.
- HSRP gives hosts one virtual gateway address, so a router failure causes only a brief interruption and the PC settings never change.
- An outbound ACL on the management subinterface filters traffic routed into VLAN 99, but not traffic to the router itself, so the routers also need an `access-class` on their VTY lines.
- Dynamic ARP Inspection depends on the DHCP snooping binding table. Hosts must renew their addresses after snooping is enabled, or their ARP is dropped.
- Port security, shutting down unused ports and restricting trunks all reduce the attack surface of a switch.

## Limitations and Further Improvements

- DHCP runs only on R1. Hosts keep their addresses and gateway if R1 fails, but new leases are not issued until it returns. Splitting the scope across R1 and R2 would remove this.
- Enable the optional DAI checks (`ip arp inspection validate src-mac dst-mac ip`)
- Add HSRP interface tracking so a router lowers its priority when its uplink fails

## Files

| File | Description |
|------|-------------|
| `vlan-inter-vlan-routing.pkt` | Packet Tracer project (open with Cisco Packet Tracer) |
| `topology.png` | Network topology |
| `configs/` | Running configs for R1, R2, SW0 and SW1 |
| `screenshots/` | Supporting screenshots |