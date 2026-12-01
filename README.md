# Cisco Packet Tracer Labs

Networking labs I built in Cisco Packet Tracer while training for a networking role (CCNA track). Each folder has the `.pkt` file and a screenshot of the topology. Open the `.pkt` files in Cisco Packet Tracer.

| Lab | What it shows |
|---|---|
| [vlans-stp](vlans-stp/) | VLANs across two switches, with Spanning Tree Protocol blocking the redundant link to prevent a loop |
| [enterprise-vlan-network](enterprise-vlan-network/) | Enterprise network: core switch, 6 access switches, 6 VLANs, inter-VLAN routing and DHCP on a router, OSPF between 3 routers |
| [campus-network](campus-network/) | Campus design: firewall router, layer 3 core switch, CCTV, WiFi, VoIP, classroom labs and an admin department |
| [static-routing](static-routing/) | Two routers, a switch and a PC, connected with static routes |
| [ospf-routing](ospf-routing/) | The same small layout, using OSPF dynamic routing |

## enterprise-vlan-network

![Topology](enterprise-vlan-network/topology.jpg)

Six VLANs, one per department:

| VLAN | Department | Subnet |
|---|---|---|
| 10 | Sales | 192.168.10.0/24 |
| 20 | Engineering | 192.168.20.0/24 |
| 30 | Finance | 192.168.30.0/24 |
| 40 | HR | 192.168.40.0/24 |
| 50 | Management | 192.168.50.0/24 |
| 99 | Servers | 192.168.99.0/24 |

Router configs are in [`enterprise-vlan-network/configs`](enterprise-vlan-network/configs). The three routers all have the default hostname `Router`, so they are named by role:

- **Router 2 (middle router):** router-on-a-stick on `Gi0/2` with one 802.1Q subinterface per VLAN (gateway is `.1` in each subnet), a DHCP pool per VLAN, and OSPF process 1 in area 0. Links: `10.0.0.2/30` to Router 1, `10.0.1.1/30` to Router 3.
- **Router 1:** `10.0.0.1/30`, OSPF area 0 on that link. NAT overload is configured (inside `Gi0/0`, outside `Gi0/1`), but `Gi0/1` is shut down and there is no default route, so NAT is not active and there is no internet access in this lab.
- **Router 3:** `10.0.1.2/30`, OSPF area 0.

Status: work in progress. Engineering (VLAN 20) PCs cannot reach the servers in VLAN 99 yet, and I am still debugging it. Switch configs and ping results are not added yet.

## Other labs

- **campus-network:** topology and `.pkt` only. Some links were still coming up in the screenshot.
- **static-routing** and **ospf-routing:** topology and `.pkt` only.
- **vlans-stp:** topology and `.pkt` only. In the screenshot, one of the two links between the switches is orange: STP has blocked it to prevent a loop.

More configs and verification output (`show ip route`, `show ip ospf neighbor`, `show spanning-tree`, ping results) will be added lab by lab.

Built by Asad Moursi with Cisco Packet Tracer.
