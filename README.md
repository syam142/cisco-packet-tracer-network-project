# Enterprise Network Build in Cisco Packet Tracer

Final project for the **Networking Technology** course at Rivier University. I designed, configured and troubleshot a small enterprise network in Cisco Packet Tracer, covering LAN services, wireless, VLANs, trunking and WAN routing with EIGRP.

The full step-by-step report with configuration screenshots is in **[Cisco_Packet_Tracer_Networking_Project.pdf](Cisco_Packet_Tracer_Networking_Project.pdf)**.

## What I built

| Area | What I configured |
|---|---|
| LAN | Cisco 2911 router, switch and three PCs on `10.16.14.0/24`, router interface configured and enabled from the CLI |
| DHCP | DHCP server handing out addresses to the PCs (switched the PCs from static to DHCP) |
| DNS | DNS server with the service enabled and PCs pointed to it |
| Email | Email server for the domain `syammail.com` with user accounts, SMTP/POP3, and mail sent and received between PCs |
| Web | Web server with a custom HTML page, reachable from the PCs' browsers |
| Wireless | Wireless LAN Controller, two lightweight access points, a management PC and two wireless laptops joined by SSID and password |
| VLANs and trunking | Two VLANs (10 and 20) with access ports, 802.1Q trunking, and Layer 3 VLAN interfaces on a 3560 multilayer switch |
| WAN routing | Second site with its own 2911 router and 3560 switch, linked router-to-router and routed with EIGRP |

## IP plan (main LAN)

| Device | Address |
|---|---|
| Network | 10.16.14.0/24 |
| Default gateway (router) | 10.16.14.1 |
| DHCP server | 10.16.14.2 |
| Email server | 10.16.14.3 |
| Web server | 10.16.14.4 |
| DNS server | 10.16.14.5 |

## Commands used to verify the network

```
show ip interface brief    # interface status and addresses
show vlan brief            # VLANs and their access ports
show interfaces trunk      # 802.1Q trunk status
show ip route              # EIGRP-learned routes between the two sites
ping 10.16.14.1            # end-to-end connectivity checks from the PCs
```

## Troubleshooting

The report includes a log of 40 problems I hit and fixed along the way. Some examples:

- PCs timing out on DHCP until the DHCP service was turned on and the gateway and start address were corrected
- Router interfaces staying down until enabled with `no shutdown`
- An IP address overlap on `gig0/0`
- Invalid commands on the multilayer switch, fixed by using `switchport access vlan 20` correctly
- Wrong VLAN assignments, removed with `no vlan` and recreated
- Wireless clients not connecting until the laptops had wireless adapters fitted
- Checking EIGRP neighbor routes with `show ip route` to confirm both networks could reach each other

## Skills

Cisco Packet Tracer, Cisco IOS CLI, IP addressing and subnetting, DHCP, DNS, SMTP/POP3, HTTP, Wireless LAN Controllers, VLANs, 802.1Q trunking, inter-VLAN routing, EIGRP, network troubleshooting.
