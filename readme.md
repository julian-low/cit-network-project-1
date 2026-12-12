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

### Guidelines

<img width="359" height="356" alt="project1_diagram" src="https://github.com/user-attachments/assets/22594fb8-cfe0-4f1b-89da-757bb54549b1" />

#### Hardware
Each group will have access to the following hardware to create your prototype topology:
* **3x** Cisco Routers
* **3x** Cisco Switches
* **5x** Workstations
* Cables as required

An additional pre-configured Cisco Router will be provided to simulate your internet services. The configuration of this router can only be changed after seeking permission from the ISP (your teacher) and must be accompanied by an explanation of the change *(keep in mind, most ISPs will not make changes to their network for a single customer)*.

---

### Requirements
* Cable the network according to Cisco design best practice.
* Establish full Layer 3 reachability between all sites.
* Use static routing.
* Configure VLANs and inter-VLAN routing.
* Configure Layer 2 and Layer 3 security.
* Harden all devices.
* Configure site-to-site VPN (using GRE over IPsec).
* Implement 802.1X.
* Configure DHCP and NTP.
* Justify and test all decisions.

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
