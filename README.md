## Multi-Building Enterprise Network Design & Implementation


![topology diagram](topology-diagram.png)

## Project Overview
Designed, configured, and validated a multi-site enterprise network infrastructure in **Cisco Packet Tracer** interconnecting three separate office buildings (**Building A**, **Building B**, and **Building C**). The objective was to build a scalable, segmented IPv4 network with automated dynamic routing and zero-touch client IP provisioning across remote branches.

---

## Network Architecture & Hardware
* **Core & Branch Routers:** 3x Cisco 2911 Integrated Services Routers (`Router5`, `Router6`, `Router7`)
* **Access Layer Switches:** 3x Cisco Catalyst 2950-24 Switches (`Switch0`, `Switch1`, `Switch2`)
* **End-User Endpoints:** 9x Client Workstations (`Laptop0`–`Laptop8`, three per building)
* **WAN Topology:** Point-to-point GigabitEthernet transit links connecting Building A to Building B, and Building B to Building C

---

## Hierarchical IPv4 Addressing Plan (VLSM)
Engineered a clean IPv4 subnetting scheme separating `/24` local branch networks from `/30` point-to-point WAN transit links to conserve address space and simplify route summarization.

| Network Segment | Subnet & Mask | Router Interface | Interface IP | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Building A LAN** | `192.168.10.0/24` | `Router5` (`Gig0/0`) | `192.168.10.1` | Building A Local Network & Gateway |
| **Building B LAN** | `192.168.20.0/24` | `Router6` (`Gig0/0`) | `192.168.20.1` | Building B Local Network & Gateway |
| **Building C LAN** | `192.168.30.0/24` | `Router7` (`Gig0/0`) | `192.168.30.1` | Building C Local Network & Gateway |
| **WAN Link (A ↔ B)** | `10.0.12.0/30` | `Router5` (`Gig0/1`)<br>`Router6` (`Gig0/1`) | `10.0.12.1`<br>`10.0.12.2` | Point-to-Point Transit (Building A to B) |
| **WAN Link (B ↔ C)** | `10.0.23.0/30` | `Router6` (`Gig0/2`)<br>`Router7` (`Gig0/1`) | `10.0.23.1`<br>`10.0.23.2` | Point-to-Point Transit (Building B to C) |

---

## Key Implementations & Engineering Highlights

### 1. Dynamic Routing with OSPF
* Configured single-area **OSPF (`router ospf 1`, `area 0`)** across all three Cisco 2911 routers.
* Advertised local LAN subnets and `/30` WAN links using exact wildcard masks (`0.0.0.255` and `0.0.0.3`), enabling automatic route discovery and dynamic path convergence between remote buildings without static routes.

### 2. Automated Client Provisioning (DHCP)
* Deployed router-based DHCP servers (`BUILDING_A`, `BUILDING_B`, and `BUILDING_C`) on each branch router.
* Configured `ip dhcp excluded-address` ranges (`.1` through `.10`) on every subnet to reserve gateway and infrastructure IPs, dynamically leasing `.11`–`.13` alongside subnet masks, default gateways, and DNS settings (`8.8.8.8`) to all nine laptops.

### 3. Layer 1/Layer 2 Cabling & Interface Provisioning
* Matched physical cabling standards across device layers (Copper Straight-Through for Router-to-Switch and Switch-to-Host links; Copper Cross-Over for Router-to-Router WAN links).
* Verified physical port mappings and brought all Layer 3 interfaces online (`no shutdown`).

---

## Verification & Troubleshooting Validation
* **Interface & Link Health:** Confirmed all physical and line protocols reached `up/up` state via `show ip interface brief`.
* **OSPF Neighbor Adjacencies:** Verified full neighbor relationships across WAN links using `show ip ospf neighbor` and confirmed remote `O` routes populated via `show ip route`.
* **DHCP Lease Verification:** Audited active client MAC-to-IP bindings on each router using `show ip dhcp binding`.
* **End-to-End Connectivity:** Executed cross-building ICMP ping tests from Building A (`192.168.10.11`) through Building B to Building C (`192.168.30.11`) with 100% packet delivery.

---

## Technical Skills Demonstrated
`Cisco IOS` • `OSPF Dynamic Routing` • `IPv4 Subnetting (VLSM)` • `DHCP Server Configuration` • `LAN/WAN Architecture` • `Network Troubleshooting & Verification`




---


# Hierarchical Enterprise VLAN & Router-on-a-Stick Network Design

![campus topology](campus-topology.png)

## Project Overview
Designed, segmented, and implemented a hierarchical two-tier enterprise campus network in **Cisco Packet Tracer** supporting four distinct business departments (**HR**, **IT**, **Sales**, and **Credit**). The architecture isolates departmental broadcast domains at Layer 2 using **802.1Q VLANs and Trunking**, while providing centralized Layer 3 inter-VLAN routing and automated **DHCP** provisioning via **Router-on-a-Stick**.

---

## Network Architecture & Hardware
* **Core Layer 3 Gateway:** 1x Cisco ISR4331 Integrated Services Router (`Router0`)
* **Distribution Layer Switches:** 2x Cisco Catalyst 2960-24TT Switches (`Switch2`, `Switch3`)
* **Access Layer Switches:** 4x Cisco Catalyst 2960-24TT Switches (`Switch0`, `Switch1`, `Switch4`, `Switch5`)
* **End-User Workstations:** 24x Client Laptops (six endpoints per department)

---

## Departmental VLAN & IPv4 Addressing Plan

| Department | VLAN ID | Subnet & Mask | Router Subinterface | Default Gateway | Switch Path |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HR** | `VLAN 10` | `192.168.10.0/24` | `Gig0/0/0.10` | `192.168.10.1` | `Switch2` → `Switch0` |
| **IT** | `VLAN 20` | `192.168.20.0/24` | `Gig0/0/0.20` | `192.168.20.1` | `Switch2` → `Switch1` |
| **Sales** | `VLAN 30` | `192.168.30.0/24` | `Gig0/0/1.30` | `192.168.30.1` | `Switch3` → `Switch4` |
| **Credit** | `VLAN 40` | `192.168.40.0/24` | `Gig0/0/1.40` | `192.168.40.1` | `Switch3` → `Switch5` |

---

## Key Implementations & Engineering Highlights

### 1. Layer 2 Segmentation & 802.1Q Trunking
* Segregated departmental traffic into dedicated broadcast domains (`VLAN 10`, `VLAN 20`, `VLAN 30`, and `VLAN 40`) across four access-layer switches.
* Configured access ports with `spanning-tree portfast` for rapid host link initialization and established **IEEE 802.1Q trunks** between access, distribution, and core router uplinks to carry multi-VLAN tagged frames cleanly.

### 2. Inter-VLAN Routing (Router-on-a-Stick)
* Configured virtual subinterfaces (`Gig0/0/0.10`, `Gig0/0/0.20`, `Gig0/0/1.30`, and `Gig0/0/1.40`) on `Router0` with explicit `encapsulation dot1Q <vlan-id>` bindings.
* Enabled seamless Layer 3 communication across all four departmental subnets while maintaining broadcast isolation at Layer 2.

### 3. Multi-Scope DHCP Server Provisioning
* Deployed four dedicated DHCP pools (`HR_VLAN10`, `IT_VLAN20`, `SALES_VLAN30`, and `CREDIT_VLAN40`) on `Router0`.
* Reserved `.1`–`.10` on each subnet via `ip dhcp excluded-address` and dynamically provisioned IP addresses (`.11`+), subnet masks, gateways, and DNS servers to all 24 workstations.

---

## Verification & Troubleshooting Validation
* **Trunk & VLAN Integrity:** Verified active 802.1Q trunk links and allowed VLAN lists across distribution and access switches via `show interfaces trunk` and `show vlan brief`.
* **Subinterface Routing Table:** Confirmed connected subinterface routes (`C`) populated in `Router0` using `show ip route` and `show ip interface brief`.
* **DHCP Lease Audits:** Validated dynamic IP allocations across all four scopes via `show ip dhcp binding`.
* **Cross-Departmental Reachability:** Verified end-to-end ICMP connectivity between isolated VLANs (e.g., HR `192.168.10.11` to Credit `192.168.40.11`).

---

## Technical Skills Demonstrated
`VLAN Segmentation` • `802.1Q Trunking` • `Inter-VLAN Routing (Router-on-a-Stick)` • `Multi-Scope DHCP` • `Spanning Tree PortFast` • `Hierarchical Network Design` • `Cisco IOS`


---

# Enterprise Layer 3 Multilayer Switch & Centralized Data Center Network

![Multilayer Core Network Topology](multilayer-core-network-topology.png)

## Project Overview
Designed, segmented, and implemented an enterprise campus core network in **Cisco Packet Tracer** utilizing a **Cisco Catalyst 3560-24PS Multilayer Switch** for wire-speed inter-VLAN routing and a **Cisco CGR1240 Router** connecting to centralized data center servers. The architecture supports five isolated departments (**IT**, **HR**, **Sales**, **Credit**, and **Accountant**) with automated cross-subnet **DHCP relay**, **OSPF dynamic routing**, and centralized **DNS/Web services**.

---

## Network Architecture & Hardware
* **Layer 3 Core Switch:** 1x Cisco Catalyst 3560-24PS Multilayer Switch (`Multilayer Switch0`)
* **WAN / Data Center Edge Router:** 1x Cisco CGR1240 Industrial Router (`Router2`)
* **Access Layer Switches:** 5x Cisco Catalyst 2960-24TT Switches (`Switch1`, `Switch2`, `Switch3`, `Switch5`, `Switch7`)
* **Centralized Enterprise Servers:** 2x Dedicated Servers (`Server0` for DHCP/DNS, `Server1` for Intranet Web Hosting)
* **End-User Workstations:** 15x Departmental Client Laptops (three endpoints per department)

---

## Departmental VLAN & IPv4 Addressing Plan

| Segment / Department | VLAN ID | Subnet & Mask | Layer 3 Gateway | Gateway IP | Infrastructure Node |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **IT** | `VLAN 10` | `192.168.10.0/24` | `Multilayer Switch0` (`Vlan10`) | `192.168.10.1` | `Switch7` |
| **HR** | `VLAN 20` | `192.168.20.0/24` | `Multilayer Switch0` (`Vlan20`) | `192.168.20.1` | `Switch5` |
| **Sales** | `VLAN 30` | `192.168.30.0/24` | `Multilayer Switch0` (`Vlan30`) | `192.168.30.1` | `Switch1` |
| **Credit** | `VLAN 40` | `192.168.40.0/24` | `Multilayer Switch0` (`Vlan40`) | `192.168.40.1` | `Switch2` |
| **Accountant** | `VLAN 50` | `192.168.50.0/24` | `Multilayer Switch0` (`Vlan50`) | `192.168.50.1` | `Switch3` |
| **Core Transit Link** | — (Routed) | `10.0.0.0/30` | `Switch0` ↔ `Router2` | `.1` / `.2` | Point-to-Point Core Uplink |
| **Server0 Network** | — (Routed) | `10.10.100.0/24` | `Router2` | `10.10.100.1` | `Server0` (`10.10.100.10` — DHCP/DNS) |
| **Server1 Network** | — (Routed) | `10.10.200.0/24` | `Router2` | `10.10.200.1` | `Server1` (`10.10.200.10` — Web Portal) |

---

## Key Implementations & Engineering Highlights

### 1. Wire-Speed Inter-VLAN Routing (SVIs)
* Enabled global Layer 3 routing (`ip routing`) on the **Catalyst 3560-24PS Multilayer Switch**.
* Configured five **Switch Virtual Interfaces (`Vlan10`–`Vlan50`)** as departmental default gateways, eliminating Router-on-a-Stick hairpin bottlenecks and isolating Layer 2 broadcast traffic per department.
* Established **IEEE 802.1Q trunks** (`switchport trunk encapsulation dot1q`) across all five access-layer uplinks and enabled `spanning-tree portfast` on user-facing ports.

### 2. Centralized DHCP Relay (`ip helper-address`) & DNS
* Deployed `ip helper-address 10.10.100.10` across all five departmental SVIs on `Multilayer Switch0` to convert local client `DHCPDISCOVER` broadcasts into unicast packets forwarded to `Server0`.
* Configured five centralized DHCP scopes and internal DNS A-records (`portal.company.local` → `10.10.200.10`) so every workstation across all five VLANs automatically receives IP settings and resolves internal web apps by hostname.

### 3. Dynamic Routing Between Core Switch & Edge Router (OSPF)
* Converted the core uplink between `Multilayer Switch0` and `Router2` into a Layer 3 `/30` routed link (`no switchport`) and configured single-area **OSPF (`router ospf 1`, `area 0`)** so campus VLANs and server subnets dynamically exchange routes.

---

## Verification & Troubleshooting Validation
* **SVI & Trunk Status:** Verified all five SVIs reached `up/up` state and confirmed active 802.1Q trunking via `show ip interface brief` and `show interfaces trunk`.
* **OSPF Route Exchange:** Confirmed neighbor adjacency between `Multilayer Switch0` and `Router2` via `show ip ospf neighbor` and verified `O` routes in `show ip route`.
* **End-to-End Service Validation:** Confirmed clients in every VLAN leased valid DHCP addresses from `10.10.100.10` and successfully loaded the internal portal hosted on `Server1` (`10.10.200.10`) via DNS name resolution.

---

## Technical Skills Demonstrated
`Multilayer Switching (SVI)` • `Layer 3 IP Routing` • `DHCP Relay (ip helper-address)` • `OSPF Dynamic Routing` • `802.1Q VLAN Trunking` • `Centralized DNS & DHCP` • `Cisco IOS`


---

# Network Traffic Analysis & Deep Packet Inspection with Wireshark

![PING PACKETS](PING-PACKETS.png)

![DHCP EXCHANGE](DHCP-EXCHANGE.png)

## Project Overview
Conducted live network traffic capture, protocol dissection, and security troubleshooting using **Wireshark** on **Kali Linux** (`david@kali`) inside a virtualized **VMware Workstation** lab (`192.168.17.0/24`). The objective was to inspect real-time Layer 2 through Layer 7 network behavior, diagnose authentication failures, verify DHCP/DNS/ICMP flows, and analyze throughput and TCP anomalies.

---

## Lab Environment & Network Parameters
* **Analysis Workstation:** Kali Linux (`192.168.17.128`, Interface: `eth0`)
* **Target Host / Peer Node:** Windows / Lab Target (`192.168.17.129`)
* **Default Gateway / DNS Forwarder:** `192.168.17.2`
* **Local Subnet Segment:** `192.168.17.0/24` (VMware Virtual Network)
* **Primary Tooling:** Wireshark (`sudo wireshark`), Wireshark Flow Graphs, and I/O Throughput Graphs

---

## Key Packet Analysis & Engineering Highlights

### 1. Core Protocol Dissection (ARP, DHCP, DNS, ICMP & TLS)
* **Address Resolution (ARP) & DHCP Lease Flow:** Captured Layer 2 broadcast ARP requests (`Who has 192.168.17.2? Tell 192.168.17.1`) alongside full **DHCP Request / DHCP ACK** handshakes (`Transaction ID 0x3f445e0b`) and local **LLMNR** queries (`ANY CLOUDNET`) using Wireshark **Flow Graphs**.
* **DNS Query & Response Inspection:** Applied the `dns` display filter to trace standard `A` and `AAAA` queries from `192.168.17.128` to `192.168.17.2` (resolving domains such as `example.org`, `www.youtube.com`, and Mozilla services) and verified `CNAME` chains and authoritative `SOA` records.
* **ICMP Reachability & Latency Verification:** Filtered `icmp` traffic to validate end-to-end Echo Request/Reply pairs (`ping 8.8.8.8`), inspecting sequence numbers, TTL values (`ttl=64` outbound, `ttl=128` inbound), and round-trip response timing.
* **Encrypted Web Traffic (TLSv1.2):** Observed TCP 3-way handshakes (`SYN`, `SYN-ACK`, `ACK`) transitioning into encrypted `TLSv1.2 Application Data` sessions on port `443`.

### 2. SMB2 Authentication & Access Troubleshooting
* Inspected internal host-to-host **SMB2 (`Server Message Block`)** and **NetBIOS (`NBSS`)** traffic between `192.168.17.128` and `192.168.17.129`.
* Identified NTLMSSP authentication negotiation sequences (`NTLMSSP_NEGOTIATE`, `NTLMSSP_CHALLENGE`, `NTLMSSP_AUTH`) and pinpointed specific security error responses including **`STATUS_LOGON_FAILURE`** and **`STATUS_ACCESS_DENIED`** during `IPC$` tree connection requests, followed by TCP session resets (`RST, ACK`).

### 3. Traffic Volume & TCP Error Graphing
* Generated **Wireshark I/O Graphs (`eth0`)** across a 1,250-second capture window (`1 sec Intervals`) to visualize packet-per-second throughput bursts (peaking above `150 packets/sec`) and monitor `tcp.analysis` error flags.

---

## Display Filters & Diagnostic Workflows Used
* `icmp` — Isolated external ping requests and replies to `8.8.8.8`.
* `dns` — Audited domain name resolution queries, `CNAME` aliases, and response codes.
* `tcp.analysis...` — Monitored TCP retransmissions, resets, and window behavior via I/O Graphs.
* **Statistics → Flow Graph** — Visualized multi-protocol sequence timelines across `ARP`, `DHCP`, `IGMPv3`, `ICMPv6`, and `LLMNR`.

---

## Technical Skills Demonstrated
`Wireshark` • `Deep Packet Inspection` • `TCP/IP Protocol Analysis` • `SMB2 / NTLMSSP Troubleshooting` • `DNS & DHCP Dissection` • `Kali Linux` • `Network Security & Forensics`






# Windows Server 2025 Active Directory (AD DS), DNS & DHCP Deployment

![Server Dashboard](server-dashboard.png)

![DHCP SERVER CLI](dhcp-server-cli.png)

![AD DS USERS & COMPUTERS](ad-ds-users-computers.png)

![Device To Domain](device-to-domain.png)

## Project Overview
Deployed and configured an enterprise **Windows Server 2025** Domain Controller (`DC01`) inside a virtualized **VMware Workstation** lab environment. The project establishes centralized identity management, domain-integrated name resolution, automated IP address provisioning, and domain-joined client authentication for the **`cloudnet.local`** enterprise domain.

---

## Virtual Infrastructure & Architecture
* **Hypervisor Platform:** VMware Workstation (Multi-VM Enterprise Lab: `Windows Server 2025` & `Windows Server 2025 (2)`)
* **Primary Domain Controller:** `DC01.cloudnet.local` (Windows Server 2025)
* **Member Server / Client Node:** `WIN-4I2V17P3V0J.cloudnet.local` (Domain-joined Windows host)
* **Core Server Roles Installed:**
  * Active Directory Domain Services (`AD DS`)
  * Domain Name System (`DNS`)
  * Dynamic Host Configuration Protocol (`DHCP`)
  * File and Storage Services

---

## Network & IPv4 Addressing Configuration

| Parameter | Configuration Value | Purpose |
| :--- | :--- | :--- |
| **Domain Name** | `cloudnet.local` | Enterprise Active Directory Forest & Domain |
| **Domain Controller Hostname** | `DC01.cloudnet.local` | Primary AD DS, DNS, and DHCP Server |
| **DC01 Static IPv4 Address** | `192.168.175.131` | Static Server IP for DNS/AD Consistency |
| **Subnet Mask** | `255.255.255.0` (`/24`) | Local Enterprise LAN Segment (`192.168.175.0/24`) |
| **Default Gateway** | `192.168.175.2` | VMware NAT / Virtual Network Gateway |
| **Preferred DNS Server** | `192.168.175.131` | Active Directory-Integrated DNS (`DC01`) |
| **DHCP Scope Name** | `cloudnet LAN` | Dynamic Client IP Pool (`192.168.175.150` – `.200`) |
| **DHCP Lease Duration** | `8 Days` (`8.00:00:00`) | Standard Enterprise Lease Lifecycle |

---

## Key Implementations & Engineering Highlights


### 1. Active Directory Domain Services (`AD DS`) & Identity Management
* Promoted `DC01` to a Primary Domain Controller hosting the **`cloudnet.local`** forest and domain.
* Configured **Active Directory Users and Computers (ADUC)**, creating and managing organizational user accounts (e.g., `Admin`, `Joe Yeboah`) and verifying default security groups (`Domain Admins`, `Domain Users`, `DHCP Administrators`, `DnsAdmins`).
* Joined a secondary Windows node (`WIN-4I2V17P3V0J`) to the `cloudnet.local` domain, verifying full computer object registration and domain authentication.

### 2. Active Directory-Integrated DNS Configuration
* Deployed DNS alongside AD DS on `DC01` (`192.168.175.131`) to manage forward lookup zones and SRV records required for domain logons and client discovery.
* Configured static loopback/host DNS settings (`192.168.175.131`) on `DC01` to ensure reliable internal name resolution across the domain.

### 3. Enterprise DHCP Server Deployment & Authorization
* Installed and authorized the **DHCP Server** role (`dc01.cloudnet.local`) within Active Directory.
* Created and activated the **`cloudnet LAN` (`192.168.175.0/24`)** IPv4 scope with an active address pool ranging from **`192.168.175.150` to `192.168.175.200`**, reserving `.1`–`.149` for static servers, routers, and infrastructure devices.

---

## Verification & PowerShell Diagnostics

* **Service & Role Health:** Verified green operational status for `AD DS`, `DHCP`, `DNS`, and `File and Storage Services` inside **Server Manager Dashboard**.
* **PowerShell Scope & Service Audits:**
  * Confirmed active service state via `Get-Service dhcpserver` (`Status: Running`).
  * Validated active IPv4 scope boundaries and lease settings via `Get-DhcpServerv4Scope` (`ScopeId: 192.168.175.0`, `State: Active`).
  * Verified primary DNS suffix (`cloudnet.local`) and adapter bindings via `ipconfig /all`.
* **Domain Join Validation:** Confirmed domain membership (`Member of Domain: cloudnet.local`) in **System Properties** on the joined client system.

---

## Technical Skills Demonstrated
`Windows Server 2025` • `Active Directory (AD DS)` • `Enterprise DNS & DHCP` • `PowerShell Administration` • `Domain Join & Identity Management` • `VMware Workstation` • `Windows Systems Administration`
