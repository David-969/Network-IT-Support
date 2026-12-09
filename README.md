Multi-Building Enterprise Network Design & Implementation


![topology diagram](topology-diagram.png)

Project Overview
Designed, configured, and validated a multi-site enterprise network infrastructure in Cisco Packet Tracer interconnecting three separate office buildings (Building A, Building B, and Building C). The objective was to build a scalable, segmented IPv4 network with automated dynamic routing and zero-touch client IP provisioning across remote branches.


 Network Architecture & Hardware
* Core & Branch Routers: 3x Cisco 2911 Integrated Services Routers (`Router5`, `Router6`, `Router7`)
* Access Layer Switches: 3x Cisco Catalyst 2950-24 Switches (`Switch0`, `Switch1`, `Switch2`)
* End-User Endpoints: 9x Client Workstations (`Laptop0`–`Laptop8`, three per building)
* WAN Topology: Point-to-point GigabitEthernet transit links connecting Building A to Building B, and Building B to Building C



Hierarchical IPv4 Addressing Plan (VLSM)
Engineered a clean IPv4 subnetting scheme separating `/24` local branch networks from `/30` point-to-point WAN transit links to conserve address space and simplify route summarization.

| Network Segment     | Subnet & Mask    | Router Interface     | Interface IP   | Purpose |

| Building A LAN | `192.168.10.0/24` | `Router5` (`Gig0/0`) | `192.168.10.1` | Building A Local Network & Gateway |
| Building B LAN | `192.168.20.0/24` | `Router6` (`Gig0/0`) | `192.168.20.1` | Building B Local Network & Gateway |
| Building C LAN | `192.168.30.0/24` | `Router7` (`Gig0/0`) | `192.168.30.1` | Building C Local Network & Gateway |
| WAN Link (A ↔ B) | `10.0.12.0/30` | `Router5` (`Gig0/1`)<br>`Router6` (`Gig0/1`) | `10.0.12.1`<br>`10.0.12.2` | Point-to-Point Transit (Building A to B) |
| WAN Link (B ↔ C) | `10.0.23.0/30` | `Router6` (`Gig0/2`)<br>`Router7` (`Gig0/1`) | `10.0.23.1`<br>`10.0.23.2` | Point-to-Point Transit (Building B to C) |


Key Implementations & Engineering Highlights

1. Dynamic Routing with OSPF
* Configured single-area OSPF (`router ospf 1`, `area 0`)** across all three Cisco 2911 routers.
* Advertised local LAN subnets and `/30` WAN links using exact wildcard masks (`0.0.0.255` and `0.0.0.3`), enabling automatic route discovery and dynamic path convergence between remote buildings without static routes.

2. Automated Client Provisioning (DHCP)
* Deployed router-based DHCP servers (`BUILDING_A`, `BUILDING_B`, and `BUILDING_C`) on each branch router.
* Configured `ip dhcp excluded-address` ranges (`.1` through `.10`) on every subnet to reserve gateway and infrastructure IPs, dynamically leasing `.11`–`.13` alongside subnet masks, default gateways, and DNS settings (`8.8.8.8`) to all nine laptops.

3. Layer 1/Layer 2 Cabling & Interface Provisioning
* Matched physical cabling standards across device layers (Copper Straight-Through for Router-to-Switch and Switch-to-Host links; Copper Cross-Over for Router-to-Router WAN links).
* Verified physical port mappings and brought all Layer 3 interfaces online (`no shutdown`).


Verification & Troubleshooting Validation
* Interface & Link Health: Confirmed all physical and line protocols reached `up/up` state via `show ip interface brief`.
* OSPF Neighbor Adjacencies: Verified full neighbor relationships across WAN links using `show ip ospf neighbor` and confirmed remote `O` routes populated via `show ip route`.
* DHCP Lease Verification: Audited active client MAC-to-IP bindings on each router using `show ip dhcp binding`.
* End-to-End Connectivity: Executed cross-building ICMP ping tests from Building A (`192.168.10.11`) through Building B to Building C (`192.168.30.11`) with 100% packet delivery.


Technical Skills Demonstrated
`Cisco IOS` • `OSPF Dynamic Routing` • `IPv4 Subnetting (VLSM)` • `DHCP Server Configuration` • `LAN/WAN Architecture` • `Network Troubleshooting & Verification`
