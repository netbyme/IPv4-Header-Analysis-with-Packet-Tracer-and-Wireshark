IPv4-Header-Analysis-with-Packet-Tracer-and-Wireshark
Overview

This lab demonstrates how the important IPv4 header fields are used during packet delivery.

The lab focuses on:

Source and destination IPv4 addresses
Time to Live, or TTL
Protocol field
Total Length
Internet Header Length, or IHL
DSCP and ECN
Header checksum
Fragmentation and the DF flag
The difference between Layer 2 and Layer 3 addressing
Tools
Cisco Packet Tracer
Wireshark
Windows Command Prompt
Git and GitHub
Repository Structure
Lab-02-IPv4-Header-Analysis/
│
├── README.md
├── packet-tracer/
│   └── ipv4-header-analysis.pkt
│
└── images/
    ├── topology.png
    ├── successful-ping.png
    ├── packet-tracer-pdu-details.png
    ├── wireshark-ipv4-header.png
    ├── wireshark-total-length.png
    ├── traceroute-ttl.png
    └── fragmentation-test.png
Part 1 — Packet Tracer Topology
Topology
PC1 ---- SW1 ---- R1 ---- R2 ---- SW2 ---- PC2
Addressing Table
Device	Interface	IPv4 Address	Subnet Mask	Default Gateway
PC1	FastEthernet0	192.168.10.10	255.255.255.0	192.168.10.1
R1	GigabitEthernet0/0	192.168.10.1	255.255.255.0	N/A
R1	GigabitEthernet0/1	10.0.12.1	255.255.255.252	N/A
R2	GigabitEthernet0/1	10.0.12.2	255.255.255.252	N/A
R2	GigabitEthernet0/0	192.168.20.1	255.255.255.0	N/A
PC2	FastEthernet0	192.168.20.10	255.255.255.0	192.168.20.1
Part 2 — Router Configuration
R1 Configuration
enable
configure terminal

hostname R1

interface gigabitEthernet 0/0
 description LAN_TO_PC1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/1
 description LINK_TO_R2
 ip address 10.0.12.1 255.255.255.252
 no shutdown
 exit

ip route 192.168.20.0 255.255.255.0 10.0.12.2

end
copy running-config startup-config
R2 Configuration
enable
configure terminal

hostname R2

interface gigabitEthernet 0/0
 description LAN_TO_PC2
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/1
 description LINK_TO_R1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
 exit

ip route 192.168.10.0 255.255.255.0 10.0.12.1

end
copy running-config startup-config
Part 3 — Verification

Run these commands on both routers:

show ip interface brief
show ip route
show running-config

Expected routes on R1:

C 192.168.10.0/24 is directly connected
C 10.0.12.0/30 is directly connected
S 192.168.20.0/24 via 10.0.12.2

Expected routes on R2:

C 192.168.20.0/24 is directly connected
C 10.0.12.0/30 is directly connected
S 192.168.10.0/24 via 10.0.12.1

From PC1, test connectivity:

ping 192.168.10.1
ping 10.0.12.2
ping 192.168.20.10

The first ping may fail while ARP resolves the destination MAC address. Later pings should succeed.

Part 4 — Packet Tracer Simulation
Generate an ICMP Packet
Change Packet Tracer from Realtime to Simulation mode.
Open Edit Filters.
Select only:
ARP
ICMP
From PC1, run:
ping 192.168.20.10
Use Capture/Forward to follow the packet.
Open the packet at every device.
Examine:
OSI Model
Inbound PDU Details
Outbound PDU Details
Observations
Source and Destination IP Addresses

The IP addresses should remain:

Source IP:      192.168.10.10
Destination IP: 192.168.20.10

The routers forward the packet using the destination IP address.

Source and Destination MAC Addresses

The Ethernet source and destination MAC addresses change at every routed link.

For example:

PC1 → R1
Source MAC: PC1
Destination MAC: R1 G0/0

R1 → R2
Source MAC: R1 G0/1
Destination MAC: R2 G0/1

R2 → PC2
Source MAC: R2 G0/0
Destination MAC: PC2

The Layer 2 frame is rebuilt at every router.

TTL

Each router decreases the IPv4 TTL value by one.

Original TTL: 128
After R1:     127
After R2:     126

The exact starting value can depend on the operating system or simulator.

Protocol Field

ICMP uses IPv4 protocol number:

Protocol: 1

Other important protocol numbers include:

1  = ICMP
6  = TCP
17 = UDP
89 = OSPF
Header Checksum

The IPv4 header checksum is recalculated by every router because the TTL changes.

Part 5 — Wireshark IPv4 Header Analysis

Packet Tracer demonstrates the packet flow, but Wireshark shows the real IPv4 header in detail.

Start the Capture
Open Wireshark.
Select the active Wi-Fi or Ethernet interface.
Start capturing.
Open Windows Command Prompt.
Run:
ping 8.8.8.8
Stop the capture.
Apply this display filter:
icmp

Select one ICMP Echo Request and expand:

Internet Protocol Version 4
Fields to Examine

Record these values:

IPv4 Field	Expected Observation
Version	4
Header Length	Usually 20 bytes
DSCP	Usually Default Forwarding
ECN	Usually Not ECN-Capable
Total Length	Header plus ICMP message
Identification	Used for fragmentation
Flags	May include the DF flag
Fragment Offset	Usually 0
TTL	Depends on the operating system
Protocol	ICMP, protocol number 1
Header Checksum	Protects the IPv4 header
Source Address	Your computer’s IPv4 address
Destination Address	8.8.8.8

Take a screenshot and save it as:

images/wireshark-ipv4-header.png
Part 6 — Total Length Experiment

On Windows, a normal ping contains:

20-byte IPv4 header
8-byte ICMP header
32-byte ICMP data

Therefore:

IPv4 Total Length = 20 + 8 + 32
IPv4 Total Length = 60 bytes

Run:

ping 8.8.8.8

In Wireshark, verify that the IPv4 Total Length is normally:

60 bytes

Now run a ping with 1000 bytes of data:

ping 8.8.8.8 -l 1000

Expected total length:

20-byte IPv4 header
8-byte ICMP header
1000-byte payload

Total Length = 1028 bytes

Verify this value in Wireshark.

Take a screenshot and save it as:

images/wireshark-total-length.png
Part 7 — TTL and Traceroute

Run:

tracert 8.8.8.8

Traceroute sends packets with increasing TTL values.

First packet:  TTL 1
Second packet: TTL 2
Third packet:  TTL 3

When TTL reaches zero, the router discards the packet and normally sends:

ICMP Time Exceeded

This allows traceroute to discover every router along the path.

Use this Wireshark filter:

icmp

Look for:

Time-to-live exceeded

Take a screenshot and save it as:

images/traceroute-ttl.png
Part 8 — DF Flag and MTU Test

A normal Ethernet MTU is commonly:

1500 bytes

A ping payload of 1472 bytes creates a 1500-byte IPv4 packet:

IPv4 header: 20 bytes
ICMP header: 8 bytes
Payload:     1472 bytes

Total:       1500 bytes

Find your default gateway:

ipconfig

Then test it:

ping -f -l 1472 DEFAULT_GATEWAY_IP

Example:

ping -f -l 1472 192.168.1.1

The -f option sets the IPv4 Do Not Fragment flag.

Now increase the payload:

ping -f -l 1473 DEFAULT_GATEWAY_IP

This creates a packet larger than 1500 bytes:

20 + 8 + 1473 = 1501 bytes

A common result is:

Packet needs to be fragmented but DF set

This demonstrates:

MTU
IPv4 fragmentation
The DF flag
Path MTU Discovery

Take a screenshot and save it as:

images/fragmentation-test.png
Important IPv4 Header Conclusions
Fields That Normally Stay the Same End-to-End
Source IPv4 address
Destination IPv4 address
Protocol value
Original payload

NAT can modify source or destination IP addresses.

Fields That May Change
TTL
Header checksum
DSCP markings in some networks
Fragmentation-related fields
Source or destination IP when NAT is used
Layer 2 Versus Layer 3
MAC addresses:
Change at every routed hop.

IPv4 addresses:
Normally remain the same from source to destination.
Challenge Questions
Why do the source and destination MAC addresses change at every router?
Why do the source and destination IP addresses normally remain unchanged?
Which IPv4 field prevents a packet from circulating forever?
Which protocol number identifies ICMP?
Why does the IPv4 header checksum change at every router?
What is the expected IPv4 Total Length when Windows sends 32 bytes of ICMP data?
What is the expected Total Length when the ICMP data size is 1000 bytes?
What does the DF flag mean?
Why can a 1472-byte ping payload fit inside a 1500-byte Ethernet MTU?
Why might the first ping fail while the following pings succeed?
Answers
Routers remove the received Layer 2 frame and create a new frame for the next link.
Routers use the destination IP address to forward the packet toward its final destination.
TTL.
Protocol number 1.
TTL changes, so the IPv4 header checksum must be recalculated.
60 bytes.
20 + 8 + 32 = 60 bytes
1028 bytes.
20 + 8 + 1000 = 1028 bytes
DF means Do Not Fragment.
The IPv4 and ICMP headers consume 28 bytes.
1500 - 20 - 8 = 1472 bytes
The device may first need to perform ARP resolution.
Skills Demonstrated
IPv4 packet analysis
Cisco router configuration
Static routing
Packet Tracer simulation
Wireshark packet capture
ICMP analysis
TTL troubleshooting
Traceroute analysis
MTU testing
IPv4 fragmentation concepts
Layer 2 and Layer 3 encapsulation
Final Result

The lab successfully demonstrated that:

Routers use destination IPv4 addresses to forward packets.
TTL decreases at every routed hop.
The IPv4 checksum changes when the header changes.
ICMP is identified by protocol number 1.
Total Length includes both the IPv4 header and its payload.
Layer 2 addressing changes at every router.
IPv4 addressing normally remains consistent end-to-end.
The DF flag prevents routers or hosts from fragmenting an IPv4 packet.