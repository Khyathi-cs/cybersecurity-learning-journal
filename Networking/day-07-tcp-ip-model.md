# Day 7 - TCP/IP Model (4 Layers)

## 1. What is the TCP/IP Model?

TCP/IP stands for Transmission Control Protocol / Internet Protocol.

It is a networking model that explains how devices
communicate with each other over the internet and networks.

It consists of four layers.

## 2. Four Layers of TCP/IP Model

### Layer 4 - Application
Provides network services to applications.
Examples: HTTP, HTTPS, DNS, FTP and SMTP.

### Layer 3 - Transport
Handles communication between applications.
Examples: TCP and UDP.
Important concepts: Port numbers, reliability and data delivery.

### Layer 2 - Internet
Handles logical addressing and routing of packets.
Examples: IPv4, IPv6 and ICMP.

### Layer 1 - Network Access
Handles communication over the local network.
Examples: Ethernet, Wi-Fi and MAC addresses.

## 3. TCP/IP Layer Summary

4 - Application: Network services and protocols
3 - Transport: TCP, UDP and ports
2 - Internet: IP addressing and routing
1 - Network Access: Ethernet, Wi-Fi and MAC addresses

## 4. OSI vs TCP/IP Model

OSI Model has seven layers.
TCP/IP Model has four layers.

OSI Application, Presentation and Session
map to TCP/IP Application.

OSI Transport maps to TCP/IP Transport.

OSI Network maps to TCP/IP Internet.

OSI Data Link and Physical map to
TCP/IP Network Access.

## 5. Importance in Cybersecurity

The TCP/IP model helps understand how devices
communicate over networks.

SOC analysts use this knowledge to investigate
IP addresses, ports, protocols and network traffic.

It also helps identify suspicious connections
and understand network-related security alerts.

## 6. Practical Commands

ipconfig

Purpose: Displays IP configuration.

ping google.com

Purpose: Tests connectivity with a destination.

tracert google.com

Purpose: Displays the route hops towards a destination.

netstat -ano

Purpose: Displays network connections, listening ports
and associated process IDs.

## 7. What I Learned

I learned the four layers of the TCP/IP model
and understood the function of each layer.

I also learned the differences between OSI and TCP/IP
and how their layers are mapped.

I practiced basic networking commands
using Windows Command Prompt.

## Day 7 Status

Completed the seventh networking lesson.
