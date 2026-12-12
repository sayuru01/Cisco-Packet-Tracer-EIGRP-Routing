# Multi-Branch Dynamic Routing with EIGRP (Cisco Packet Tracer)

This project demonstrates a dual-branch enterprise network connecting a **Branch Office** and a **Main/Server Office** using **EIGRP (Enhanced Interior Gateway Routing Protocol)** in **Cisco Packet Tracer**. It showcases automatic neighbor discovery, rapid route convergence, and seamless inter-branch communication across client devices and servers.

## 🌐 Network Topology
![Network Topology](topology.png)

## 📋 IP Addressing Table

| Segment / Device | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Branch Office Router (2811)** | Fa0/1 | `192.168.1.1` | `255.255.255.0` | N/A |
| **Branch Office Router (2811)** | Fa0/0 | `192.168.12.1` | `255.255.255.0` | N/A |
| **Main/Server Router (2811)** | Fa0/0 | `192.168.12.2` | `255.255.255.0` | N/A |
| **Main/Server Router (2811)** | Fa0/1 | `192.168.2.1` | `255.255.255.0` | N/A |
| **Branch Client Devices (PCs & Laptops)** | NIC | `192.168.1.2` - `.5` | `255.255.255.0` | `192.168.1.1` |
| **Servers & Laptop (LAN 2)** | NIC | `192.168.2.2` - `.4` | `255.255.255.0` | `192.168.2.1` |

## ⚙️ Key Configurations Implemented
* **Router-to-Router Interconnect:** Connected two Cisco 2811 routers using a Copper Cross-Over cable (`192.168.12.0` transit network).
* **LAN Segmentation:** Configured two separate local area networks (`192.168.1.0/24` for end-user workstations/laptops and `192.168.2.0/24` hosting enterprise servers and workstations).
* **EIGRP Dynamic Routing (AS 1):** Enabled `router eigrp 1` on both routers and advertised directly connected networks (`192.168.1.0`, `192.168.2.0`, and `192.168.12.0`) to establish EIGRP neighbor adjacencies and dynamic route exchange.

## 📂 Repository Contents
* `branch-router-config.txt` - Running configuration (`show running-config`) for the Branch Office router.
* `main-router-config.txt` - Running configuration (`show running-config`) for the Main/Server router.
* `topology.png` - Network topology diagram.

## ✅ Verification & Testing
* **`show ip eigrp neighbors`:** Verified active EIGRP neighbor relationships across the `192.168.12.0` link.
* **`show ip route`:** Confirmed dynamic installation of EIGRP routes (`D`) in both routing tables.
* **`ping`:** Validated end-to-end connectivity from Branch Office clients (`192.168.1.x`) to remote servers (`192.168.2.2`).
