# 🌐 Cisco Packet Tracer Networking Labs

**CE313 – Computer Communication and Networks**
Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI)

> A collection of six hands-on Cisco Packet Tracer simulations covering core routing protocols and address translation techniques.

---

## 📁 Lab Overview

| # | Lab | Protocol | Type | File |
|---|-----|----------|------|------|
| 1 | RIP | Routing Information Protocol v2 | Distance-Vector IGP | `RIP.pkt` |
| 2 | OSPF | Open Shortest Path First | Link-State IGP | `OSPF.pkt` |
| 3 | EIGRP | Enhanced Interior Gateway Routing Protocol | Advanced Distance-Vector IGP | `EiGRP.pkt` |
| 4 | BGP | Border Gateway Protocol | Path-Vector EGP | `BGP.pkt` |
| 5 | NAT | Network Address Translation (Static) | Address Translation | `NAT.pkt` |
| 6 | PAT | Port Address Translation (NAT Overload) | Port Translation | `PAT.pkt` |

---

## 🧪 Lab Descriptions

### Lab 1 – RIP (Routing Information Protocol)
- **Topology:** 2 routers, 2 PCs connected via Serial and GigabitEthernet
- **Version:** RIPv2 with `no auto-summary`
- **Key config:** Networks advertised on both routers; VLSM support enabled
- **Verified with:** `show ip route` and ping test between PC0 and PC1

### Lab 2 – OSPF (Open Shortest Path First)
- **Topology:** 3 routers (Router0, Router1, Router2), 2 PCs
- **Process ID:** 1, all interfaces placed in **Area 0**
- **Key config:** Wildcard masks used in `network` statements
- **Verified with:** `show ip ospf database` and end-to-end ping

### Lab 3 – EIGRP (Enhanced IGRP)
- **Topology:** 2 routers connected via Serial (DCE with clock rate), 2 PCs
- **AS Number:** 100
- **Key config:** FastEthernet + Serial interfaces, `no auto-summary`
- **Verified with:** `show ip eigrp neighbors`

### Lab 4 – BGP (Border Gateway Protocol)
- **Topology:** 2 routers in different Autonomous Systems (AS 100, AS 200)
- **Type:** eBGP session over Serial link
- **Key config:** `neighbor` and `network` statements with explicit masks
- **Verified with:** `show ip bgp` — routes visible with correct AS-PATH

### Lab 5 – NAT (Static Network Address Translation)
- **Topology:** 1 PC, 1 Router (inside + outside interfaces), 1 Server
- **Type:** Static NAT — one private IP mapped to one public IP
- **Key config:** `ip nat inside source static 192.168.1.10 200.0.0.100`
- **Verified with:** `show ip nat statistics` and `show ip nat translations`

### Lab 6 – PAT (Port Address Translation / NAT Overload)
- **Topology:** 2 PCs → Switch → Router → Server (inside/outside zones)
- **Type:** PAT using access-list + interface overload
- **Key config:** `ip nat inside source list 1 interface FastEthernet0/1 overload`
- **Verified with:** `show ip nat statistics`, `show access-lists`

---

## ⚙️ Requirements

- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) 7.x or later
- Basic knowledge of CLI navigation on Cisco IOS routers

> **Note:** All router topologies use `GigabitEthernet0/0/0` and `GigabitEthernet0/0/1` interfaces (PT8200 model). Adjust if using older router models with FastEthernet interfaces.

---

## 📊 Protocol Comparison

| Protocol | Type | Metric | Admin Distance | Algorithm | Scope |
|----------|------|--------|----------------|-----------|-------|
| RIP | Distance-Vector | Hop Count | 120 | Bellman-Ford | IGP |
| OSPF | Link-State | Cost (BW) | 110 | Dijkstra SPF | IGP |
| EIGRP | Advanced D-V | BW + Delay | 90 | DUAL | IGP |
| BGP | Path-Vector | AS-PATH/Policy | 20 (eBGP) / 200 (iBGP) | Best-Path | EGP |
| NAT | Addr. Translation | — | — | Static/Dynamic | Edge |
| PAT | Port Translation | — | — | Port Multiplexing | Edge |

---

## 🚀 Getting Started

1. Clone or download this repository
2. Open Cisco Packet Tracer
3. Open the `.pkt` file for the lab you want to explore
4. Review the CLI configurations on each router (`CLI` tab)
5. Test connectivity using the **Command Prompt** on end devices

```bash
# Example ping test from PC0
ping 192.168.2.2
```

---

## 👤 Author

**Muhammad Bin Waseem** — `2023403`
BS Cyber Security (2023–2027), FCSE, GIKI

**Instructor:** Engr. Muhammad Ahmad Nawaz
**Course:** CE313 – Computer Communication and Networks

---

## 📄 License

This project is submitted as academic coursework. Free to use for educational and reference purposes.
