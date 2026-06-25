# Traditional Inter-VLAN Routing using Cisco Packet Tracer

## 📌 Project Overview
This repository contains a Cisco Packet Tracer laboratory demonstrating **Traditional Inter-VLAN Routing**. The goal of this project is to enable communication between devices located in different VLANs (VLAN 10 and VLAN 20) using a router with multiple physical interfaces, where each interface connects to a distinct VLAN access port on the switch.

---

## 🌐 Network Topology
Below is the network diagram designed for this lab:

![Network Topology](topology.png)

### Network Components & Addressing Table:
| Device | Interface | IP Address | Subnet Mask | Default Gateway | VLAN Assignment |
| --- | --- | --- | --- | --- | --- |
| **R1** | Gig0/0/0 | 192.168.100.1 | 255.255.255.0 | N/A | Connected to VLAN 10 |
| **R1** | Gig0/0/1 | 192.168.200.1 | 255.255.255.0 | N/A | Connected to VLAN 20 |
| **PC1** | FastEthernet0 | 192.168.100.10 | 255.255.255.0 | 192.168.100.1 | VLAN 10 (Sales) |
| **PC2** | FastEthernet0 | 192.168.100.11 | 255.255.255.0 | 192.168.100.1 | VLAN 10 (Sales) |
| **PC3** | FastEthernet0 | 192.168.200.10 | 255.255.255.0 | 192.168.200.1 | VLAN 20 (HR) |
| **PC4** | FastEthernet0 | 192.168.200.11 | 255.255.255.0 | 192.168.200.1 | VLAN 20 (HR) |
| **PC5** | FastEthernet0 | 192.168.200.12 | 255.255.255.0 | 192.168.200.1 | VLAN 20 (HR) |

---

## 🛠️ Configuration Details

### 1. Switch Configuration (SW1)
* Created VLAN 10 and VLAN 20.
* Assigned host ports (`Fa0/1` to `Fa0/5`) to their respective VLANs.
* Configured ports `Fa0/6` and `Fa0/7` connected to the router as **Access Ports** inside their corresponding VLANs.

### 2. Router Configuration (R1)
* Configured physical interface `Gig0/0/0` with IP `192.168.100.1` to act as the default gateway for VLAN 10.
* Configured physical interface `Gig0/0/1` with IP `192.168.200.1` to act as the default gateway for VLAN 20.
* Activated both interfaces using the `no shutdown` command.

---

## 🔄 Traffic Flow Analysis (How it Works)
When **PC1** (VLAN 10) pings **PC3** (VLAN 20), the packet undergoes the following routing process:

1. **Local Domain to Gateway:** PC1 realizes the destination IP (`192.168.200.10`) belongs to a different subnet. It forwards the frame to its Default Gateway (`192.168.100.1`).
2. **Switch Forwarding:** The switch receives the frame on port `Fa0/1` (VLAN 10) and forwards it out of port `Fa0/6`, which is the dedicated access port for VLAN 10 connected to the router.
3. **Routing Decision:** **R1** receives the packet on its `Gig0/0/0` physical interface. It inspects its routing table, determines that the network `192.168.200.0/24` is directly connected via `Gig0/0/1`, and routes the packet internally to that interface.
4. **Delivery to Destination:** The packet leaves R1's `Gig0/0/1` interface, enters the switch's `Fa0/7` port (assigned to VLAN 20), and the switch delivers it directly to PC3.

---

## 🔍 Verification & Testing
To verify that Inter-VLAN routing is working successfully:

1. Open the CLI on **PC1** (VLAN 10).
2. Run a ping command to **PC3** (VLAN 20):
   ```bash
   ping 192.168.200.10
The first packet may timeout due to ARP, followed by successful replies, confirming that the router is successfully routing traffic between the two broadcast domains.

🚀 Key Takeaways & Limitations
Port Exhaustion: Traditional Inter-VLAN routing does not scale well in enterprise networks. It consumes one dedicated physical router port and one switch port per VLAN. Adding more VLANs would quickly deplete the router's hardware interfaces.

Access vs. Trunk: In this model, the switch ports connected to the router are configured as regular access ports. This is fundamentally different from Router-on-a-Stick (ROAS), which uses a single trunk port divided into sub-interfaces.

💡 Built with passion as part of my CCNA preparation and journey toward becoming a Network & Cloud DevOps Engineer.# traditional-inter-vlan-routing
Cisco Packet Tracer lab demonstrating Traditional Inter-VLAN Routing using separate physical interfaces on a router.
