# ENSAM Casablanca — Self-Healing & Segmented Campus Network

> **SLA-Driven Dual-ISP Failover, 6-VLAN Extended ACL Isolation, DHCP Snooping, and 4-Tier QoS (100% Cisco IOSv / IOSvL2 in GNS3)**

[![Platform](https://img.shields.io/badge/Simulation-GNS3%202.2-141a4a?style=flat-square)](https://www.gns3.com/)
[![OS](https://img.shields.io/badge/Cisco-IOSv%2015.9%20%7C%20IOSvL2%2015.2-0b7a5c?style=flat-square)](#)
[![Failover](https://img.shields.io/badge/IP%20SLA-Sub--80ms%20%7C%206s%20Failover-eaa31a?style=flat-square)](#5-dual-isp-failover-dynamic-nat--eem-ip-sla--track--eem)
[![Security](https://img.shields.io/badge/Isolation-6%20VLANs%20%2B%20DHCP%20Snooping-c8431a?style=flat-square)](#3-switching-dhcp-snooping-and-inter-vlan-isolation)

* **Author:** Othmane Benaaouinate — Engineering Student, ENSAM Casablanca (Université Hassan II)
* **Academic Supervisor:** Prof. Ayoub Bahnasse — ENSAM Casablanca
* **Scope:** Complete GNS3 topology, Cisco IOS configurations, architectural rationale, deployment order, and 6-stage live verification suite.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [IP SLA Theory & Timing Design](#1-ip-sla-theory--timing-design)
3. [Topology & Addressing Plan](#2-topology--addressing-plan)
4. [Switching, DHCP Snooping & Inter-VLAN Isolation](#3-switching-dhcp-snooping-and-inter-vlan-isolation)
5. [4-Tier QoS (`LLQ` + `CBWFQ` + `Police`)](#4-4-tier-qos-llq--cbwfq--police)
6. [Dual-ISP Failover, Dynamic NAT & EEM](#5-dual-isp-failover-dynamic-nat--eem-ip-sla--track--eem)
7. [Upstream ISP, Internet, DNS & Web Server Nodes](#6-upstream-isp-internet-dns--web-server-nodes)
8. [Step-by-Step GNS3 Deployment Order](#7-step-by-step-gns3-deployment-order)
9. [Verification Checklist (Tests 1–6)](#8-verification-checklist-tests-16)

---

## Executive Summary

This architecture connects **ENSAM Casablanca** to two independent Internet Service Providers—**`ISP_1`** (Primary) and **`ISP_2`** (Backup)—using a single **Cisco IOSv** edge router (`R-EDGE-ENSAM`) and a **Cisco IOSvL2** core switch (`SW-CORE-ENSAM`):

1. **Dual-ISP IP SLA Failover + Dynamic NAT:** Probes reachability and round-trip latency every **2 s** against an **80 ms** SLA threshold. Fails over after **3 missed/slow probes (`6 s`)** and waits **5 healthy probes (`10 s`)** before failing back to `ISP_1`, while dynamically NATing all campus VLANs out the active ISP.
2. **Zero-SPOF Probe Diversity:** Tracks two independent public targets per ISP (`8.8.8.8` + `9.9.9.9` on `ISP_1`; `1.1.1.1` + `208.67.222.222` on `ISP_2`) using boolean `OR` tracking plus a dedicated external DNS server (`198.51.100.53`).
3. **6 Isolated VLANs (`2 Minimal ACLs`):** Separates all 6 campus groups (`Server`, `Direction`, `CyberSec & Cloud`, `Professors`, `Students`, `Guests`) at Layer 2 and Layer 3 using two concise Extended ACLs (`HTTP 80` and `DHCP 67` only) plus **DHCP Snooping** to block rogue DHCP servers.
4. **4-Tier QoS Enforcement:** Protects critical traffic under congestion: **Tier 1: ENSAM Web Server (`30% LLQ`) > Tier 2: Direction & Professors (`35%`) > Tier 3: CyberSec & Students (`25%`) > Tier 4: Guests (`9%`, policed at `10 Mbps`)**.

### GNS3 Simulation Inventory (100% Cisco)

| Role | Hostname(s) | Image |
| :--- | :--- | :--- |
| **Edge Router** | `R-EDGE-ENSAM` | Cisco IOSv (`15.9(3)M6`) |
| **Core Switch** | `SW-CORE-ENSAM` | Cisco IOSvL2 (`15.2`) |
| **ISP & Internet** | `R-ISP-1`, `R-ISP-2`, `R-INTERNET` | Cisco IOSv (`15.9(3)M6`) |
| **Servers** | `EXT-DNS`, `ENSAM-WEB-SERVER` | Cisco IOSv (`15.9(3)M6`) |
| **Campus Endpoints** | `PC-DIRECTION`, `PC-CYBERSEC`, `PC-PROFS`, `PC-STUDENTS`, `PC-GUESTS` | `VPCS` |

> **Naming Note:** Router hostnames use `R-ISP-1` and `R-ISP-2` with hyphens because GNS3 node names and DNS hostnames disallow underscores, whereas interface descriptions, route-maps, and EEM scripts use `ISP_1` and `ISP_2`.

---

## 1. IP SLA Theory & Timing Design

* **Why Physical Link Checks Fail:** If an upstream fiber cut or severe congestion ("brownout") occurs inside an ISP's core, the edge router interface still remains `up/up`. **IP SLA** sends lightweight `ICMP Echo` probes every `2 s` end-to-end across each ISP to verify both reachability and latency.
* **Timing Math (`2 s` interval, `80 ms` SLA threshold):**
  * **Failover (`3` failures):** `3 × 2 s = 6 s` (`delay down 6`, ~`6–8 s` end-to-end with probe detection).
  * **Recovery (`5` passes):** `5 × 2 s = 10 s` (`delay up 10`) — prevents route flapping on unstable links.
* **Three Cisco IP SLA Design Rules Applied:**
  1. Track **`state`** (not `reachability`) so latency `> 80 ms` (`OverThreshold`) trips the track to `Down`.
  2. Pin probe targets with interface-bound static routes + **`Null0 250`** blackhole fallbacks so `ISP_1` probes never leak over `ISP_2` during an outage.
  3. Trigger **EEM applets** to execute `clear ip nat translation *` on every failover and failback so active client sessions recover without waiting for NAT timers to expire.

---

## 2. Topology & Addressing Plan

### 2.1 Logical & Physical Architecture

```mermaid
flowchart LR
    DNS["EXT-DNS<br/>198.51.100.53/24<br/>(www.ensam.ma -> 10.10.10.10)"]
    INET["R-INTERNET<br/>Lo1: 8.8.8.8 | Lo2: 9.9.9.9<br/>Lo3: 1.1.1.1 | Lo4: 208.67.222.222"]
    ISP1["R-ISP-1 (Primary ISP_1)<br/>200.10.1.0/30 | 200.10.2.0/30"]
    ISP2["R-ISP-2 (Backup ISP_2)<br/>200.20.1.0/30 | 200.20.2.0/30"]
    EDGE["R-EDGE-ENSAM<br/>IP SLA + NAT + ACLs + 4-Tier QoS"]
    SW["SW-CORE-ENSAM<br/>802.1Q Trunk + DHCP Snooping"]

    V10["VLAN 10: ENSAM-WEB-SERVER<br/>10.10.10.10/24 (Tier 1 LLQ)"]
    V20["VLAN 20: PC-DIRECTION<br/>10.10.20.0/24 (Tier 2)"]
    V30["VLAN 30: PC-CYBERSEC<br/>10.10.30.0/24 (Tier 3)"]
    V40["VLAN 40: PC-PROFS<br/>10.10.40.0/24 (Tier 2)"]
    V50["VLAN 50: PC-STUDENTS<br/>10.10.50.0/24 (Tier 3)"]
    V60["VLAN 60: PC-GUESTS<br/>10.10.60.0/24 (Tier 4, 10M Cap)"]

    DNS ---|Gi0/0 - Gi0/2| INET
    INET ---|Gi0/0 - Gi0/1| ISP1
    INET ---|Gi0/1 - Gi0/1| ISP2
    ISP1 ---|Gi0/0 - Gi0/0| EDGE
    ISP2 ---|Gi0/0 - Gi0/1| EDGE
    EDGE ===|Gi0/2 - Gi0/0 Trunk| SW
    SW ---|Gi0/1| V10
    SW ---|Gi0/2| V20
    SW ---|Gi0/3| V30
    SW ---|Gi1/0| V40
    SW ---|Gi1/1| V50
    SW ---|Gi1/2| V60
```

<img width="1732" height="772" alt="image" src="https://github.com/user-attachments/assets/d03a94ad-e9e9-46ba-9189-5ae6acd79eba" />

### 2.2 Physical Cabling Matrix

| Link | Source Device & Port | Destination Device & Port | Subnet / Type |
| :--- | :--- | :--- | :--- |
| **Internet – ISP1** | `R-INTERNET Gi0/0` | `R-ISP-1 Gi0/1` | `200.10.2.0/30` |
| **Internet – ISP2** | `R-INTERNET Gi0/1` | `R-ISP-2 Gi0/1` | `200.20.2.0/30` |
| **Internet – DNS** | `R-INTERNET Gi0/2` | `EXT-DNS Gi0/0` | `198.51.100.0/24` |
| **ISP1 – Edge** | `R-ISP-1 Gi0/0` | `R-EDGE-ENSAM Gi0/0` | `200.10.1.0/30` (`WAN1`) |
| **ISP2 – Edge** | `R-ISP-2 Gi0/0` | `R-EDGE-ENSAM Gi0/1` | `200.20.1.0/30` (`WAN2`) |
| **Edge – Core** | `R-EDGE-ENSAM Gi0/2` | `SW-CORE-ENSAM Gi0/0` | 802.1Q Trunk |
| **Core – Server** | `SW-CORE-ENSAM Gi0/1` | `ENSAM-WEB-SERVER Gi0/0` | VLAN 10 (`10.10.10.0/24`) |
| **Core – PCs** | `SW-CORE-ENSAM Gi0/2, 0/3, 1/0, 1/1, 1/2` | `VPCS Ethernet0` (VLANs `20–60`) | `10.10.20–60.0/24` |

### 2.3 VLAN & 4-Tier QoS Addressing Plan

| VLAN | Department | Subnet | Gateway | DHCP Range | QoS Tier | Access Policy |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| **10** | **ENSAM Server** | `10.10.10.0/24` | `10.10.10.1` | Static (`.10`) | **Tier 1 (30% LLQ)** | Internal HTTP (`80`) replies only |
| **20** | **Direction** | `10.10.20.0/24` | `10.10.20.1` | `.10–.254` | **Tier 2 (35%)** | Internet + Internal Web (`80`) |
| **30** | **CyberSec & Cloud** | `10.10.30.0/24` | `10.10.30.1` | `.10–.254` | **Tier 3 (25%)** | Isolated: Internet + Web (`80`) only |
| **40** | **Professors** | `10.10.40.0/24` | `10.10.40.1` | `.10–.254` | **Tier 2 (35%)** | Internet + Internal Web (`80`) |
| **50** | **Normal Students** | `10.10.50.0/24` | `10.10.50.1` | `.10–.254` | **Tier 3 (25%)** | Isolated: Internet + Web (`80`) only |
| **60** | **Guests** | `10.10.60.0/24` | `10.10.60.1` | `.10–.254` | **Tier 4 (9% + 10M Cap)** | Isolated + rate-capped at `10 Mbps` |

---

## 3. Switching, DHCP Snooping, and Inter-VLAN Isolation

### 3.1 Core Switch Configuration (`SW-CORE-ENSAM` — Cisco IOSvL2)

Slices one switch into 6 Layer 2 VLANs, trunks all VLANs over `Gi0/0` to `R-EDGE-ENSAM`, enables **DHCP Snooping** on user VLANs `20–60` (`Gi0/0` trusted), and disables Option 82 insertion (`no ip dhcp snooping information option`) so the Cisco IOS DHCP server on `R-EDGE-ENSAM` does not drop client requests with `giaddr=0.0.0.0`.

```ios
enable
conf t
hostname SW-CORE-ENSAM
!
vlan 10
 name ENSAM_SERVER
vlan 20
 name DIRECTION
vlan 30
 name CYBERSEC_CLOUD
vlan 40
 name PROFESSORS
vlan 50
 name NORMAL_STUDENTS
vlan 60
 name GUESTS
!
interface GigabitEthernet0/0
 description TRUNK_TO_R_EDGE_ENSAM_GI0_2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60
 ip dhcp snooping trust
 no shutdown
!
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet1/0
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet1/1
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet1/2
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
 no shutdown
!
ip dhcp snooping
ip dhcp snooping vlan 20,30,40,50,60
no ip dhcp snooping information option
end
write memory
```

### 3.2 Edge Router Interfaces & DHCP Pools (`R-EDGE-ENSAM`)

Configures Router-on-a-Stick (`Gi0/2.10`–`Gi0/2.60`) gateways (`10.10.X.1`), marks WAN ports `ip nat outside` and VLAN subinterfaces `ip nat inside`, reserves `.1–.9` per subnet, and assigns external DNS `198.51.100.53`.

```ios
enable
conf t
hostname R-EDGE-ENSAM
ip cef
!
! --- WAN Interfaces ---
interface GigabitEthernet0/0
 description WAN1-ISP_1
 ip address 200.10.1.2 255.255.255.252
 ip nat outside
 no shutdown
!
interface GigabitEthernet0/1
 description WAN2-ISP_2
 ip address 200.20.1.2 255.255.255.252
 ip nat outside
 no shutdown
!
! --- LAN Trunk & VLAN Subinterfaces ---
interface GigabitEthernet0/2
 description LAN-TRUNK-TO-SW-CORE-ENSAM
 no ip address
 no shutdown
!
interface GigabitEthernet0/2.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/2.20
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/2.30
 encapsulation dot1Q 30
 ip address 10.10.30.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/2.40
 encapsulation dot1Q 40
 ip address 10.10.40.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/2.50
 encapsulation dot1Q 50
 ip address 10.10.50.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/2.60
 encapsulation dot1Q 60
 ip address 10.10.60.1 255.255.255.0
 ip nat inside
!
! --- DHCP Pools (Excluded .1-.9 per VLAN; External DNS 198.51.100.53) ---
ip dhcp excluded-address 10.10.20.1 10.10.20.9
ip dhcp excluded-address 10.10.30.1 10.10.30.9
ip dhcp excluded-address 10.10.40.1 10.10.40.9
ip dhcp excluded-address 10.10.50.1 10.10.50.9
ip dhcp excluded-address 10.10.60.1 10.10.60.9
!
ip dhcp pool VLAN20-DIRECTION
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 198.51.100.53
!
ip dhcp pool VLAN30-CYBERSEC
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 198.51.100.53
!
ip dhcp pool VLAN40-PROFS
 network 10.10.40.0 255.255.255.0
 default-router 10.10.40.1
 dns-server 198.51.100.53
!
ip dhcp pool VLAN50-STUDENTS
 network 10.10.50.0 255.255.255.0
 default-router 10.10.50.1
 dns-server 198.51.100.53
!
ip dhcp pool VLAN60-GUESTS
 network 10.10.60.0 255.255.255.0
 default-router 10.10.60.1
 dns-server 198.51.100.53
```

### 3.3 Inter-VLAN Isolation (`2 Minimal Extended ACLs`)

1. **`ACL-ISOLATE` (Inbound on VLANs `20, 30, 40, 50, 60`):**
   * Permits HTTP (`TCP 80`) to `10.10.10.10`, unicast/broadcast DHCP (`UDP 67`), and gateway ICMP (`10.10.x.1`).
   * **Denies all lateral VLAN-to-VLAN traffic (`10.10.0.0/16`)**, then permits public Internet (`any`).
2. **`ACL-SERVER-IN` (Inbound on VLAN `10`):**
   * Allows `ENSAM-WEB-SERVER` (`10.10.10.10`) to send **`HTTP (80)` `established` replies** (`SYN+ACK` / `ACK`) to internal VLANs and ping its gateway (`10.10.10.1`), blocking all server-initiated outbound sessions.

```ios
! 1. Shared Isolation ACL for User/Lab VLANs (20, 30, 40, 50, 60)
ip access-list extended ACL-ISOLATE
 permit tcp any host 10.10.10.10 eq 80
 permit udp any any eq 67
 permit icmp any 10.10.0.1 0.0.255.0
 deny   ip any 10.10.0.0 0.0.255.255
 permit ip any any
!
! 2. Server Isolation ACL for VLAN 10 (Established HTTP 80 Replies Only)
ip access-list extended ACL-SERVER-IN
 permit tcp host 10.10.10.10 eq 80 10.10.0.0 0.0.255.255 established
 permit icmp host 10.10.10.10 host 10.10.10.1
 deny   ip any any
!
! 3. Apply Inbound on All VLAN Subinterfaces
interface GigabitEthernet0/2.10
 ip access-group ACL-SERVER-IN in
interface GigabitEthernet0/2.20
 ip access-group ACL-ISOLATE in
interface GigabitEthernet0/2.30
 ip access-group ACL-ISOLATE in
interface GigabitEthernet0/2.40
 ip access-group ACL-ISOLATE in
interface GigabitEthernet0/2.50
 ip access-group ACL-ISOLATE in
interface GigabitEthernet0/2.60
 ip access-group ACL-ISOLATE in
```

---

## 4. 4-Tier QoS (`LLQ` + `CBWFQ` + `Police`)

All 6 VLANs map into **4 QoS classes** inside `PM-QOS` applied outbound on physical parent interface **`Gi0/2`** (referencing `100 Mbps`, with `1%` reserved for `class-default` per Cisco IOS 15.9 HQF):

* **Tier 1 — ENSAM Server (`VLAN 10`):** `priority percent 30` (Strict LLQ, `30 Mbps`)
* **Tier 2 — Direction & Professors (`VLAN 20 + 40`):** `bandwidth percent 35` (`35 Mbps` guaranteed)
* **Tier 3 — CyberSec & Students (`VLAN 30 + 50`):** `bandwidth percent 25` (`25 Mbps` guaranteed)
* **Tier 4 — Guests (`VLAN 60`):** `bandwidth percent 9` + `police 10000000` (`9 Mbps` guaranteed, hard-capped at `10 Mbps`)

```ios
! 1. Match Each Tier by Destination Subnet
access-list 101 permit ip any 10.10.10.0 0.0.0.255
access-list 102 permit ip any 10.10.20.0 0.0.0.255
access-list 102 permit ip any 10.10.40.0 0.0.0.255
access-list 103 permit ip any 10.10.30.0 0.0.0.255
access-list 103 permit ip any 10.10.50.0 0.0.0.255
access-list 104 permit ip any 10.10.60.0 0.0.0.255
!
class-map match-all CM-SERVER
 match access-group 101
class-map match-all CM-STAFF
 match access-group 102
class-map match-all CM-STUDENTS
 match access-group 103
class-map match-all CM-GUESTS
 match access-group 104
!
! 2. Single Flat 4-Tier Policy
policy-map PM-QOS
 class CM-SERVER
  priority percent 30
 class CM-STAFF
  bandwidth percent 35
 class CM-STUDENTS
  bandwidth percent 25
 class CM-GUESTS
  bandwidth percent 9
  police 10000000 conform-action transmit exceed-action drop
 class class-default
  fair-queue
!
! 3. Apply Directly to LAN Trunk Output (100 Mbps Reference)
interface GigabitEthernet0/2
 bandwidth 100000
 service-policy output PM-QOS
```

> **IOS 15.9 Note:** `bandwidth 100000` sets the percentage calculation reference rather than shaping the `1 Gbps` interface, while `police 10000000` actively drops Guest traffic exceeding `10 Mbps` at any time.

---

## 5. Dual-ISP Failover, Dynamic NAT & EEM (`IP SLA` + `Track` + `EEM`)

```ios
! --- 1. Pin Probe IPs to Each ISP + Null0 250 Anti-Leakage ---
ip route 8.8.8.8 255.255.255.255        GigabitEthernet0/0 200.10.1.1
ip route 8.8.8.8 255.255.255.255        Null0 250
ip route 9.9.9.9 255.255.255.255        GigabitEthernet0/0 200.10.1.1
ip route 9.9.9.9 255.255.255.255        Null0 250
!
ip route 1.1.1.1 255.255.255.255        GigabitEthernet0/1 200.20.1.1
ip route 1.1.1.1 255.255.255.255        Null0 250
ip route 208.67.222.222 255.255.255.255 GigabitEthernet0/1 200.20.1.1
ip route 208.67.222.222 255.255.255.255 Null0 250
!
! --- 2. Four IP SLA Probes (2s Interval, 80ms SLA Threshold, 1000ms Timeout) ---
ip sla 1
 icmp-echo 8.8.8.8 source-ip 200.10.1.2
 threshold 80
 timeout 1000
 frequency 2
ip sla schedule 1 life forever start-time now
!
ip sla 2
 icmp-echo 9.9.9.9 source-ip 200.10.1.2
 threshold 80
 timeout 1000
 frequency 2
ip sla schedule 2 life forever start-time now
!
ip sla 3
 icmp-echo 1.1.1.1 source-ip 200.20.1.2
 threshold 80
 timeout 1000
 frequency 2
ip sla schedule 3 life forever start-time now
!
ip sla 4
 icmp-echo 208.67.222.222 source-ip 200.20.1.2
 threshold 80
 timeout 1000
 frequency 2
ip sla schedule 4 life forever start-time now
!
! --- 3. Object Tracking ("state" catches >80ms OverThreshold; 6s down / 10s up) ---
track 1 ip sla 1 state
track 2 ip sla 2 state
track 3 ip sla 3 state
track 4 ip sla 4 state
!
track 10 list boolean or
 object 1
 object 2
 delay down 6 up 10
!
track 20 list boolean or
 object 3
 object 4
 delay down 6 up 10
!
! --- 4. Default Routes (ISP_1 AD 1, ISP_2 AD 10, Emergency Fallback AD 250) ---
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0 200.10.1.1 track 10
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/1 200.20.1.1 10 track 20
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0 200.10.1.1 250
!
! --- 5. Dynamic PAT (Outbound Internet Access per Active ISP) ---
ip access-list extended ACL-NAT-OUTBOUND
 deny   ip 10.10.0.0 0.0.255.255 10.10.0.0 0.0.255.255
 permit ip 10.10.0.0 0.0.255.255 any
!
route-map RM-NAT-ISP_1 permit 10
 match ip address ACL-NAT-OUTBOUND
 match interface GigabitEthernet0/0
!
route-map RM-NAT-ISP_2 permit 10
 match ip address ACL-NAT-OUTBOUND
 match interface GigabitEthernet0/1
!
ip nat inside source route-map RM-NAT-ISP_1 interface GigabitEthernet0/0 overload
ip nat inside source route-map RM-NAT-ISP_2 interface GigabitEthernet0/1 overload
!
! --- 6. EEM Applets (Flush Stale NAT Translations on ISP_1 <-> ISP_2 Transitions) ---
event manager applet EEM-NAT-ISP_1-DOWN
 event track 10 state down
 action 1.0 syslog msg "FAILOVER: ISP_1 (Track 10) DOWN -> Switching to ISP_2; clearing NAT table"
 action 2.0 cli command "enable"
 action 3.0 cli command "clear ip nat translation *"
!
event manager applet EEM-NAT-ISP_1-UP
 event track 10 state up
 action 1.0 syslog msg "FAILBACK: ISP_1 (Track 10) UP -> Returning from ISP_2 to ISP_1; clearing NAT table"
 action 2.0 cli command "enable"
 action 3.0 cli command "clear ip nat translation *"
end
write memory
```

---

## 6. Upstream ISP, Internet, DNS & Web Server Nodes

```ios
! === R-ISP-1 (ISP_1) ===
enable
conf t
hostname R-ISP-1
ip cef
interface GigabitEthernet0/0
 ip address 200.10.1.1 255.255.255.252
 ip verify unicast source reachable-via rx
 no shutdown
interface GigabitEthernet0/1
 ip address 200.10.2.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 200.10.2.2
end
write memory
```

```ios
! === R-ISP-2 (ISP_2) ===
enable
conf t
hostname R-ISP-2
ip cef
interface GigabitEthernet0/0
 ip address 200.20.1.1 255.255.255.252
 ip verify unicast source reachable-via rx
 no shutdown
interface GigabitEthernet0/1
 ip address 200.20.2.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 200.20.2.2
end
write memory
```

> **Why Strict uRPF (`ip verify unicast source reachable-via rx`)?** Simulates real-world ISP anti-spoofing filtering on customer WAN links—if NAT or anti-leakage routes fail and private `10.10.x.x` packets leak out, the ISP drops them immediately.

```ios
! === R-INTERNET ===
enable
conf t
hostname R-INTERNET
ip cef
interface Loopback1
 ip address 8.8.8.8 255.255.255.255
interface Loopback2
 ip address 9.9.9.9 255.255.255.255
interface Loopback3
 ip address 1.1.1.1 255.255.255.255
interface Loopback4
 ip address 208.67.222.222 255.255.255.255
interface GigabitEthernet0/0
 ip address 200.10.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 200.20.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 198.51.100.1 255.255.255.0
 no shutdown
ip route 200.10.1.0 255.255.255.252 200.10.2.1
ip route 200.20.1.0 255.255.255.252 200.20.2.1
end
write memory
```

```ios
! === EXT-DNS (198.51.100.53) ===
enable
conf t
hostname EXT-DNS
interface GigabitEthernet0/0
 ip address 198.51.100.53 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 198.51.100.1
ip domain lookup
ip dns server
ip host www.ensam.ma 10.10.10.10
end
write memory
```

```ios
! === ENSAM-WEB-SERVER (VLAN 10) ===
enable
conf t
hostname ENSAM-WEB-SERVER
interface GigabitEthernet0/0
 ip address 10.10.10.10 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.10.10.1
username webadmin privilege 15 secret Ensam2026
ip http server
ip http authentication local
end
write memory
```

On each `VPCS` endpoint:

```text
VPCS> ip dhcp
VPCS> show ip
```

---

## 7. Step-by-Step GNS3 Deployment Order

1. **Phase 1 — Place & Wire All 12 Nodes:** Add all 6 `IOSv`, 1 `IOSvL2`, and 5 `VPCS` nodes, enable port labels (`a b c`), and wire using the [Physical Cabling Matrix](#22-physical-cabling-matrix).
2. **Phase 2 — Boot & Configure Upstream Nodes First:** Start `R-INTERNET`, `EXT-DNS`, `R-ISP-1`, and `R-ISP-2` (booting in batches prevents CPU spikes on laptops). Verify `R-ISP-1` and `R-ISP-2` can ping `8.8.8.8`, `1.1.1.1`, and `198.51.100.53`.
3. **Phase 3 — Boot & Configure Campus Core:** Start `ENSAM-WEB-SERVER`, `SW-CORE-ENSAM`, and `R-EDGE-ENSAM`. Apply configs in order (`Server` → `Switch` → `R-EDGE-ENSAM`: Interfaces/DHCP → ACLs → QoS → IP SLA/NAT/EEM). Confirm `show track brief`, `show ip sla statistics`, and `show event manager policy registered`.
4. **Phase 4 — Boot VPCS & Run Tests 1–6:** Start all 5 `VPCS` nodes, run `ip dhcp` + `show ip`, and validate all 6 tests below.

---

## 8. Verification Checklist (Tests 1–6)

| Test | How to Verify | Expected Result |
| :--- | :--- | :--- |
| **1. DHCP & Baseline** | On `R-EDGE-ENSAM`: `show ip dhcp binding`, `show ip sla statistics`, `show track brief` | VLANs `20–60` lease `.10+` with DNS `198.51.100.53`; all 4 probes `OK` (`< 80 ms`); `Track 10` & `20` `Up`; default route via `200.10.1.1`. |
| **2. VLAN Isolation & HTTP** | From `PC-CYBERSEC` (`VLAN 30`):<br>`ping 10.10.20.10`<br>`ping 10.10.10.10`<br>`ping 198.51.100.53`<br>`ping www.ensam.ma -P 6 -p 80` | Lateral VLAN ping (`10.10.20.10`) & Server ICMP (`10.10.10.10`) **Blocked** (`Communication administratively prohibited`); Internet `198.51.100.53` & `www.ensam.ma:80` **Allowed**. |
| **3. Zero-SPOF Test** | On `R-INTERNET`: `shutdown` `Loopback1` (`8.8.8.8`), wait `~8 s`, check `show track brief`, then `no shutdown` | `Track 1` goes `Down`, `Track 2` (`9.9.9.9`) stays `Up` → `Track 10` remains `Up` (**0 failovers**). |
| **4. Core Cut (`~6 s` Failover)** | Start `ping 198.51.100.53 -t` on `PC-STUDENTS`/`PC-CYBERSEC`; on `R-ISP-1`, `shutdown` `Gi0/1`; check `show ip route 0.0.0.0` & `show ip nat translations`; then `no shutdown` | After `~6–8 s`, `Track 10` drops, EEM logs `FAILOVER` and clears NAT, traffic resumes over `ISP_2` (`200.20.1.1` / `200.20.1.2`); restoring `Gi0/1` triggers a `10 s` hold-down before failing back to `ISP_1`. |
| **5. `>80 ms` Brownout (`10 s` Recovery)** | Right-click `R-ISP-1 <-> R-INTERNET` link → `Packet filters` → set **Delay = `50 ms`** (`100 ms` RTT); then reset to `0 ms` | Probes flag `OverThreshold`; router fails over to `ISP_2` in `~6 s`; after resetting delay to `0 ms`, waits **`10 s`** before failing back to `ISP_1` and flushing NAT. |
| **6. 4-Tier QoS** | Send traffic from `PC-DIRECTION`, `PC-STUDENTS`, and `PC-GUESTS`, then run `show policy-map interface Gi0/2` on `R-EDGE-ENSAM` | Counters increment under `CM-SERVER` (`30% LLQ`), `CM-STAFF` (`35%`), `CM-STUDENTS` (`25%`), and `CM-GUESTS` (`9%` + `police 10000000`). |
