Network Design, Simulation & Security Analysis Lab
A hands-on lab combining enterprise network design using Cisco Packet Tracer & GNS3 with real-world security analysis using Kali Linux, Wireshark, and Nmap.

Overview
This lab was built to simulate real-world network infrastructure and practice offensive/defensive security techniques in a safe, isolated environment. It covers everything from designing multi-router topologies to capturing live traffic and performing network reconnaissance.

Technologies Used
Tool / TechPurposeCisco Packet TracerNetwork topology design & simulationGNS3Advanced network emulationWiresharkPacket capture & traffic analysisNmapNetwork reconnaissance & port scanningKali LinuxPenetration testing environmentTCP/IPCore networking protocols

What Was Built & Tested
1. Network Topology Design

Designed multi-router and multi-switch topologies in Packet Tracer and GNS3
Connected end devices (PCs, servers) across multiple network segments
Simulated both small office and enterprise-scale layouts

2. Network Services Configuration

Configured VLANs to segment traffic between departments
Set up DNS and DHCP servers for automatic IP assignment
Applied static routing and basic dynamic routing (RIP / OSPF)
Configured inter-VLAN routing via Layer 3 switches

3. Troubleshooting

Diagnosed and resolved IP address conflicts
Fixed routing loop issues and misconfigured interfaces
Used ping, traceroute, and show commands for fault isolation

4. Traffic Analysis with Wireshark

Captured live packets on simulated and real network interfaces
Identified protocols (ARP, DNS, HTTP, ICMP, TCP handshakes)
Spotted anomalies and unusual traffic patterns
Analyzed TCP 3-way handshake in packet detail view

5. Network Reconnaissance with Nmap

Performed host discovery on lab subnets
Ran port scans to identify open services
Used service/version detection (-sV) and OS detection (-O)
Practiced stealth scanning techniques in isolated lab environment

6. Vulnerability Assessment with Kali Linux

Used Kali tools in a fully isolated VM environment
Practiced identifying common vulnerabilities on intentionally vulnerable lab machines
No external or unauthorized systems were involved at any stage


Repository Structure
network-security-lab/
├── topologies/
│   ├── office_network.pkt       # Packet Tracer topology file
│   └── enterprise_layout.pkt   # Multi-router enterprise design
├── configs/
│   ├── router1_config.txt       # Sample router configuration
│   ├── switch_vlan_config.txt   # VLAN setup config
│   └── dhcp_config.txt          # DHCP server config
├── notes/
│   └── troubleshooting_log.md  # Common issues & fixes
└── README.md

Security Practices Applied

All scanning and testing performed on isolated lab machines only
Kali Linux used exclusively within a closed virtual environment
No unauthorized access to external systems at any point
Documented ethical boundaries clearly for each exercise

Network Protocols Covered
TCP/IP UDP ARP DNS DHCP ICMP HTTP SSH OSPF RIP VLANs STP

Skills Demonstrated
Network Design Cisco Configuration VLAN Setup Routing Protocols Packet Analysis Nmap Scanning Wireshark Kali Linux Network Troubleshooting Ethical Hacking Fundamentals

Built as part of a Network & Systems Engineering curriculum — combining academic coursework with independent hands-on security research.
