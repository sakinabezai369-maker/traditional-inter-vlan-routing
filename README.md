## 🔍 Verification & Testing

To verify that Inter-VLAN Routing is functioning correctly, a connectivity test was performed using **ICMP (Ping)**.

1. Open the **Command Prompt** on **PC1 (VLAN 10)**.
2. Send an ICMP Echo Request to **PC3 (VLAN 20)**.

```bash
ping 192.168.200.10
```

### Expected Result

The first ICMP Echo Request may timeout because the source host must first resolve the MAC address of its default gateway using **ARP (Address Resolution Protocol)**.

Once the ARP process completes, all subsequent ping replies should succeed, confirming successful communication between the two VLANs through the router.

---

## 📊 Practical Evidence

### 🟢 Successful Ping

Include a screenshot showing successful ICMP replies.

Example:

```text
Reply from 192.168.200.10: bytes=32 time<1ms TTL=127
```

---

### 🟢 Packet Tracer Simulation

Include a screenshot captured in **Simulation Mode** showing the ICMP packet traveling through:

* PC1
* SW1
* Router R1
* SW1
* PC3

This visually demonstrates the Layer 2 forwarding and Layer 3 routing process.

---

## 🚀 Key Takeaways

### Port Exhaustion

Traditional Inter-VLAN Routing requires one dedicated physical router interface and one switch access port for every VLAN.

As the number of VLANs grows, router interfaces become exhausted, making this architecture unsuitable for enterprise-scale deployments.

### Access Ports vs. Trunk Ports

Unlike **Router-on-a-Stick (ROAS)**, the switch ports connected to the router are configured as **Access Ports** rather than a single **802.1Q trunk**.

Each physical router interface services only one VLAN.

---

## ⚠️ Design Limitations

This architecture has several engineering limitations:

* Poor scalability
* Increased cabling requirements
* High router interface consumption
* Difficult expansion when additional VLANs are required

Modern enterprise networks typically replace this design with:

* Router-on-a-Stick (ROAS)
* Layer 3 Switches (SVIs)

---

## 📂 Repository Structure

```text
Traditional-InterVLAN-Routing/
│
├── README.md
├── Traditional-InterVLAN-Routing.pkt
├── topology.png
└── screenshots/
    ├── topology.png
    ├── simulation-mode.png
    ├── ping-success.png
    ├── show-vlan-brief.png
    └── show-ip-route.png
```

---

## 👩‍💻 About This Project

This project was developed as part of my CCNA learning journey to strengthen my understanding of VLAN segmentation, Layer 2 switching, and Layer 3 routing.

It serves as a practical reference for understanding Traditional Inter-VLAN Routing before progressing to Router-on-a-Stick (ROAS), Layer 3 Switching, and more advanced enterprise networking technologies.
