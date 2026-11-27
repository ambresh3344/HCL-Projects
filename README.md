# 🌐 Cisco Packet Tracer — Enterprise Networking Projects

**Author:** Ambresh Kumar (CSE 02)  
**Simulation Tool:** Cisco Packet Tracer  

This repository contains comprehensive project reports, network topologies, Cisco IOS CLI configurations, and verification results for five practical enterprise networking labs.

---

## 📂 Included Projects

### 0. [VLAN Creation, Port Assignment and Inter-VLAN Routing](./Ambresh_Kumar_CSE_02%20projec.pdf)
* **Overview:** Segments a flat enterprise LAN into logical departments using VLANs and enables cross-VLAN communication via a Router-on-a-Stick architecture.
* **Devices Used:** Cisco 2911 Router, Cisco 2960 Switch, 6 PCs.
* **Key Concepts:** IEEE 802.1Q Trunking, Access Ports, Subinterfaces (`G0/0.10`, `G0/0.20`, `G0/0.30`), Static IPv4 Addressing.

### 1. [Project 1: Inter-VLAN Routing with Central DHCP Server and Router DHCP Relay](./Project%201%20-%20Inter-VLAN%20Routing%20with%20Central%20DHCP%20Server%20and%20Relay.pdf)
* **Overview:** Automates IPv4 address allocation across multiple segmented VLANs using a single centralized DHCP server hosted in a dedicated Server VLAN (`VLAN 99`).
* **Devices Used:** Cisco 2911 Router, Cisco 2960 Switch, 1 Server-PT (DHCP), 6 PCs.
* **Key Concepts:** DHCP DORA Process, DHCP Relay Agent (`ip helper-address`), Router-on-a-Stick, Dedicated Server VLAN.

### 2. [Project 2: Inter-VLAN Routing Using a Layer 3 Multilayer Switch (SVI)](./Project%202%20-%20Inter-VLAN%20Routing%20Using%20a%20Layer%203%20Multilayer%20Switch%20SVI.pdf)
* **Overview:** Implements high-speed, hardware-based campus routing without an external physical router by utilizing Switch Virtual Interfaces (SVIs).
* **Devices Used:** Cisco 3560-24PS Multilayer Switch, 2x Cisco 2960 Switches, 6 PCs.
* **Key Concepts:** Layer 3 Switching (`ip routing`), Switch Virtual Interfaces (`Vlan10`, `Vlan20`, `Vlan30`), Hierarchical Campus Design.

### 3. [Project 3: Multi-Switch VLAN Trunking Protocol (VTP) and Spanning Tree Protocol (STP)](./Project%203%20-%20Multi-Switch%20VLAN%20Trunking%20Protocol%20VTP%20and%20Spanning%20Tree%20STP.pdf)
* **Overview:** Automates VLAN database synchronization across multiple switches in a redundant triangle topology while preventing Layer 2 switching loops.
* **Devices Used:** 3x Cisco 2960-24TT Switches (`Core-SW`, `Acc-SW1`, `Acc-SW2`), 6 PCs.
* **Key Concepts:** VTP Server & Client Modes, Per-VLAN Spanning Tree Plus (PVST+), Root Bridge Election, Redundant Link Failover.

### 4. [Project 4: VLAN Traffic Filtering (Extended ACLs) and Switch Port Security](./Project%204%20-%20VLAN%20Traffic%20Filtering%20Extended%20ACLs%20and%20Switch%20Port%20Security.pdf)
* **Overview:** Enforces Layer 2 and Layer 3 defense-in-depth security policies to isolate sensitive Finance endpoints from Guest users while securing physical access ports.
* **Devices Used:** Cisco 2911 Router, Cisco 2960 Switch, 1 HTTP Web Server (DMZ), 4 PCs, 1 Rogue Laptop.
* **Key Concepts:** Extended Named IPv4 ACLs (`GUEST_FILTER`), Switch Port Security (Sticky MAC Learning & Shutdown Violation), DMZ Isolation.

---

## 🛠️ Technologies & Protocols Covered
* **Switching:** VLANs, IEEE 802.1Q Trunking, VTP, PVST+ (STP), Port Security
* **Routing:** Router-on-a-Stick, Layer 3 SVI Routing, Inter-VLAN Routing
* **Services & Security:** Centralized DHCP, IP Helper-Address (DHCP Relay), Extended Access Control Lists (ACLs), DMZ Segmentation
