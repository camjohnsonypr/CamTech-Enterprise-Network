# CamTech Enterprise Network Infrastructure

## Project Overview

This project simulates a small enterprise network using Cisco Packet Tracer. The objective was to design, configure, secure, and troubleshoot a segmented network supporting multiple departments and centralized network services.

The lab demonstrates practical networking fundamentals relevant to IT support, network administration, and cybersecurity.

## Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Cisco IOS Command-Line Interface
- IPv4 Addressing and Subnetting
- VLANs and 802.1Q Trunking
- Router-on-a-Stick (Inter-VLAN Routing)
- DHCP and DHCP Relay
- DNS
- Extended Access Control Lists (ACLs)

## Network Architecture
![CamTech Enterprise Network Topology](Screenshots/09-Final-Network-Topology.png)

The simulated enterprise consists of two departments, four employee workstations, one router, one managed switch, and a centralized DHCP/DNS server.

| Department | VLAN | Subnet | Default Gateway |
|---|---|---|---|
| Sales | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |

### Infrastructure

| Device | Purpose |
|---|---|
| CamTech-Router | Inter-VLAN routing, DHCP relay, and traffic filtering |
| CamTech-Switch | VLAN segmentation and device connectivity |
| Sales-PC01 | Sales workstation |
| Sales-PC02 | Sales workstation |
| IT-PC01 | IT workstation |
| IT-PC02 | IT workstation |
| DHCP-DNS-Server | Centralized network services |

## Project Implementation

### 1. Network Connectivity

- Built a physical network topology using a Cisco switch and employee workstations.
- Configured static IPv4 addresses and subnet masks.
- Verified connectivity using ICMP ping tests.

### 2. VLAN Segmentation

- Created VLAN 10 for Sales and VLAN 20 for IT.
- Assigned switch access ports to their respective VLANs.
- Verified departmental VLAN assignments and initial network isolation.

### 3. Inter-VLAN Routing

- Configured an 802.1Q trunk between the switch and router.
- Created router subinterfaces for both departmental VLANs.
- Configured departmental default gateways.
- Verified communication between separate subnets.

### 4. Centralized DHCP

Configured a dedicated DHCP server with separate address pools for each department.

| Department | DHCP Address Range |
|---|---|
| Sales | 192.168.10.50 - 192.168.10.99 |
| IT | 192.168.20.50 - 192.168.20.99 |

- Configured DHCP relay using the Cisco IP helper-address command.
- Migrated employee workstations from static to dynamic addressing.
- Verified DHCP settings using ipconfig /all.

### 5. DNS Configuration

Configured centralized DNS services on the server at 192.168.20.100.

| DNS Record | Type | IP Address |
|---|---|---|
| intranet.camtech.com | A | 192.168.20.100 |

Verified hostname resolution using nslookup and ping.

### 6. Network Security

Implemented a named extended ACL to restrict Sales access to the IT subnet while preserving access to the shared server.

| Security Test | Result |
|---|---|
| Sales to IT workstation | Blocked |
| Sales to shared server | Allowed |
| Sales DNS resolution | Successful |

The ACL was applied inbound on the Sales router subinterface.

This demonstrates basic network segmentation and traffic filtering while maintaining access to shared resources.

## Troubleshooting Case Study

### Incident: Incorrect DHCP Configuration

**Issue:** An IT workstation received an unexpected IP address and an invalid default gateway.

**Observed configuration:**

- IPv4 address: 192.168.20.2
- Default gateway: 0.0.0.0

**Investigation:**

Identified overlapping DHCP pools and incorrect settings within the default serverPool.

**Resolution:**

- Corrected the default DHCP pool configuration.
- Eliminated the overlapping pool configuration.
- Requested updated DHCP settings on the affected workstation.

**Verification:**

Confirmed that the workstation received the correct network configuration.

## Troubleshooting and Verification Commands

| Command | Purpose |
|---|---|
| ipconfig /all | Inspect network configuration |
| ping | Test network connectivity |
| nslookup | Verify DNS resolution |
| show vlan brief | Verify VLAN assignments |
| show interfaces trunk | Verify trunk configuration |
| show ip interface brief | Verify router interfaces |
| copy running-config startup-config | Save device configuration |

## Skills Demonstrated

- Network topology design
- IPv4 addressing and subnetting
- VLAN configuration and segmentation
- Cisco IOS configuration
- Inter-VLAN routing
- DHCP and DNS administration
- Network access control
- Network troubleshooting
- Technical documentation

## Project Files

[Download Cisco Packet Tracer Simulation](CamTech-Enterprise-Network.pkt)

## Configuration and Verification Evidence

| Screenshot | Description |
|---|---|
| [01 - LAN Connectivity](Screenshots/01-LAN-Connectivity.png) | Initial network connectivity testing |
| [02 - VLAN Configuration](Screenshots/02-VLAN-Configuration.png) | Departmental VLAN assignments |
| [03 - VLAN Isolation](Screenshots/03-VLAN-Isolation-Test.png) | Initial departmental isolation testing |
| [04 - Trunk Configuration](Screenshots/04-Trunk-Configuration.png) | 802.1Q trunk verification |
| [05 - Inter-VLAN Routing](Screenshots/05-Inter-VLAN-Routing.png) | Communication between departmental networks |
| [06 - DHCP Verification](Screenshots/06-DHCP-Verification.png) | Dynamic IP address assignment |
| [07 - DNS Verification](Screenshots/07-DNS-Verification.png) | Hostname resolution testing |
| [08 - ACL Verification](Screenshots/08-ACL-Verification.png) | Network security and access restrictions |
| [09 - Final Topology](Screenshots/09-Final-Network-Topology.png) | Completed enterprise network |



## Lessons Learned

This project reinforced the relationship between switching, routing, network segmentation, centralized network services, and access control.

It also provided practical experience troubleshooting incorrect DHCP settings and validating network functionality after configuration changes.

## Lab Scope and Limitations

This project was completed in a simulated environment for educational and professional development purposes.

The ACL demonstrates basic stateless traffic filtering rather than a comprehensive production firewall policy. The shared server is located within the IT VLAN for simplicity.

## Author

Cam Johnson

CompTIA Security+ Certified | IT and Cybersecurity Professional Development
