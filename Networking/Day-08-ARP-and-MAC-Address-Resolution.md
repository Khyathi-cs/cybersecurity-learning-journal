Day 8 - ARP and MAC Address Resolution

1. What is ARP?

ARP stands for Address Resolution Protocol.

It is used to find the MAC address associated with an IPv4 address on a local network.

ARP helps devices communicate by mapping IP addresses to MAC addresses.

2. Why Do We Need ARP?

- IP addresses identify devices at the network layer.
- MAC addresses are used for local network communication.
- ARP helps find the MAC address when the IP address is already known.

3. How ARP Works

ARP works in three main steps:

1. ARP Request: A device broadcasts a message asking which device has a particular IP address.
2. ARP Reply: The device with that IP address responds with its MAC address.
3. ARP Cache: The requesting device stores the IP-to-MAC mapping.

4. ARP Table

An ARP table stores IP addresses and their corresponding MAC addresses.

It helps devices reuse previously discovered MAC addresses.

The stored mappings are called the ARP cache.

5. ARP and Default Gateway

When communicating with a device on the same local network, ARP helps discover that device's MAC address.

When communicating with a device outside the local network, ARP is used to discover the MAC address of the default gateway (router), not the remote destination.

6. Practical Commands

Check IP Configuration

ipconfig

View ARP Table

arp -a

Ping Default Gateway

ping <default-gateway-IP>

Check ARP Table Again

arp -a

7. Importance in Cybersecurity

ARP is important in cybersecurity because attackers can misuse it through ARP Spoofing or ARP Poisoning.

ARP Spoofing happens when an attacker sends fake ARP messages to associate an incorrect MAC address with an IP address.

It can allow Man-in-the-Middle attacks.

Prevention

- Use secure network configurations.
- Use HTTPS.
- Monitor unusual IP-to-MAC changes.
- Use Dynamic ARP Inspection (DAI) on supported switches.

8. What I Learned

- ARP stands for Address Resolution Protocol.
- ARP maps IPv4 addresses to MAC addresses.
- ARP Request is broadcast.
- ARP Reply is usually unicast.
- ARP tables store IP-to-MAC mappings.
- "arp -a" displays the ARP table.
- ARP Spoofing is a cybersecurity attack.

Day 8 Status

Completed the eighth networking lesson.
