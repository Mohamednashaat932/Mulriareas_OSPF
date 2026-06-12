# Multi-Area OSPF Network Topology

A multi-area enterprise network simulation built in Cisco Packet Tracer, implementing OSPF across 5 areas with 7 routers and 4 branch sites.

---

## 🗺️ Topology Overview

| Area | Color | Routers | End Devices |
|------|-------|---------|-------------|
| Area 0 (Backbone) | Yellow | Router1, Router2, Router3 | — |
| Area 1 | Green | Router4 | Laptop3 |
| Area 2 | Blue | Router1 (ABR), Router5 | Laptop0 |
| Area 3 | Brown | Router3 (ABR), Router6 | Laptop1 |
| Area 4 | Pink | Router2 (ABR), Router7 | Laptop2 |

---

## 🔀 Router Roles

| Router | Role | Areas |
|--------|------|-------|
| Router1 | ABR | Area 0 + Area 2 |
| Router2 | ABR | Area 0 + Area 4 |
| Router3 | ABR | Area 0 + Area 3 |
| Router4 | ABR | Area 0 + Area 1 |
| Router5 | Internal Router | Area 2 |
| Router6 | Internal Router | Area 3 |
| Router7 | Internal Router | Area 4 |

---

## 🌐 Area 0 — Backbone (Serial Links)

| Link | Subnet | Router1 IP | Router2/3 IP |
|------|--------|------------|--------------|
| Router1 ↔ Router2 | 11.0.0.0/30 | 11.0.0.1 | 11.0.0.2 |
| Router1 ↔ Router2 | 10.0.0.0/30 | 10.0.0.1 | 10.0.0.2 |
| Router1 ↔ Router3 | 12.0.0.0/30 | 12.0.0.1 | 12.0.0.2 |
| Router2 ↔ Router3 | 13.0.0.0/30 | 13.0.0.1 | 13.0.0.2 |

---

## 🏢 Branch Links & Subnets

### Area 1 (Green)
| Link | Subnet | Description |
|------|--------|-------------|
| Router4 Gig0/0 ↔ Router1 | 192.168.1.0/30 | Area 0 ↔ Area 1 |
| Router4 Fa0/1 ↔ Switch1 | 192.168.2.0/24 | LAN — Laptop3 |

### Area 2 (Blue)
| Link | Subnet | Description |
|------|--------|-------------|
| Router1 Gig0/0 ↔ Router5 | 192.168.3.0/30 | Area 0 ↔ Area 2 |
| Router5 Fa0/1 ↔ Switch0 | 192.168.4.0/24 | LAN — Laptop0 |

### Area 3 (Brown)
| Link | Subnet | Description |
|------|--------|-------------|
| Router3 Gig0/0 ↔ Router6 | 192.168.5.0/30 | Area 0 ↔ Area 3 |
| Router6 Gig0/1 ↔ Switch2 | 192.168.6.0/24 | LAN — Laptop1 |

### Area 4 (Pink)
| Link | Subnet | Description |
|------|--------|-------------|
| Router2 Gig0/0 ↔ Router7 | 192.168.7.0/30 | Area 0 ↔ Area 4 |
| Router7 Gig0/0 ↔ Switch3 | 192.168.8.0/24 | LAN — Laptop2 |

---

## ⚙️ Technologies Used

- **Cisco Packet Tracer** — Network simulation platform
- **Cisco IOS** — Router operating system
- **OSPF Multi-Area** — Dynamic routing protocol across 5 areas
- **Serial WAN Links** — Full mesh between backbone routers
- **Gigabit/FastEthernet** — LAN connectivity

---

## 📋 OSPF Configuration Summary

```
router ospf 1
 router-id X.X.X.X
 network [subnet] [wildcard] area [area-id]
```

- **Area 0** → Backbone — all serial links between Router1, Router2, Router3
- **Area 1** → Router4 LAN (192.168.1.0/30, 192.168.2.0/24)
- **Area 2** → Router5 LAN (192.168.3.0/30, 192.168.4.0/24)
- **Area 3** → Router6 LAN (192.168.5.0/30, 192.168.6.0/24)
- **Area 4** → Router7 LAN (192.168.7.0/30, 192.168.8.0/24)

---

## 🔍 Verification Commands

```
show ip ospf neighbor
show ip ospf database
show ip route ospf
ping [destination-ip]
```

---

## 📁 Repository Structure

```
├── README.md
├── topology.png          # Network topology diagram
└── configs/
    ├── Router1.txt
    ├── Router2.txt
    ├── Router3.txt
    ├── Router4.txt
    ├── Router5.txt
    ├── Router6.txt
    └── Router7.txt
```

---

## 👤 Author

**Muhamed** — Network Engineering Student  
Cisco Packet Tracer | OSPF | Multi-Area Design
