# Project Overview & Guidelines

> **Note:** This is a CIT project, sanitized version is shared with the instructor's permission.

---

## Capstone Project 1: Dual-Site Enterprise Network Infrastructure & Security Deployment
**Institution:** Canberra Institute of Technology (CIT)

- **Network & Routing Engineering:** Designed and deployed a dual-site enterprise network connecting Sydney HQ and a new Canberra branch across 3 Cisco routers and 3 Cisco switches using multi-mode fiber and Ethernet cabling, implementing contiguous RFC1918 VLSM subnetting (accounting for 25% 5-year growth), static ISP edge routing, dynamic routing over site-to-site IPsec VPN tunnels, EtherChannel link aggregation, and 5-tier 802.1Q VLAN segmentation.
- **Layer 2/3 Security & Identity Access:** Hardened network infrastructure using SSHv2 management with VTY access-class restrictions, switchport port-security, and granular role-based ACLs isolating Restricted, Guest, Staff, and IT Admin VLANs; integrated a Windows Server Domain Controller with NPS RADIUS to enforce IEEE 802.1X port-based authentication and dynamic VLAN assignment.
- **Core Services & Testing Automation:** Provisioned centralized DHCP relay pools, network-wide NTP synchronization, NAT/PAT internet translation, and Windows Server Backup recovery; built a simulated corporate intranet web portal and a custom Python/Bash web-based testing console to automate ping, SSH, and cross-site throughput validation.

---

## Summarised Scenario

Cyberdyne Systems (recently acquired by WoT Incorporated) is expanding from its existing Sydney (SYD) headquarters to establish a new branch office in Canberra (CBR). The objective is to redesign and secure the Sydney infrastructure while deploying a connected Canberra site with full access to corporate IT services.

### Guidelines

<img width="359" height="356" alt="project1_diagram" src="https://github.com/user-attachments/assets/22594fb8-cfe0-4f1b-89da-757bb54549b1" />

* **Prototyping & Delivery:** Validate the topology in GNS3 before configuring physical lab equipment; Cisco Packet Tracer is strictly prohibited.
* **ISP Boundary:** Connect to an instructor-provisioned ISP router using static routes and fixed public IPv4 links (`51.41.77.4/30` for SYD, `209.85.143.68/30` for CBR, and `17.155.127.65/32` loopback); ISP configuration changes require prior approval.
* **Capacity & Scalability:** Design a contiguous RFC 1918 IPv4 addressing scheme accounting for a 25% workforce expansion over five years (scaling from ~650 users, 35–50 servers, and 45 printers in SYD; ~45 users and 5–10 servers in CBR).
* **Operations & Backup:** Maintain regular off-device backups of all router/switch configs and perform a full Windows Server OS backup with verified file recovery.

#### Hardware
* **2× Cisco Routers:** `SYD-GW` and `CBR-GW` (plus 1× preconfigured ISP router).
* **3× Cisco Switches:** `SYD-SW1`, `SYD-SW2`, and `CBR-SW1`.
* **1× Windows Server:** Promoted to Active Directory Domain Controller (DC) with Network Policy Server (NPS/RADIUS) in Sydney (`DC/NPS`).
* **4× Desktop PCs:** Client workstations across Sydney (`WS-SYD`) and Canberra (`WS-CBR`).
* **Cabling:** Multi-Mode Fiber (MMF) for ISP uplinks and Ethernet for LAN/inter-switch connections.

### Requirements
* **Routing & WAN:** Configure static routes to the ISP, a fast-converging dynamic routing protocol over a strongly encrypted Site-to-Site IPsec VPN between SYD and CBR, and NAT/PAT for outbound Internet access.
* **Segmentation & Services:** Implement 5 functional VLANs per site (Infrastructure/Servers, Staff, IT Admin, Executive, Guest) plus a Restricted VLAN and Native VLAN, supported by inter-VLAN routing, centralized DHCP on `CBR-GW`, DNS, and network-wide NTP synchronization.
* **Layer 2 Security & Resilience:** Configure inter-switch link aggregation in Sydney, IEEE 802.1X port-based authentication backed by Windows Server NPS/RADIUS in SYD (defaulting unauthenticated hosts to the Restricted VLAN), and switch port-security on CBR access ports.
* **Layer 3 Security & Hardening:** Enforce role-based ACLs governing inter-VLAN and Internet access, restrict device management to SSHv2 from authorized management hosts with encrypted local credentials, and propose a continuous security monitoring solution.
* **Validation & Benchmarking:** Execute at least 10 documented ACL/connectivity test cases and benchmark bidirectional 1 GB file transfer throughput (in Kbps) between the SYD DC and CBR clients

---

## Folder Structure

| Folder | Name | Description |
| :--- | :--- | :--- |
| **1** | Project Documentation | Network and Project Documentation submitted |
| **2** | Network Device Configs | IOS configs for the devices |
| **3** | Network Topology Diagram | Self-explanatory; using draw.io |
| **4** | Network Test Proofs | Screenshots of the ping and failover tests |
| **5** | Intranet Website Files | A mock HTML locally hosted website for the web server |
| **6** | Custom Ping Test App Prototype | Mock prototype of the Python ping / SSH test app used |
| **7** | Final Presentation | PowerPoint presentation on the final day |
| **8** | Lab Photos | Photos of us working in the lab (no faces) |
