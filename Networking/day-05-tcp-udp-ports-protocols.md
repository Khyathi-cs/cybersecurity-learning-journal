
# Day 5 - TCP, UDP, Ports and Protocols

## 1. What is a Network Protocol?
A network protocol is a set of rules that
allows devices to communicate and exchange data.

Examples: TCP, UDP, HTTP, HTTPS and DNS.

## 2. What is TCP?
TCP stands for Transmission Control Protocol.

It provides reliable and ordered data delivery.

Features:
- Connection-oriented
- Reliable delivery
- Data arrives in order
- Retransmission of lost data

### TCP Three-Way Handshake
1. SYN - Connection request
2. SYN-ACK - Acknowledgement and response
3. ACK - Final acknowledgement

## 3. What is UDP?
UDP stands for User Datagram Protocol.

It sends data without establishing a TCP-style connection.

Features:
- Connectionless
- Low overhead
- No built-in guarantee of delivery
- Useful for real-time communication

Examples: Online gaming, live media and DNS queries.

## 4. TCP vs UDP

TCP:
- Reliable and ordered delivery
- Connection-oriented
- More communication overhead

UDP:
- No guaranteed delivery or ordering
- Connectionless
- Lower overhead

## 5. What is a Port Number?
A port number identifies a communication endpoint
associated with an application or service.

Port numbers range from 0 to 65535.

## 6. Common Ports

- 20, 21 - FTP
- 22 - SSH
- 25 - SMTP
- 53 - DNS
- 67, 68 - DHCP
- 80 - HTTP
- 443 - HTTPS
- 3389 - RDP

## 7. Practical Commands

Command 1:
netstat -ano

Purpose: Displays network connections and listening ports.

Command 2:
Test-NetConnection google.com -Port 443

Purpose: Tests TCP connectivity to port 443.

## 8. What I Learned
I learned the differences between TCP and UDP,
the purpose of port numbers and common network protocols.

I also practised viewing network connections and
testing TCP connectivity using Windows commands.

## Day 5 Status
Completed the fifth networking lesson and practised
network connection and port inspection commands.
