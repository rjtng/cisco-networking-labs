# 05 - NexaCall Contact Center: 3-Floor VoIP Network

A fictional call center ("NexaCall Contact Center" is a placeholder name) spread over three floors. Each floor has its own VLAN and subnet, IP phones with floor-specific extensions, PCs, a wireless access point with wireless clients, and printers. A server sits in the server room. Router5 routes between the floors (router-on-a-stick), hands out DHCP addresses and runs the phone system (Cisco CME). Router1 and Router5 exchange routes with EIGRP.

![Topology](topology.png)

*The diagram is drawn from the configs. The Packet Tracer view of the finished network is under Results.*

## What is in the network

| Item | Count | Details |
|---|---|---|
| Routers | 2 | Router1 (server room), Router5 (building router, DHCP, phone system) - 2811 |
| Switches | 4 | CoreSwitch (3560-24PS) and one 2960-24TT per floor |
| IP phones | 12 | 7960, extensions by floor |
| PCs | 13 | 3 on IT, 4 on Admin, 6 on Agents |
| Access points | 3 | AP1 (IT), AP2 (Admin), A_AP1 (Agents) |
| Printers | 5 | IT_Printer1, Printer0(2), Printer0(3), A_Printer1, A_Printer2 - all wireless, all DHCP clients |
| Server | 1 | Server-PT in the server room |

## Floors

| Floor | Office | Switch | VLAN | Subnet | Phone extensions |
|---|---|---|---|---|---|
| 1st | Call Center Agents | Switch_Agents | 30 | 192.168.30.0/24 | 17xx (1767, 1764, 1712, 1734, 1790, 1783) |
| 2nd | Admin Office | Switch_Admin | 20 | 192.168.20.0/24 | 22xx (2278, 2221, 2256, 2298) |
| 3rd | IT Department | Switch_IT | 10 | 192.168.10.0/24 | 18xx (1865, 1890) |

All phones sit in a separate **voice VLAN 50** (192.168.50.0/24). The PC plugged into each phone stays in its floor's VLAN.

## Addressing

| Device | Interface | Address | Connects to |
|---|---|---|---|
| Router1 | Fa0/0 | 10.0.0.1/30 | Router5 Fa0/0 |
| Router1 | Fa0/1 | 8.8.8.1/24 | Server |
| Server | Fa0 | 8.8.8.8/24, gateway 8.8.8.1 | Router1 Fa0/1 |
| Router5 | Fa0/0 | 10.0.0.2/30 | Router1 Fa0/0 |
| Router5 | Fa0/1.10 | 192.168.10.1/24 | IT VLAN 10 (gateway) |
| Router5 | Fa0/1.20 | 192.168.20.1/24 | Admin VLAN 20 (gateway) |
| Router5 | Fa0/1.30 | 192.168.30.1/24 | Agents VLAN 30 (gateway) |
| Router5 | Fa0/1.50 | 192.168.50.1/24 | Voice VLAN 50 (gateway and phone system address) |

PCs, phones and printers all get their address by DHCP from Router5. The first 20 addresses of every subnet (`.1` to `.20`) are never handed out, so `.1` stays the router and `.2` to `.20` stay free for fixed devices. DHCP starts at `.21`.

| DHCP pool | Network | Gateway | DNS | Extra |
|---|---|---|---|---|
| IT_POOL | 192.168.10.0/24 | 192.168.10.1 | 8.8.8.8 | |
| ADMIN_POOL | 192.168.20.0/24 | 192.168.20.1 | 8.8.8.8 | |
| AGENT_POOL | 192.168.30.0/24 | 192.168.30.1 | 8.8.8.8 | |
| VOICE_POOL | 192.168.50.0/24 | 192.168.50.1 | - | option 150 = 192.168.50.1 (where the phones find the phone system) |

## Cable plan

| Link | One end | Other end |
|---|---|---|
| Server to Router1 | Server Fa0 | Router1 Fa0/1 |
| Router1 to Router5 | Router1 Fa0/0 | Router5 Fa0/0 |
| Router5 to CoreSwitch | Router5 Fa0/1 | CoreSwitch Fa0/1 (trunk) |
| CoreSwitch to Switch_IT | CoreSwitch Fa0/2 | Switch_IT Fa0/1 (trunk) |
| CoreSwitch to Switch_Admin | CoreSwitch Fa0/3 | Switch_Admin Fa0/1 (trunk) |
| CoreSwitch to Switch_Agents | CoreSwitch Fa0/4 | Switch_Agents Fa0/1 (trunk) |
| Phones and the AP on each floor | Floor switch Fa0/2 - Fa0/24 | |

Server to router, router to router and switch to switch links are crossover cables. Router to switch and phone/PC to switch links are straight-through. The PC of each desk plugs into the PC port of its phone.

## How it works

- **Router-on-a-stick.** Router5 Fa0/1 is one trunk to CoreSwitch with four subinterfaces, one per VLAN (10, 20, 30 and 50). Each subinterface is the gateway of its VLAN. CoreSwitch only carries the VLANs (its `ip routing` line is on but unused, because it has no routed interfaces).
- **Voice VLAN.** Every access port on the floor switches has `switchport access vlan <floor VLAN>` and `switchport voice vlan 50`. The phone learns VLAN 50 from the switch and tags its own traffic; the PC behind it is untagged and stays in the floor VLAN.
- **DHCP on Router5.** One pool per floor plus a voice pool. The voice pool adds option 150, which tells each phone to register with the phone system at 192.168.50.1.
- **Phone system (CME).** `telephony-service` on Router5 listens on 192.168.50.1 port 2000. There are 12 `ephone-dn` numbers and 12 `ephone` entries. Each ephone is tied to one phone's MAC address, which is what gives each phone a number from its own floor (17xx on the 1st floor, 22xx on the 2nd, 18xx on the 3rd).
- **Routing.** Router1 and Router5 run EIGRP AS 1, so the floors can reach the server and the server can reach the floors. Router5 also has a default route towards Router1.
- **Wireless.** Each AP is cabled to a port on its floor switch, so wireless clients join the floor's VLAN and get a floor address by DHCP. IT_PC3 and the five printers are wireless clients, and they use DHCP too.

## Phone extensions

| Floor | Phone | Extension | ephone | MAC address |
|---|---|---|---|---|
| 1st - Agents | A_IP1 | 1712 | 9 | 00D0.D3B8.5C8B |
| 1st - Agents | A_IP2 | 1764 | 8 | 0001.434C.2B9C |
| 1st - Agents | A_IP3 | 1767 | 7 | 000A.F325.4108 |
| 1st - Agents | A_IP4 | 1734 | 10 | 00E0.F9E8.486E |
| 1st - Agents | A_IP5 | 1790 | 11 | 0003.E436.06D9 |
| 1st - Agents | A_IP6 | 1783 | 12 | 0001.63B6.8D98 |
| 2nd - Admin | Admin_IP1 | 2278 | 3 | 000A.F374.96E9 |
| 2nd - Admin | Admin_IP2 | 2221 | 4 | 0060.5CA8.1AA4 |
| 2nd - Admin | Admin_IP3 | 2256 | 5 | 000D.BDD8.5A12 |
| 2nd - Admin | Admin_IP4 | 2298 | 6 | 0090.2B0E.5784 |
| 3rd - IT | IT_IP1 | 1865 | 1 | 00D0.D30A.1304 |
| 3rd - IT | IT_IP2 | 1890 | 2 | 0040.0BCE.67D7 |

Packet Tracer shows each registered phone's extension next to its icon, and every number starts with its floor's prefix (see the topology screenshot under Results). MAC addresses belong to the phones in the `.pkt` file. If you rebuild the phones, replace the `mac-address` lines in `configs/Router5.txt` with the new phones' MACs.

## Build order

1. Cable the devices as in the cable plan. IT_PC3 needs a wireless card (for example the WMP300N) in place of its Ethernet card.
2. Paste the configs in `configs/`: Router1, Router5, CoreSwitch, then Switch_IT, Switch_Admin and Switch_Agents. Each file starts with `enable` and ends with `write memory`.
3. Server: IP `8.8.8.8`, mask `255.255.255.0`, gateway `8.8.8.1`; turn the DNS service on.
4. Access points: on each AP open Config, then Port 1, and set an SSID (for example `CallCenterWiFi3` for the IT floor and `CallCenterWiFi2` for the Admin floor) and the wireless security. Set the wireless PC and printers on that floor to the same SSID and security settings.
5. Set every PC and printer to DHCP (for the wireless clients, on the wireless interface).

## Tests

| Check | Where | Command | Expected |
|---|---|---|---|
| VLANs exist | CoreSwitch and each floor switch | `show vlan brief` | VLANs 10, 20, 30 and 50 on CoreSwitch; the floor VLAN and 50 on each floor switch |
| Trunks | CoreSwitch | `show interfaces trunk` | Fa0/1 to Fa0/4 trunking |
| EIGRP | Router5 | `show ip eigrp neighbors` | Router1 (10.0.0.1) |
| Server route | Router5 | `show ip route` | an EIGRP route (D) to 8.8.8.0/24 |
| DHCP leases | Router5 | `show ip dhcp binding` | phones in 192.168.50.x, PCs and printers in their floor subnet, nothing from `.1` to `.20` |
| Phones | Router5 | `show ephone` | all 12 phones registered, each with a 192.168.50.x address |
| Numbers | each phone | GUI tab, display | extension prefix matches the floor: 17 / 22 / 18 |
| Server reachable | any PC | `ping 8.8.8.8` | replies |
| Between floors | a PC on one floor | `ping` a PC on another floor | replies |
| Call within a floor | a 17xx phone | dial another 17xx number | the other phone rings |
| Call between floors | a 17xx phone | dial a 22xx, then an 18xx number | each rings |

To place a call in Packet Tracer, click the phone, open its GUI tab, pick up the handset and dial on the keypad.

## Results

### DHCP and phone registration

Router5's CLI after the network starts: `show ip dhcp binding` is empty at first, then all 12 phones register with the phone system, and the next `show ip dhcp binding` lists the leases.

![Router5 phone registration and DHCP bindings](screenshots/router5-dhcp-and-phone-registration.png)

- All 12 ephones (1 to 12) registered, each from an address between 192.168.50.21 and 192.168.50.32.
- The voice pool holds 12 leases, and the MAC address of each lease is the MAC configured for that ephone in `configs/Router5.txt`.
- Every pool hands out addresses from `.21` upward, and nothing is leased from `.1` to `.20`. The table has 4 leases in 192.168.10.0/24 (IT), 5 in 192.168.20.0/24 (Admin), 8 in 192.168.30.0/24 (Agents) and 12 in 192.168.50.0/24 (voice): 29 in all.
- IT_Printer1, one of the wireless printers, is in the table too: it has 192.168.10.22 (MAC 00E0.B0A6.4954).
- The 2nd floor has six PCs and printers but five leases. Both printers (Printer0(2), MAC 0010.1177.C4D2, and Printer0(3), MAC 0090.0C05.0586) are in the table, so the device without a DHCP address in this screenshot is one of the four Admin PCs.
- Requests from all four VLANs (10, 20, 30 and 50) reached Router5 across the CoreSwitch trunks.

### Topology as built

![Packet Tracer topology with port labels and phone extensions](screenshots/packet-tracer-topology.png)

Each phone shows its extension next to its icon, and every number starts with its floor's prefix: 18xx on the 3rd floor (IT_IP1 1865, IT_IP2 1890), 22xx on the 2nd floor (Admin_IP1 2278, Admin_IP2 2221, Admin_IP3 2256, Admin_IP4 2298) and 17xx on the 1st floor (A_IP1 1712, A_IP2 1764, A_IP3 1767, A_IP4 1734, A_IP5 1790, A_IP6 1783). The port labels match the cable plan.

### Routing

![show ip eigrp neighbors on Router5](screenshots/router5-eigrp-neighbors.png)

Router5 has one EIGRP neighbor, 10.0.0.1 (Router1) on Fa0/0.

### Connectivity

![A_PC5 pings the server](screenshots/a-pc5-ping-server.png)

A_PC5 (1st floor, Agents) pings the server at 8.8.8.8. In the first run the first request times out and the other three are answered; the second run gets 4 of 4 replies. The replies arrive with TTL 126, which fits two routers between the PC and the server. Router1 has no static routes, so replies can only come back because it learned the floor subnets from Router5 through EIGRP.

![Admin_PC4 pings the IT floor](screenshots/admin-pc4-ping-it-floor.png)

Admin_PC4 (2nd floor, Admin) pings 192.168.10.1, the IT gateway on Router5, and gets 4 of 4 replies (TTL 255, the router's own interface). It then pings 192.168.10.21, a host on the IT floor: the first run loses its first request and gets 3 replies, and the second run gets 4 of 4. The replies arrive with TTL 127, which fits one router (Router5) between the two floors.

### Call between floors

Admin_IP1 (2278, 2nd floor) dials A_IP1 (1712, 1st floor). The caller shows "To: 1712" and "Ring Out" while the other phone shows "From: 2278":

![Admin_IP1 calls A_IP1 - ringing](screenshots/call-admin-to-agents-ringing.png)

Then both phones show "Connected":

![Admin_IP1 and A_IP1 connected](screenshots/call-admin-to-agents-connected.png)

## If something doesn't work

- **A PC shows 169.254.x.x.** No DHCP answer. Check `show vlan brief` on every switch on the path (the floor VLAN must exist on the floor switch and on CoreSwitch), then `show interfaces trunk`.
- **A phone has no number or stays at "Registering".** Check that it got a 192.168.50.x address (`show ip dhcp binding` on Router5), then `show ephone`. If its MAC isn't in the list, the ephone MAC is wrong.
- **A phone has the wrong floor's number.** Its MAC is on the wrong ephone. Swap the `mac-address` lines of the two ephones.
- **No EIGRP neighbor.** Check that Router1 Fa0/0 and Router5 Fa0/0 are up and both routers use EIGRP AS 1.
- **A device got an address from `.1` to `.20`.** Run `clear ip dhcp binding *` on Router5 and renew that device.
- **A wireless PC or printer has no address.** Check that it joined its floor's AP (the dotted line in the topology) and that its SSID and security settings match the AP. Then set its IP configuration to Static and back to DHCP to send a new request, and look for it in `show ip dhcp binding`.

## Notes and assumptions

- "NexaCall" is a placeholder company name; rename it freely.
- The server address 8.8.8.8 is a real public address used here as a stand-in for the internet and DNS. A private range would be cleaner in a real design.
- The devices have no passwords, so nothing secret is in the configs. The Wi-Fi keys are set on the access points and are not published here.
- The IT floor's access point uses WEP and the Admin floor's uses no security. That is fine for a lab, but neither is acceptable on a real network: use WPA2 or WPA3.
- No QoS is configured. A production call center would add QoS for voice traffic.

## Ideas to extend

- Make the LAN-facing EIGRP interfaces passive (Router5's subinterfaces and Router1 Fa0/1).
- Add an enable secret and SSH to every device.
- Use WPA2-PSK on the three access points and on the six wireless clients (IT_PC3 and the five printers).
- Limit each trunk to the VLANs it needs (`switchport trunk allowed vlan`) and shut down unused ports.
- Trust the phones' QoS markings on the phone ports (`mls qos trust device cisco-phone`).
- Move inter-VLAN routing to the 3560 with SVIs and keep Router5 for phones and the uplink.
