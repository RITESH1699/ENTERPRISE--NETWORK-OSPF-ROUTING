# ENTERPRISE--NETWORK-OSPF-ROUTING
Enterprise Network Design & Implementation Using OSPF
<img width="957" height="642" alt="topology ospf" src="https://github.com/user-attachments/assets/d74bc56d-cb24-45a2-ac28-b535ad949fa2" />

Project Overview

Designed and implemented an enterprise network topology using Cisco Packet Tracer. Configured OSPF (Open Shortest Path First) dynamic routing to establish communication between four routers and multiple LAN networks.

Objectives

- Design an enterprise network topology.
- Configure IPv4 addressing and subnetting.
- Implement OSPF dynamic routing.
- Establish OSPF neighbor adjacency.
- Enable communication between multiple LAN networks.
- Perform network connectivity testing and troubleshooting.

Network Topology

- 4 Cisco Routers (2911)
- 4 Cisco Switches (2960)
- 4 End Devices (PCs)
- Serial WAN Connections
- Single Area OSPF (Area 0)

IP Addressing Scheme

Router| LAN Network| Gateway
R1| 192.168.10.0/24| 192.168.10.1
R2| 192.168.20.0/24| 192.168.20.1
R3| 192.168.30.0/24| 192.168.30.1
R4| 192.168.40.0/24| 192.168.40.1

WAN Addressing

Connection| Network
R1 – R2| 10.0.12.0/30
R2 – R3| 10.0.23.0/30
R3 – R4| 10.0.34.0/30
R4 – R1| 10.0.41.0/30

Technologies Used

- Cisco Packet Tracer 9.1
- Cisco IOS CLI
- OSPF Routing Protocol
- IPv4 Addressing
- Subnetting
- Serial WAN Connectivity

OSPF Configuration:
[ROUTER 4 ospf.txt](https://github.com/user-attachments/files/36092076/ROUTER.4.ospf.txt)
[ROUTER 3 ospf.txt](https://github.com/user-attachments/files/36092075/ROUTER.3.ospf.txt)
[ROUTER 2 ospf.txt](https://github.com/user-attachments/files/36092074/ROUTER.2.ospf.txt)
[router 1 ospf.txt](https://github.com/user-attachments/files/36092071/router.1.ospf.txt)


Example configuration:

router ospf 1
router-id 1.1.1.1
network 192.168.10.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.41.0 0.0.0.3 area 0
passive-interface gigabitEthernet 0/0

Verification Commands:

<img width="646" height="782" alt="OSPF_verification" src="https://github.com/user-attachments/assets/2b6840dd-83c8-4bd1-8864-bf6c51b8b21d" />


show ip ospf neighbor
show ip route ospf
show ip protocols


Connectivity testing:

<img width="470" height="625" alt="successfully ping other pcs" src="https://github.com/user-attachments/assets/0a971b8b-1c88-4111-8d7e-cc79ebb0b0d2" />


Key Learnings

- Understanding OSPF dynamic routing.
- Configuring router IDs and OSPF Area 0.
- Understanding wildcard masks.
- Establishing OSPF neighbor relationships.
- Verifying routing tables.
- Troubleshooting network connectivity.

Project Outcome

Successfully designed and configured a four-router enterprise network using OSPF dynamic routing in Cisco Packet Tracer, enabling communication between multiple LAN networks.

Author

B.Tech Computer Science Engineering Graduate

Project Type: Networking / CCNA Practical Project
