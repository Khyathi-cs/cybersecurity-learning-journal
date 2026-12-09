Day 10 - Common Network Protocols

1. What is a Network Protocol?

A network protocol is a set of rules that devices follow to communicate with each other over a network.

Examples include HTTP, HTTPS, DNS, DHCP, FTP and SSH.

2. Important Network Protocols

HTTP

- Full form: Hypertext Transfer Protocol.
- Used for web communication.
- Default port: TCP 80.
- Not encrypted by itself.

HTTPS

- Full form: Hypertext Transfer Protocol Secure.
- Used for secure web communication.
- Default port: TCP 443.
- Uses TLS encryption.

DNS

- Full form: Domain Name System.
- Converts domain names into IP addresses.
- Default port: 53.
- Uses UDP commonly and TCP when required.

DHCP

- Full form: Dynamic Host Configuration Protocol.
- Automatically provides network configuration to devices.
- Server port: UDP 67.
- Client port: UDP 68.

FTP

- Full form: File Transfer Protocol.
- Used to transfer files between computers and servers.
- Control port: TCP 21.
- Traditional active-mode data port: TCP 20.
- Does not encrypt data by default.

SSH

- Full form: Secure Shell.
- Used for secure remote access.
- Default port: TCP 22.
- Provides encrypted communication.

Telnet

- Used for remote access to computers and network devices.
- Default port: TCP 23.
- Does not encrypt communication.

SMTP

- Full form: Simple Mail Transfer Protocol.
- Used for sending emails.
- Common ports: TCP 25, 465 and 587.

POP3

- Full form: Post Office Protocol Version 3.
- Used to retrieve emails from a mail server.
- Default port: TCP 110.
- Secure port: TCP 995.

IMAP

- Full form: Internet Message Access Protocol.
- Used to access and synchronise emails stored on a mail server.
- Default port: TCP 143.
- Secure port: TCP 993.

RDP

- Full form: Remote Desktop Protocol.
- Used for remote desktop access.
- Default port: TCP/UDP 3389.

3. Common Network Protocols and Ports

Protocol| Port
HTTP| 80
HTTPS| 443
DNS| 53
DHCP| UDP 67, 68
FTP| TCP 20, 21
SSH| TCP 22
Telnet| TCP 23
SMTP| TCP 25
POP3| TCP 110
IMAP| TCP 143
RDP| TCP/UDP 3389

4. How Network Protocols Work Together

When accessing a website:

1. DNS helps find the website's IP address.
2. The browser connects to the web server.
3. HTTPS and TLS protect the communication.
4. The server sends the requested webpage.

5. Importance in Cybersecurity

Network protocols are important in cybersecurity because security analysts monitor network traffic to identify suspicious communication.

Examples:

- DNS monitoring helps identify unusual domain requests.
- SSH monitoring helps detect unexpected remote access.
- HTTP analysis helps identify insecure communication.
- RDP monitoring helps detect suspicious remote desktop access.
- Telnet is insecure because it does not encrypt communication.

6. Practical Commands

Find an IP Address Using DNS

nslookup google.com

Test HTTPS Connectivity

Test-NetConnection google.com -Port 443

Test HTTP Connectivity

Test-NetConnection example.com -Port 80

View Network Connections

netstat -ano

View Detailed Network Connections

netstat -abno

7. What I Learned

- Network protocols are rules used for communication.
- HTTP and HTTPS are used for web communication.
- DNS converts domain names into IP addresses.
- DHCP automatically assigns network configuration.
- FTP transfers files.
- SSH provides secure remote access.
- SMTP sends emails.
- POP3 and IMAP retrieve and access emails.
- Telnet is insecure because it does not encrypt communication.
- Network protocols and ports are important for SOC monitoring.

Day 10 Status

Completed tenth networking lesson. 
