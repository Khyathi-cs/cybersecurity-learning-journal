Day 9 - Subnetting and Subnet Masks

1. What is Subnetting?

Subnetting is the process of dividing a large network into smaller logical networks called subnets.

It helps organise networks and manage communication between devices.

2. What is a Subnet Mask?

A subnet mask identifies the network portion and host portion of an IP address.

Example:

IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0

- Network portion: 192.168.1
- Host portion: 10

3. IPv4 Structure

An IPv4 address contains 32 bits.

It is divided into four octets, and each octet contains 8 bits.

Example:

192.168.1.10

Total bits = 32.

4. Common Subnet Masks

Subnet Mask| CIDR| Total Addresses
255.0.0.0| /8| 16,777,216
255.255.0.0| /16| 65,536
255.255.255.0| /24| 256
255.255.255.128| /25| 128
255.255.255.192| /26| 64

For ordinary IPv4 subnets, usable host addresses are generally total addresses minus 2.

5. What is CIDR Notation?

CIDR stands for Classless Inter-Domain Routing.

It represents the network prefix using a slash followed by a number.

Example:

192.168.1.10/24

Here, /24 means that 24 bits are used for the network portion.

6. Subnetting Example

Given:

IP Address: 192.168.1.10/24

Network bits = 24

Host bits = 32 - 24 = 8

Total addresses = 2^8 = 256

Usable host addresses = 256 - 2 = 254

- Network Address: 192.168.1.0
- First Usable IP: 192.168.1.1
- Last Usable IP: 192.168.1.254
- Broadcast Address: 192.168.1.255

7. Practical Commands

Check IP Configuration

ipconfig

View Detailed Network Information

ipconfig /all

These commands display the IPv4 address, subnet mask and default gateway.

8. Importance in Cybersecurity

Subnetting is important because it helps organisations divide networks into smaller segments.

Benefits:

- Network segmentation.
- Better access control.
- Attack containment.
- Easier network monitoring.
- Improved network management.

9. What I Learned

- Subnetting divides large networks into smaller networks.
- A subnet mask identifies network and host portions.
- IPv4 addresses contain 32 bits.
- CIDR notation represents the network prefix.
- /24 has 256 total addresses and normally 254 usable host addresses.
- Subnetting helps improve network organisation and security.

Day 9 Status

Completed the ninth networking lesson
