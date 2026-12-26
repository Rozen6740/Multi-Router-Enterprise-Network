# Multi-Router Enterprise Network Implementation

## Project Overview
Designed and implemented a multi-router enterprise network topology using Cisco Packet Tracer. The network consists of three Cisco routers, each named after a different district for identification.

The project demonstrates basic enterprise network configuration, dynamic routing, automated IP address allocation, and secure remote router administration.

## Network Features

- **Three-Router Topology:** Connected three routers to establish communication between multiple networks.
- **DHCP Configuration:** Configured router-based DHCP services to automatically assign IP addresses to connected devices.
- **SSH Remote Access:** Enabled secure remote administration of Cisco routers using SSH.
- **RIPv2 Dynamic Routing:** Configured RIPv2 to exchange routing information between routers.
- **Connectivity Testing:** Verified network communication using ping and Cisco IOS verification commands.

## Technologies Used
- Cisco Packet Tracer
- Cisco IOS
- DHCP
- SSH
- RIPv2
- IPv4 Addressing

## Network Topology
Each router is named after a district to make router identification easier.
<img width="1532" height="622" alt="Network Topology" src="https://github.com/user-attachments/assets/073c0622-9611-4fcb-bd88-5053eef6e2f6" />



## Verification Commands

```cisco
show ip interface brief
show ip route
show ip protocols
show ip dhcp binding
show ip ssh
show running-config
```

## Project File
The Cisco Packet Tracer `.pkt` file is included in this repository.

## Learning Outcomes
- Practical understanding of multi-router networking.
- DHCP configuration and IP address management.
- Secure router administration using SSH.
- Dynamic routing using RIPv2.
- Network troubleshooting and connectivity verification.
