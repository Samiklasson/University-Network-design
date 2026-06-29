# Smart University Campus Network

> Hierarchical, three-tier campus network design built and verified in Cisco Packet Tracer — VLSM addressing, VLAN segmentation, OSPF routing, dual-ISP redundancy, and layered security.

Topology: <img width="1912" height="812" alt="image" src="https://github.com/user-attachments/assets/fecb8285-cca3-4425-aea3-5a57a303ffb0" />


## Overview

This repository contains the design, configuration, and verification artifacts for a **smart university campus network**, modeled as a complete CCP (Cisco Packet Tracer) design problem. The network connects seven academic/administrative zones under a single `172.16.0.0/16` address block, with VLAN-based traffic segmentation, OSPF interior routing, redundant ISP uplinks, and DHCP/security services layered on top.

The project follows a full **design → build → test** cycle: three real misconfigurations were found via CLI evidence during verification and corrected, rather than assuming a clean first pass.

## Project File

| File | Description |
 
|[Project-Report.docx](https://github.com/user-attachments/files/29464990/Project-Report.docx)
 | Technical implementation report (this repo's documentation source) |

## Requirements

Seven departments/zones, each with a projected host count, addressed from a single `172.16.0.0/16` block using VLSM, segmented into VLANs, routed internally with a single IGP, and connected redundantly to two ISPs at the border:

- Hostels — 700 hosts
- Computer Science — 450 hosts
- Software Engineering — 300 hosts
- Artificial Intelligence — 250 hosts
- Data Center — 120 hosts
- Library — 100 hosts
- Administration — 80 hosts
- Additional overlays: VoIP, CCTV, and Guest Wi-Fi as separate VLANs

## Network Topology

Three-tier hierarchical design, as built in Packet Tracer:

![Network Topology](<img width="937" height="359" alt="Screenshot 2026-06-29 172254" src="https://github.com/user-attachments/assets/aecf3964-3a02-493d-b581-86902ec8e3aa" />
)

```
Boarder-R1 (ISP-A)        Boarder-R2 (ISP-B)
        \                       /
                  Core-SW                          (3560-24PS, L3 — inter-VLAN routing, OSPF)
        /              |                  \
 Dist-Academic    Dist-LibAdminDC        Dist-Hostel        (3560-24PS, L3)
   |                   |                      \
   ├─ Acc-CS           ├─ Server-PT            ├─ Acc-Hostel1 → PC16, PC17
   │   (AP-1, PC0,PC1) │   "DHCP-DNS-Server"    └─ Acc-Hostel2 → PC18, PC19
   ├─ Acc-SE           │   (direct off Dist —
   │   (PC2, PC3)      │    no access switch)
   ├─ Acc-AI           ├─ Acc-Library → PC10, PC11
   │   (PC4, PC5)      ├─ Acc-DC      → PC12, PC13
   ├─ Acc-Block4       └─ Acc-Admin   → IP-Phone-1, WiredEndDevice0
   │   (PC6, PC7)              (CCTV stand-in), PC14, PC15
   └─ Acc-Block5
       (PC8, PC9)
```

> All distribution-to-access and core-to-distribution links are 802.1Q trunks; access-switch ports facing end devices are single-VLAN access ports. `docs/topology.png` is the exact Packet Tracer screenshot this diagram is drawn from.

| Role | Device Names | Model |
| --- | --- | --- |
| Border routers | Boarder-R1, Boarder-R2 | Cisco 2911 |
| Core switch | Core-SW | 3560-24PS (L3) |
| Distribution switches | Dist-Academic, Dist-LibAdminDC, Dist-Hostel | 3560-24PS (L3) |
| Access switches | Acc-CS, Acc-SE, Acc-AI, Acc-Block4, Acc-Block5, Acc-Library, Acc-DC, Acc-Admin, Acc-Hostel1, Acc-Hostel2 | 2960-24TT (L2) |
| Server | DHCP-DNS-Server | Server-PT |
| Wireless | AP-1 (Staff-WiFi SSID) | Access Point-PT |
| Endpoints | PC0–PC19, IP-Phone-1, WiredEndDevice0 (CCTV stand-in) | PC-PT / IP Phone / Generic |

## IP Addressing (VLSM)

Subnets sized via `2ⁿ − 2 ≥ required hosts`, allocated largest-to-smallest to avoid fragmentation.

| Zone | Hosts | Mask | Network | Usable Range |
| --- | --- | --- | --- | --- |
| Hostels | 700 | /22 | 172.16.0.0/22 | .0.1 – .3.254 |
| Computer Science | 450 | /23 | 172.16.4.0/23 | .4.1 – .5.254 |
| Software Eng. | 300 | /23 | 172.16.6.0/23 | .6.1 – .7.254 |
| Artificial Intel. | 250 | /24 | 172.16.8.0/24 | .8.1 – .8.254 |
| Data Center | 120 | /25 | 172.16.9.0/25 | .9.1 – .9.126 |
| Library | 100 | /25 | 172.16.9.128/25 | .9.129 – .9.254 |
| Admin | 80 | /25 | 172.16.10.0/25 | .10.1 – .10.126 |

Reserved infrastructure subnets: VoIP (`172.16.13.0/24`), CCTV (`172.16.12.0/24`), Guest Wi-Fi (`172.16.14.0/24`), and point-to-point border links (`172.16.20.0/30`, `.4/30`).

Total core usage: **2,688 / 65,536** addresses — ample headroom for IoT and future growth.

## VLAN Design

| VLAN | Name | Subnet | Gateway (SVI) |
| --- | --- | --- | --- |
| 10 | STUDENTS | 172.16.0.0/22 | 172.16.0.1 |
| 20 | FACULTY | 172.16.4.0/23 | 172.16.4.1 |
| 30 | ADMIN | 172.16.10.0/25 | 172.16.10.1 |
| 40 | VOIP | 172.16.13.0/24 | 172.16.13.1 |
| 50 | SERVERS | 172.16.9.0/25 | 172.16.9.1 |
| 60 | CCTV | 172.16.12.0/24 | 172.16.12.1 |
| 70 | GUESTS | 172.16.14.0/24 | 172.16.14.1 |

Each subnet maps to a single VLAN so broadcast domains align with traffic type rather than physical building, simplifying ACL placement at the core. Access ports are single-VLAN access; inter-switch/router uplinks are 802.1Q trunks.

## Routing

**OSPF** (process 1, single area 0) was selected over RIP (slow convergence, 15-hop limit) for the campus interior — it natively supports VLSM/CIDR and converges quickly:

```
router ospf 1
 network 172.16.0.0   0.0.3.255 area 0
 network 172.16.4.0   0.0.1.255 area 0
 network 172.16.9.0   0.0.0.127 area 0
 network 172.16.9.128 0.0.0.127 area 0
 network 172.16.10.0  0.0.0.127 area 0
 network 172.16.12.0  0.0.0.255 area 0
 network 172.16.13.0  0.0.0.255 area 0
 network 172.16.14.0  0.0.0.255 area 0
exit
```

At the WAN edge, each border router runs two static default routes (AD 10 primary ISP, AD 20 backup) for automatic failover without a dynamic WAN protocol.

## DHCP & Servers

Core-SW hosts one DHCP pool per VLAN, excluding the first ten addresses for gateways/static infrastructure. `DHCP-DNS-Server` holds a static IP (`172.16.9.10/25`) in the Servers VLAN and does not run its own DHCP service, to avoid dual-source conflicts.

## Security Controls

| Threat | Control | Applied At |
| --- | --- | --- |
| ARP spoofing | DHCP snooping + Dynamic ARP Inspection | Core-SW, trusted trunk ports |
| MAC flooding / edge DoS | Port security (max 2 MACs, violation restrict) | Every access-switch end-device port |
| Rogue access points | Dedicated SSID + WPA2-PSK | AP-1, wired to Acc-CS (VLAN 20 Faculty) |
| Guest → internal leakage | Extended ACL 100 denying Guest subnet → 172.16.0.0/16 | Inbound on Vlan70 SVI |

## Issues Found & Fixed During Testing

| Symptom | Root Cause | Fix |
| --- | --- | --- |
| Hostel PCs failed DHCP | PC ports still in default VLAN 1 | Re-applied `switchport access vlan 10` |
| SPANTREE/PVID errors on Core-SW Fa0/5 | Trunk/access mismatch to Dist-Hostel | Matched trunk encapsulation & allowed-VLAN list both ends |
| Boarder-R2 unreachable from campus | Gi0/1 administratively down | `no shutdown` on Gi0/1 |
| VLAN 10 route showed /24 instead of /22 | Incorrect Vlan10 SVI mask | Corrected mask to `255.255.252.0` |

## Verification

- `show vlan brief` — correct VLANs per building (post hostel fix)
- `show ip interface brief` (Core-SW) — all 7 SVIs up/up with planned gateways
- `show ip route` (Core-SW) — all subnets directly connected; OSPF routes present after neighbor formation
- `show ip interface brief` (Boarder-R1/R2) — ISP links up; Core-SW link restored
- `ping <gateway>` from each VLAN — successful after fixes

## Tech Stack

- **Simulation:** Cisco Packet Tracer 9.0.0
- **Routing:** OSPF (interior), static default routes (WAN edge)
- **Switching:** 802.1Q trunking, inter-VLAN routing via SVIs
- **Services:** DHCP, DNS
- **Security:** Port Security, DHCP Snooping, Dynamic ARP Inspection, Extended ACLs

## Author

**M. Sami Ullah Yousaf** — 
Course: CC251 — Computer Networks
