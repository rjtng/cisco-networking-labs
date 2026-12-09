# 03 - VLSM Addressing and RIPv2 Routing

A Cisco Packet Tracer lab that addresses four LANs of very different sizes with variable-length subnet masking (VLSM) and routes between them with RIP version 2. The router Neo is the hub and connects to Oracle, Morpheus and Trinity over serial links.

![Network topology](topology.png)

## Requirements

- LAN capacity: Trinity 1,000,000 hosts, Morpheus 150,000, Neo 30,000 and Oracle 8,000
- Hostnames, an enable secret, a banner, console and VTY passwords, and interface descriptions
- Serial links with a clock rate of 56000, and RIP version 2
- Two PCs per switch using the .10 and .11 addresses, with the first address as the gateway

## Equipment

| Device | Model | Quantity |
|---|---|---|
| Router | Cisco 2911 | 4 |
| Switch | Cisco Catalyst 2960-24TT | 4 |
| PC | PC-PT | 8 |

## Addressing plan

| Segment | Hosts needed | Network | Subnet mask | Usable hosts | Router address |
|---|---|---|---|---|---|
| Trinity LAN (Switch2: PC6, PC7) | 1,000,000 | 10.0.0.0/12 | 255.240.0.0 | 1,048,574 | 10.0.0.1 |
| Morpheus LAN (Switch1: PC4, PC5) | 150,000 | 10.16.0.0/14 | 255.252.0.0 | 262,142 | 10.16.0.1 |
| Neo LAN (Switch3: PC0, PC1) | 30,000 | 10.20.0.0/17 | 255.255.128.0 | 32,766 | 10.20.0.1 |
| Oracle LAN (Switch0: PC2, PC3) | 8,000 | 10.20.128.0/19 | 255.255.224.0 | 8,190 | 10.20.128.1 |
| WAN: Neo - Trinity | 2 | 10.20.160.0/30 | 255.255.255.252 | 2 | .1 / .2 |
| WAN: Neo - Morpheus | 2 | 10.20.160.4/30 | 255.255.255.252 | 2 | .5 / .6 |
| WAN: Neo - Oracle | 2 | 10.20.160.8/30 | 255.255.255.252 | 2 | .9 / .10 |

Each segment gets the smallest block that fits its requirement. The blocks are allocated from largest to smallest and sit back to back, with no overlaps or gaps.

## Configuration highlights

Full configurations: [Neo](configs/Neo.txt), [Oracle](configs/Oracle.txt), [Morpheus](configs/Morpheus.txt), [Trinity](configs/Trinity.txt)

### Routing (all four routers)

```
router rip
 version 2
 passive-interface GigabitEthernet0/0
 network 10.0.0.0
 no auto-summary
```

Version 2 includes subnet masks in its updates, which VLSM requires. `passive-interface` stops RIP updates from being sent onto each LAN.

### DHCP (Neo shown)

```
ip dhcp excluded-address 10.20.0.1 10.20.0.9
!
ip dhcp pool NEO_LAN
 network 10.20.0.0 255.255.128.0
 default-router 10.20.0.1
```

Each router serves its own LAN and excludes the first nine addresses, so PCs start at .10.

### Remote access

```
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
```

The routers accept SSH version 2 with a local user and refuse Telnet. Passwords are encrypted in the configuration, and unused router interfaces are shut down.

## Results

### Routing

Neo learned all three remote LANs through RIP (`show ip route`, RIP entries):

```
R       10.0.0.0/12 [120/1] via 10.20.160.2, 00:00:14, Serial0/1/0
R       10.16.0.0/14 [120/1] via 10.20.160.6, 00:00:13, Serial0/0/1
R       10.20.128.0/19 [120/1] via 10.20.160.10, 00:00:10, Serial0/0/0
```

### Connectivity

Pings from PC0 to PC2, PC4 and PC7, and from PC6 to PC0, succeeded.

![Successful ping tests](screenshots/ping-tests.png)

### DHCP and SSH

PC0 received 10.20.0.10 from Neo, then logged in to Neo over SSH.

![PC0 renewing its address and connecting over SSH](screenshots/dhcp-and-ssh.png)

## Scope and limitations

- All logins use the shared lab password `cisco`, and type 7 passwords can be reversed. A real network needs strong, unique passwords.
- Neo is a single point of failure: if it goes down, the sites cannot reach each other.
- Switch configuration is outside the scope of this lab.

## How to open

Open `vlsm-wan.pkt` in Cisco Packet Tracer. The console and enable password is `cisco`; the SSH login is `admin` with the same password.
