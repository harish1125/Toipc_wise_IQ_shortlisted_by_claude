# Networking Interview Questions

222 unique questions (duplicates across source PDFs removed).

---

## 1. Explain the difference between a forward proxy and a reverse proxy.

```text
A forward proxy sits in front of clients, forwarding their requests to the internet and hiding client identity (used
for filtering/anonymity). A reverse proxy sits in front of servers, receiving client requests and routing them to
backend servers — used for load balancing, TLS termination, and caching (e.g., nginx, HAProxy).
```

<sub>Source: 100devopsinterview</sub>

## 2. What is the difference between a load balancer's Layer 4 and Layer 7 operation?

```text
Layer 4 load balancing routes based on IP address and port without inspecting the actual content of the traffic
— fast, protocol-agnostic. Layer 7 load balancing inspects the application-layer content (HTTP headers, URL
paths, cookies) to make smarter routing decisions, at the cost of more processing overhead.
```

<sub>Source: 100devopsinterview</sub>

## 3. How do you troubleshoot a service that's unreachable over the network?

```text
Work through the layers: check if the service process is running (`systemctl status`), check if it's listening on
the expected port (`ss -tulpn`), check local firewall rules, check security group/NACL rules if cloud-hosted,
then test connectivity from the client side with `curl`/`telnet`/`nc`.
```

<sub>Source: 100devopsinterview</sub>

## 4. Explain the concept of a subnet and CIDR notation.

```text
A subnet is a logical subdivision of a network. CIDR notation (e.g., 10.0.0.0/24) specifies the network address
plus a prefix length indicating how many bits are fixed for the network portion — /24 means 256 addresses,
with the remaining 8 bits available for host addresses.
```

<sub>Source: 100devopsinterview</sub>

## 5. What is the difference between an Application Load Balancer and a Network Load Balancer?

```text
ALB operates at L7, routing based on HTTP path/host headers, ideal for microservices and content-based
routing. NLB operates at L4, handling raw TCP/UDP with ultra-low latency and static IPs, ideal for extreme
performance or non-HTTP protocols.
```

<sub>Source: 100devopsinterview</sub>

## 6. What is DNS and how does resolution work at a high level?

```text
DNS translates human-readable domain names into IP addresses. A resolver queries a root server → TLD
server (.com, .in) → authoritative nameserver for the domain, caching results along the way based on TTL to
speed up future lookups.
```

<sub>Source: 100devopsinterview</sub>

## 7. What type of Load Balancers have you used?

```text
• ALB
• NLB
• CLB

   In Kubernetes:
• Ingress Controller
• Service LoadBalancer
```

<sub>Source: 2/DevOps Interview Cheat Sheet; aws/AWS Interview Questions & Answers; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. Bridge

```text
It is also a networking device that connects multiple LANs (local area
  networks) together to form a larger LAN. It reduces the broadcasting
  part, and it store the MAC address of the computer but now this
  device is also obsoleted and replaced by switch.

  What is Protocol?

A network protocol is a set of rules which is set up by people that determine how a
particular data is transmitted between different devices in the same network. e.g.:
HTTP, TCP, IP, FTP, SMTP etc.

IP Address and its Types and Classes:

IP Address: An IP (Internet Protocol) address is a unique number assigned to each
device on a network, allowing them to communicate with each other. Itʼs like a device's
"address" on the internet or local network.

Types of IP Addresses

 1. IPv4:
         32-bit address, written as four numbers separated by dots (e.g.,
            123.89.46.7 ).

Networking for DevOps                                                                    2

This is a 32-bit IP address, means it contains a combo of 32 (1 and 0's). In this
  version of IP address there are 4 groups or Octets (8 bits), and each octet is
  represented by a decimal value in the address. It is easy to remember.

       Commonly used, but limited number of addresses (about 4.3 billion).
2. IPv6:

       128-bit address, written in eight groups of hexadecimal numbers (e.g.,
          2001:0db8:85a3:0000:0000:8a2e:0370:7334 ).

       Provides a vastly larger pool of addresses, designed to replace IPv4 as it runs out.

3. Public IP:
       Used to identify devices on the internet.
       Assigned by ISPs and accessible globally.

4. Private IP:
       Used within private networks (like home or office networks).
       Not accessible from the internet; usually in ranges like 192.168.x.x ,

Networking for DevOps                                                                        3

            10.x.x.x , or 172.16.x.x - 172.31.x.x .

5. Static IP:
       Manually assigned, doesnʼt change.
       Often used for servers and devices that need a consistent address.

6. Dynamic IP:
       Automatically assigned by a DHCP (Dynamic Host Configuration Protocol) server.
       Changes periodically; commonly used for home devices.

IP Address Classes (IPv4 Only)

There is an organization called IANA (Internet Assigned Numbers Authority) who divides
the IP address into different classes. You have to know about binary to decimal conversion
to understand this.

IPv4 addresses are divided into five classes based on the starting number, which
determines their usage in networks.

Class                  Range                      Purpose
A                      1.0.0.0 - 126.0.0.0        Large networks, like big organizations.
B                      128.0.0.0 - 191.255.0.0    Medium-sized networks.

C                      192.0.0.0 - 223.255.255.0  Small networks, like home or business LANs.

                       224.0.0.0 -

D                      239.255.255.255            Reserved for multicasting.

                       240.0.0.0 -

E                      255.255.255.255            Experimental, used for research.

Networking for DevOps                                                                          4

Note:
   Class A addresses in IPv4 officially start from 1.0.0.0 and go up to 126.0.0.0.
     The address 0.0.0.0 is not part of the Class A range and has a special purpose
     in networking.
   0.0.0.0 is a special address, not part of the usable IP address range in Class A.

The 127.0.0.0 to 127.255.255.255 range, especially 127.0.0.1, is reserved for
loopback addresses in IPv4.

What is Loopback?

   Loopback address allows a device to communicate with itself.
   Itʼs often used for testing network software on the local machine.

Networking for DevOps                                                                 5

Key Points:

   127.0.0.1 is commonly known as "localhost."
   Any IP address in the 127.x.x.x range will loop back to the same device.
   Useful for testing networking applications without needing an external network.

IP address - Network ID and Host ID:
There are two parts to an IP address - Network ID and Host ID (Any device which gets
the IP address is called a Host).

   The Network ID portion differs depending on the IP class:
          Class A: 1st octet is the Network ID.
          Class B: 1st and 2nd octets are the Network ID.
          Class C: 1st, 2nd, and 3rd octets are the Network ID.

   Direct Connection: Devices with the same Network ID can connect without a router.
   Router Requirement: Devices with different Network IDs need a router to connect.
We will try to break it with text based structural diagram for a better understanding:

+---------------------+---------------------+-----------------

   | Class C           | 1st, 2nd & 3rd         | 4th Octet

|                      | Example: 192.168.1.1|  (1)

+---------------------+---------------------+-----------------

Device Connection Scenario:

Networking for DevOps                                                                   6

1. Device A IP Address: 17.0.0.1 (Class A)
2. Device B IP Address: 17.0.4.2 (Class A)

     Network ID for Class A: 17 (1st Octet)

Since both devices have the same Network ID (17), they
are in the same network and can connect directly.

Connection Summary:

+-----------------------+---------------------------+---------

| Device A IP          | Device B IP                          | Connec

+-----------------------+---------------------------+---------

| 17.0.0.1             | 17.0.4.2                             | Direct

+-----------------------+---------------------------+---------

| 17.0.0.1             | 192.168.1.5                          | Requir

+-----------------------+---------------------------+---------

Explanation:
- If Device A and Device B are in the same network (same Netwo
- If they are on different networks (different Network IDs), a

   Router Usage:

+-----------------------+---------------------------+---------

| Different Networks | Example:                               | Connec

+-----------------------+---------------------------+---------

| Device A Network ID | 17 (Class A)                       |

| Device B Network ID | 192.168 (Class C)                  |

| Router Needed        | Yes                                  | Requir

+-----------------------+---------------------------+---------

Subnetting:

Divides a network into smaller, more manageable segments.

Example: A network with IP address 192.168.1.0/24 can be divided into subnets like
192.168.1.0/25 and 192.168.1.128/25.

Networking for DevOps                                                               7

Example of Subnetting:

Given network: 192.168.1.0/24
   192.168.1.0/24 is a Class C network.
   /24 indicates a subnet mask of 255.255.255.0, meaning there are 8 bits for
     hosts (32 total bits in IPv4 - 24 bits for the network portion 8 bits for hosts).
   192.168.1.0/24 provides 256 IP addresses (from 192.168.1.0 to 192.168.1.255).

Dividing into Smaller Subnets:

To divide this into two equal subnets, we can use /25 subnet masks, which allocate 7
bits for hosts (32 - 25 7 bits for hosts).
 1. Subnet 1: 192.168.1.0/25

         Range: 192.168.1.0 to 192.168.1.127
         Subnet Mask: 255.255.255.128
         Total IPs: 128 addresses (126 usable for hosts, as the first address is the network

           address and the last is the broadcast address).
 2. Subnet 2: 192.168.1.128/25

         Range: 192.168.1.128 to 192.168.1.255
         Subnet Mask: 255.255.255.128
         Total IPs: 128 addresses (126 usable for hosts).

Summary Table

Subnet                 Range            Subnet Mask  Total IPs  Usable Host IPs

                       192.168.1.0 -

192.168.1.0/25 192.168.1.127            255.255.255.128 128     126

                       192.168.1.128 -

192.168.1.128/25 192.168.1.255          255.255.255.128 128     126

Explanation:

By using a /25 mask instead of /24, we split the network into two subnets with 128
  IP addresses each.

This creates smaller segments within the original network, making it easier to manage
  specific groups of hosts separately.

Networking for DevOps                                                                         8

Benefits of Subnetting:

 1. Improves Network Performance: Reduces broadcast domains, limiting broadcast
     traffic to specific subnets.

 2. Enhances Security: Allows segregation of different departments or functions within
     an organization.

 3. Efficient IP Usage: Prevents wasting IP addresses by only allocating what is
     necessary for each subnet.

CIDR (Classless Inter-Domain Routing):

CIDR (Classless Inter-Domain Routing) is a method for allocating IP addresses
and IP routing that replaces the older classful network system. It was introduced to
improve IP address utilization and simplify routing.

The table below outlines the most common combination of addresses and
netmasks and important details about them.

Prefix                 Netmask          Number of      Relation to  Comment
/32                                     addresses      class        Single host in a
/25                    255.255.255.255  1                           network
/24                    255.255.255.128                 Class C/256
/23                    255.255.255.0    128            Class C/2    0.0.0.0/0 means
/16                    255.255.254.0    256            Class C      entire internet.
/15                                     512            Class C*2    Often used in
/8                                                     Class C*256  public firewall
                       255.255.0.0      65,536         Class B      rules
/0                     255.254.0.0      131,072        Class B*2
                                                       Class B*256
                       255.0.0.0        16,777,216     Class A

                       0.0.0.0          4,294,967,296  Class A*256

Network Models

Networking for DevOps                                                                   9

There are mainly two types of network model -

 1. OSI Reference Model

 2. TCP/IP Model

1. OSI Reference Model:

The OSI (Open Systems Interconnection) Model is a set of rules that explains how
different computer systems communicate over a network. OSI Model was developed by
the International Organization for Standardization (ISO). The OSI Model consists
of 7 layers and each layer has specific functions and responsibilities.

 1. Physical Layer: Handles the physical connection between devices, transmitting raw
     data as bits over cables, radio signals, etc.

 2. Data Link Layer: Manages data transfer between directly connected nodes.
          It handles error detection and flow control. Examples: Ethernet, Wi-Fi.

 3. Network Layer: Manages packet forwarding and routing through the network. Uses
     IP addressing. Example: IP (Internet Protocol).

 4. Transport Layer: Ensures reliable data transfer with error correction and flow
     control. Examples: TCP, UDP.

 5. Session Layer: Establishes, maintains, and manages communication sessions
     between applications.

 6. Presentation Layer: Translates data formats to ensure compatibility between
     systems. Handles encryption and compression. Example: SSL/TLS.

 7. Application Layer: Interfaces directly with the user and provides network services
     like HTTP, FTP, SMTP.

Hereʼs a
text-based structural diagram that shows the flow through the OSI model from
Person X to Person Y:

Networking for DevOps                                                                   10

Networking for DevOps  11

Networking for DevOps  12

The infographic below summarizes the seven layers of the OSI reference
model.

Networking for DevOps                                                   13

Networking for DevOps  14

Below is the list of protocols in each layer of the OSI model along with their por
...
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 9. Physical Layer (Layer 1)

```text
Ethernet (Physical signaling): Specifies electrical signals, cabling, etc.
   USB: Used to physically connect devices.

Summary with Ports

   Application Layer (Layer 7) contains the most recognizable protocols with specific
     port numbers for communication (e.g., HTTP - Port 80, HTTPS - Port 443,
     SMTP - Port 25).

   Layers 2 to 6 typically deal with specific network management functions and do not
     use port numbers as these layers are responsible for connections and managing data
     formats.

Port numbers are used primarily in the Application and Transport Layers to ensure
data is delivered to the correct services and applications running on a computer.

2. TCP/IP Model:

The
TCP/IP model, also known as the Internet Protocol Suite, is a simplified version of
the OSI model with only 4 layers instead of 7.
This model is a real model which actually works in real. This model consists of 4 layers.

 1. Application Layer = (Application Layer + Presentation Layer + Session Layer) of OSI
     model

 2. Transport Layer
 3. Network Layer
 4. Network Interface Layer = (Data Link Layer + Physical Layer) of OSI

Networking for DevOps                                                                      16

model (remaining all are same like OSI model discussed above.)

Networking for DevOps                                           17

Ports and Protocols:

 1. HTTP (Hypertext Transfer Protocol):

It is a client server stateless (means it never stores any data of client) protocol, and it
tells us how it requests any data from the server and also tells us how the server will
send the data back to the client.

     - When a client makes a request - HTTP request

     - When server sends response to client - HTTP response -- Some HTTP methods used
     to make any request

Status codes are issued by a server in response to a client's request made to the server.
There are 4 categories of HTTP responses:
 1. 200s: Successful responses
 2. 300s: Redirects
 3. 400s: Client errors
 4. 500s: Server errors
Take a look at some of the most common response codes:

Code                   What Itʼs Telling   What it Means
                       OK                  Request succeeded.
302, 307
                       Found, Temporary    The URI of the requested resource has been changed
                       Redirect            temporarily.

301, 308               Moved               The URI of the requested resource has been changed
400                    Permanently,        permanently.
                       Permanent Redirect

                                           The server canʼt understand the request being sent.

                       Bad Request

Networking for DevOps                                                                           18

401                    Unauthorized     The client must authenticate itself before sending the

                                        request.

403                    Forbidden        The client does not have enough permission to access

                                        the content.

404                    Not Found        The server canʼt find the requested resource.

                                        The response was sent to an idle connection, and the

408                    Request Timeout  server wants to terminate it.

                       Internal Server  The server does not know how to handle a request.

500                    Error

                                        The server you are trying to access is a gateway or a

                                        reverse proxy (it sits between the client and an actual

502                    Bad Gateway      server that serves the page). You get this error when

                                        the gateway gets an incorrect response from a source

                                        server.

                       Service          The server canʼt process the request. This usually

503                    Unavailable      happens when a server is down or overloaded.

                                        Similar to 502, the gateway canʼt get a response in

504                    Gateway timeout  time.

Find the complete list of status codes with detailed explanations by Mr.
Abhishek Veeramalla (Thank you!):

iam-veeramalla/http-status-codes: Repo to demonstrate HTTP status codes

I have said that HTTP is a stateless protocol, means it never store any data of

client in server. Then suppose when you will search for the second time amazon.com then
it should be logged out from the server, and you have to log in again for second time
visit, but you don't. In second time, it's automatically logged in, and you can see all of

your saved carts •••••• and all data. So how it is possible?? Here, cookies come into the

picture.

Networking for DevOps                                                                            19

  Cookies is a unique string stored as a file in your browser and when
  you search for the second time the website you visited previously,
  cookies which saved in your browser will send the details through
  HTTP to the server and server will check it and automatically logged
  you in.

 2. SMTP/POP (Simple Mail Transfer Protocol and Post Office Protocol):
SMTP is used in sending and receiving any email from senders SMTP server to
Receiver's SMTP server
POP is used to download any email from POP server

 3. FTP (File Transfer Protocol):
FTP is used to download, upload and transfer files from one host to another host.
 4. Secure shell (SSH):
Similar to Telnet. Itʼs used by system administrators to securely access to access a
computer over an insecure network.
 5. TCP (Transmission Control Protocol):

           Reliable and connection-oriented protocol.
         Ensures data is delivered successfully with acknowledgements and

           retransmission if needed.
         Used for applications where data integrity is crucial.
         Example: HTTP (port 80), SQL (port 1433).
     TCP and the Three-Way Handshake:

Networking for DevOps                                                                 20

Before transmitting packets, TCP must ensure that a stable connection has been
set up between the sender and the recipient. This is where the three- way
handshake (or SYN-SYN-ACK) comes in.

 6. UDP (User Datagram Protocol):
         Unreliable and connectionless protocol.
         No acknowledgements, no retransmission; faster but no guarantee of delivery.
         Used for applications needing speed over reliability.
         Example: Video Streaming or DNS queries.

Find the link below for Common Ports and Protocols Cheat Sheet (Thanks to
Stationx):
Common Ports Cheat Sheet: The Ultimate List

Routing:

So how do we get a packet of information from a host on one network to a host in
another? In one word: Routing.
We use tables to help us determine the routes we want to take. This screenshot
demonstrates a typical route table in AWS:

Networking for DevOps                                                                  21

When making a routing decision, more narrow rules are evaluated first:

   If a packet destination is in a range of 10.21.0.0/16 – it will remain in a local network
     (your neighborhood).

   If a packet destination is in a range of 10.0.0.0/8 – it will be sent to the transit gateway
     (TGW) interface (your state highways).

   If a packet destination does not fall in any of these ranges, the widest one is evaluated
     which is 0.0.0.0/0 which means it is internet traffic. And the packet will be redirected
     to the Network Address Translation (NAT) interface.

DNS (Domain Name System):

DNS (Domain Name System) translates human-readable domain names (e.g.,
Root DNS Server stores all the Top-level domain e.g : - .com, .in, .org, .io etc.
DNS works like the phonebook of the internet, allowing humans to use readable names
while machines use numerical addresses.

How DNS Works

     to know the IP address of that server.

   The DNS process involves looking up the domain name and finding the corresponding
     IP address through multiple DNS servers.

Example: Visiting a Website

 1. User Request:

 2. DNS Query:

Networking for DevOps                                                                            22

         Your browser sends a request to a DNS server to get the IP address of

 3. DNS Resolution:

         The DNS server checks if it has the IP address cached. If not, it contacts other
           DNS servers (root, TLD, and authoritative servers) to find the IP address.

 4. IP Address Found:

         Once the IP address (e.g., 93.184.216.34) is found, the DNS server sends it back
           to your browser.

 5. Connecting to the Website:

         The browser uses this IP address to connect to the web server, and the website
           loads on your screen.

Domains, Zones, and Delegation:

 1. Domains: Domains are like branches in a tree-like structure of the internet. The
     root domain is the highest level, followed by top-level domains (TLDs) like .com
     , .org , etc. Subdomains (e.g., example.com ) branch off from TLDs.

 2. Zones: A zone is a portion of the domain that is managed by a specific
     organization. For instance, .com is a zone controlled by Verisign. ICANN manages
     the root zone at the top of the DNS tree, while different organizations manage
     subdomains.

 3. Delegation: Delegation allows one organization to hand over control of part of
     its domain to another organization. This is done using Nameserver (NS) records.

         For example, ICANN controls the root domain and delegates .com to Verisign.

         Verisign can then delegate control over example.com to "Example Ltd" by adding an
           NS record those points to their nameserver.

The NS records direct traffic to the appropriate nameserver that manages a domain,
allowing different parts of the DNS tree to be managed independently by different
organizations.

Networking for DevOps                                                                       23

DNS record types:

DNS records, also known as zone files, provide information about a domain. This includes
the IP address that is associated with this domain and how to handle queries for it. Each
DNS record has a time-to-live setting (TTL) which indicates how often a DNS server will
refresh it.

Below are the most commonly used types of DNS records and their meaning:

Type                   Name                 Description
A                      Host address
                                            The most basic and the most commonly used DNS
                                            record. It translates human-friendly domain names
                                            into computer-friendly IP addresses.

AAAA                   IPv6 host address    Same as A but for IPv6 (a host address that can have
CNAME                  Canonical name for   more than one IP address).
                       an alias
ALIAS                                       Maps a name to another name. It should only be used
MX                     Auto resolved alias  when there are no other records on that name.
NS                     Mail eXchange
                       Name Server          Maps a name to another name but can coexist with
                                            other records on that name.

                                            Specifies the e-mail server(s) responsible for a domain
                                            name.

                                            Identifies the DNS servers responsible for a zone.
                                            One NS record for each DNS server in a zone.

TXT                    Descriptive Text     Holds general information about a domain name such

                                            as who is hosting it, contact person, phone

Networking for DevOps
...
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 10. LAN (Local Area Network) - interconnects computer within a limited area, such as

```text
residences, schools. e.g.: Wi-Fi, Ethernet
 2. MAN (Metropolitan area network) - used in metropolitan area (cities).
 3. WAN (Wide Area Network) - extends LAN over a large geographic area.

     e.g:- optical fiber cable
 4. SONET (Synchronous Optical Network) - used in submarine.

Network Components:

1. Switch:

 It is a device which connects two or more computers.
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 11. NIC

```text
It is known as Network Interface Card which is used to connect
your computer with the internet. It is wireless card preinstalled
on motherboard now-a-days. It has a MAC (Media Access Control)
address.
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 12. Modem

```text
Networking for DevOps                                                                 1

 It is also a device used for modulation and Demodulation.
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 13. Hub

```text
It is just a power extension dummy device that just broadcast the
signals to its connected computers.
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 14. Router

```text
It is a device which is actually used to connect one network with
another.
```

<sub>Source: 2/DevOps Networking Interview Q&A</sub>

## 15. Basics of Networking

```text
IP Addressing

What is an IP Address? A unique identifier for devices on the internet or local
network, following Internet Protocol rules for data transmission.

▸ IPv4 vs IPv6: IPv4 uses 32-bit addresses (~4.3 billion addresses), while IPv6
   uses 128-bit addresses (vastly larger space)

▸ Public vs Private IP: Public IPs are globally unique and internet-routable;
   private IPs are for local networks only

▸ Subnetting & CIDR: Divides networks into smaller segments; CIDR notation
   (e.g., /24 ) indicates network size

MAC Addressing

  ▸ MAC Address: A 48-bit unique identifier for network interface cards (e.g.,
       00:1A:2B:3C:4D:5E ) operating at the data link layer

  ▸ MAC vs IP: MAC addresses handle local network communication within the
      same segment, while IP addresses enable routing across different networks
      globally

DNS (Domain Name System)

How DNS Works: Translates human-readable domain names (e.g.,

    ▸ A Record: Maps domain to IPv4 address     Printed using PDFCrowd HTML to PDF
    ▸ AAAA Record: Maps domain to IPv6 address

Explore our developer-friendly HTML to PDF API

     ▸ CNAME Record: Creates an alias pointing one domain to another
     ▸ MX Record: Specifies mail servers for email delivery
     ▸ DNS Resolution: The process of converting domain names into IP addresses

         through DNS server queries
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 16. Protocols

```text
TCP vs UDP

     ▸ TCP (Connection-oriented): Reliable delivery with error checking, used for
         web pages and file transfers

     ▸ UDP (Connectionless): Faster but less reliable, ideal for video streaming and
         gaming

     ▸ Three-way Handshake: TCP establishes connections via SYN → SYN-ACK →
         ACK sequence

Explore our developer-friendly HTML to PDF API  Printed using PDFCrowd HTML to PDF

HTTP/HTTPS

  ▸ HTTP: Transfers web data without encryption
  ▸ HTTPS: Secures data transfer using SSL/TLS encryption
  ▸ SSL/TLS: Encryption protocols that protect data from interception

File Transfer & Remote Access

  ▸ FTP: File Transfer Protocol (unencrypted)
  ▸ SFTP: Secure File Transfer Protocol over SSH
  ▸ SSH: Secure Shell for encrypted remote system access

Email Protocols

  ▸ SMTP: Simple Mail Transfer Protocol for sending emails
  ▸ POP3: Downloads emails to local device
  ▸ IMAP: Allows multi-device email access with server synchronization
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 17. Networking Devices

```text
Router vs Switch vs Hub

  ▸ Router: Routes data between different networks
  ▸ Switch: Connects devices within the same network using MAC addresses
  ▸ Hub: Broadcasts data to all connected devices (less efficient)

Firewalls

  ▸ Purpose: Filter network traffic to protect against threats
  ▸ Stateful: Tracks connection states for intelligent filtering
  ▸ Stateless: Examines each packet independently

Load Balancers

▸ Purpose: Distributes traffic across multiple servers to prevent overload

▸ Round-robin: Sequential distribution

Explore our developer-friendly HTML to PDF API  Printed using PDFCrowd HTML to PDF

  ▸ Least connections: Directs to least busy server

Other Devices

  ▸ Gateway: Connects different networks and translates protocols
  ▸ Proxy Server: Intermediary between clients and servers
  ▸ NAT: Allows multiple local devices to share one public IP
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 18. Advanced Concepts

```text
CDN (Content Delivery Network)

Explore our developer-friendly HTML to PDF API  Printed using PDFCrowd HTML to PDF

  ▸ How it Works: Caches content on global servers, delivering from closest
      location

  ▸ Benefits: Reduces latency and improves load times

BGP (Border Gateway Protocol)

  ▸ Purpose: Routes data between autonomous systems on the internet
  ▸ Role: Determines optimal paths for internet data routing

NAT Types

  ▸ SNAT: Source Network Address Translation
  ▸ DNAT: Destination Network Address Translation
  ▸ PAT: Port Address Translation

Cloud Networking

  ▸ VPC: Virtual Private Cloud - isolated network environment
  ▸ Subnets: Subdivisions within a VPC
  ▸ Route Tables: Control traffic flow between subnets
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 19. Network Models

```text
OSI Model (Open System Interconnection)

   ▸ 7 Layers: Physical (hardware) → Data Link (MAC, switches) → Network (IP
       routing) → Transport (TCP/UDP) → Session (connection management) →
       Presentation (data translation) → Application (user applications)

   ▸ Layer Functions: Each layer performs specific tasks like error detection,
       routing, and data formatting

   ▸ Protocol Examples: Ethernet (Data Link), IP (Network), TCP/UDP (Transport),
       HTTP/FTP (Application)

TCP/IP Model

   ▸ 4 Layers: Network Interface (physical) → Internet (IP addressing) → Transport
       (TCP/UDP) → Application (protocols)

   ▸ Comparison: TCP/IP is a more practical, simplified version of the OSI model
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 20. Network Security

```text
VPN (Virtual Private Network)

   ▸ How it Works: Encrypts data for secure remote network access
   ▸ Site-to-Site: Connects entire networks
   ▸ Remote Access: Connects individual users to networks

IDS/IPS

   ▸ IDS: Intrusion Detection System monitors and alerts on suspicious activity
   ▸ IPS: Intrusion Prevention System actively blocks detected threats

Encryption

   ▸ Symmetric: Same key for encryption/decryption (e.g., AES)
   ▸ Asymmetric: Public/private key pair (e.g., RSA)

DDoS Protection

   ▸ Attack Method: Overwhelms servers with traffic causing service denial
   ▸ Protection: Rate limiting, traffic filtering, and CDN absorption
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 21. Practical Tools

```text
Diagnostic Tools

  ▸ Ping: Tests connectivity with ICMP echo requests
  ▸ Traceroute: Maps network path and identifies each hop
  ▸ Wireshark: Captures and analyzes network packets for troubleshooting

Command-Line Tools

  ▸ Netcat (nc): Creates connections, sends/receives data, troubleshoots networks
  ▸ Curl/Wget: Makes HTTP requests, tests APIs, downloads files

                         •••••• Download as PDF     Printed using PDFCrowd HTML to PDF
```

<sub>Source: 2/DevOps Networking notes Handbook</sub>

## 22. What is AWS Network Firewall?

```text
Network Firewall is a managed, stateful network firewall for VPC traffic inspection.
 It provides: stateful deep packet inspection (Layer 7), domain list filtering (block access
 to malicious domains), intrusion detection and prevention (Suricata-compatible rules),
 and TLS inspection. Deploy in a dedicated inspection VPC — route traffic through the
 firewall using Gateway Load Balancer or centralized architecture. Use cases: east-west
 traffic inspection between VPCs, egress filtering (prevent data exfiltration), compliance
 requirements for network-level controls. Pairs with WAF (Layer 7 HTTP), Shield (DDoS),
 and GuardDuty for layered defense.
```

<sub>Source: 300 aws questions</sub>

## 23. What is the purpose of a load balancer in a microservices

```text
architecture?

Answer: A load balancer distributes incoming network traffic across multiple
backend services or instances, ensuring high availability and reliability by
preventing any single instance from becoming a bottleneck. It improves
performance, scalability, and fault tolerance in a microservices architecture.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 24. What is the role of a reverse proxy in a microservices

```text
architecture?

Answer: A reverse proxy sits between clients and backend services,
forwarding client requests to the appropriate service. It provides benefits such
as load balancing, caching, SSL termination, and request routing. Examples
include Nginx, HAProxy, and Traefik.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 25. How would you explain the difference between a Load Balancer health check failing due to the app vs. due to networking, when debugging live?

```text
If the app-level health check endpoint returns a non-200 or times out but you can SSH
into the instance and the app is running, it's likely an app/dependency issue; if you can't
even reach the instance on the health check port from the LB's subnet, it's a security
group/NACL/routing issue.
```

<sub>Source: 50 real time production</sub>

## 26. You discover a production server has been running with SSH open to 0.0.0.0/0 on port 22. What's your response?

```text
Immediately restrict the security group to known IP ranges or a bastion host/VPN,
review auth logs for unauthorized access attempts, rotate any credentials that may have
been exposed, and add automated compliance scanning (AWS Config rules) to catch
this going forward.
```

<sub>Source: 50 real time production</sub>

## 27. Users report the app is unreachable, but the server shows the process is running. How do you troubleshoot the network path?

```text
Check if the process is actually listening on the expected port and interface ('ss -tulnp'),
test connectivity locally then remotely to isolate firewall/security group vs. app issues,
and trace the path with curl/telnet/traceroute to find where it's actually breaking.
```

<sub>Source: 50 real time production</sub>

## 28. Explain how Azure Virtual Network integrates with on-prem via VPN or ExpressRoute.

```text
Azure Virtual Network (VNet) can connect securely to on-premises networks using either
VPN Gateway or ExpressRoute.

  • VPN Gateway uses an encrypted IPsec tunnel over the public internet to connect
         the Azure VNet to on-premises network devices. It’s relatively quick and cost-
         effective but depends on internet reliability.

  • ExpressRoute is a private, dedicated connection between on-premises
         infrastructure and Azure datacenters. It offers higher bandwidth, lower latency, and
         better security because traf c doesn’t traverse the public internet.

Both methods let on-premises servers communicate with Azure resources as if they’re on
the same network, supporting hybrid cloud setups.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 29. Networking & Remote Management

```text
• ifconfig – Configure network interfaces (older command, replaced by ip)
• ip – A more modern alternative for managing network interfaces and routing o ip addr – Show IP addresses o ip link – Show or manipulate network interfaces
Page | 7

o ip route – Show or manipulate routing tables • ss – Display socket statistics (useful for diagnosing network
issues) • nmap – Network exploration tool (can be used for security
auditing) • telnet – User interface to the TELNET protocol (less common
nowadays) • nc (Netcat) – Network utility for reading and writing from network
connections o nc -l -p 1234 – Listen on port 1234 o nc <host> <port> – Connect to a host and port
• iptables – Administration tool for IPv4 packet filtering and NAT (Network Address Translation)
• firewalld – Frontend for managing firewall rules (used in some distros like Fedora and CentOS)
• ufw – Uncomplicated firewall (front-end for iptables) o ufw enable – Enable firewall o ufw allow <port> – Allow traffic on a specific port
• tcpdump – Command-line packet analyzer • curl – Transfer data from or to a server using various protocols
(HTTP, FTP, etc.) • wget – Download files from the web via HTTP, HTTPS, FTP • scp – Secure copy over SSH (used to copy files between systems)
o scp file.txt user@remote:/path/to/destination/ – Copy file to remote server
• rsync – Remote file and directory synchronization (often used for backups) o rsync -avz /local/path/ remote:/remote/path/ – Sync directories
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 30. Networking

```text
• ifconfig – Configure network interfaces • ip – Show/manipulate routing, devices, and tunnels • ping – Send ICMP Echo requests to network hosts

Page | 2

• netstat – Network statistics • ss – Socket statistics (faster than netstat) • traceroute – Trace the route packets take to a network host • nslookup – Query Internet name servers interactively • dig – DNS lookup utility • wget – Non-interactive network downloader • curl – Transfer data with URLs • scp – Secure copy files between hosts • ssh – Secure shell for remote login • ftp – File Transfer Protocol client
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux Cheat Sheet; linux/Linux command </sub>

## 31. Services & Networking

```text
● Services: A way to expose an application running in Pods as a
     network service.

● Ingress: Manages external access to services within a cluster.
● Network Policies: Deﬁne how Pods communicate with each other.
● Service Discovery: Mechanism to connect to services dynamically

     based on a logical name.
● Load Balancer: A service that distributes network trafﬁc across

     multiple Pods.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 32. If valid, our browser generates a session key.

```text
5. Encrypts it using Amazon’s public key.

 6. Amazon decrypts it using its private key.
 7. Now both share a session key.

 8. All further data (login, payment, etc.) is encrypted.

Done securely. No hacker can see our password or card details.

2. Private Systems (like internal company tools or APIs):

In internal/private environments (such as enterprise applications,
DevOps pipelines, or internal APIs), companies often want stronger
user authentication — not just passwords.

•••••• Mutual TLS (mTLS) is used for this.

•••••• What is Mutual TLS?

Normally, in regular TLS:

 • The server proves its identity to the client (like our browser).

 • The client is anonymous (it just trusts the server).

But in Mutual TLS:

 • Both server and client must prove their identity to each other
    using certificates.

️ How does it work in private systems?

1️⃣ Custom CA (Certificate Authority):

 • Companies set up their own internal CA to issue client
    certificates

 • This CA is trusted only inside the organization.

2️⃣ User/Client gets a certificate:

 • Each user or system is given a client certificate signed by the
    internal CA.

 • This certificate acts like a digital ID.

3️⃣ During TLS handshake:

  • The server requests a client certificate.

  • The client sends its certificate.

  • The server checks the certificate using the custom CA.

4️⃣ If it’s valid, access is granted.

  • This proves the user/system is trusted (not just using a
     password).

•••••• So yes:

“User authentication” happens via certificates in private systems, and
a custom CA is used to issue and verify those certs.

This makes the system highly secure — even if someone knows our
password, they can’t connect without the valid certificate.

•••••• Scenario

We are already an admin of a Kubernetes cluster.

Now, a new admin (say some x person) joins the team.

We want to give them access using certificate-based authentication.

•••••• Step-by-Step: Client Certificate Authentication

for New Kubernetes User

✅ Step 1: New User Generates Private Key and CSR

This step is done on the new user’s local machine (or securely
managed environment).

     # 1. Generate a private key (3072-bit RSA)
     openssl genrsa -out admin.key 3072

     # 2. Create a CSR (Certificate Signing Request)
     openssl req -new -key admin.key -out admin.csr -

•••••• CN=admin → Common Name (the username)
•••••• O=system:masters → Group (must be system:masters for full

admin privileges)

✅ Step 2: Admin (We) Approve the Request in

the Cluster

We now take the .csr file from the user and generate a certificate
signed by the Kubernetes cluster CA.

️ Method 1: Using Kubernetes CA Directly

This works only if we have access to the Kubernetes CA key and cert
(usually available on control plane node under
/etc/kubernetes/pki ):

# Sign the CSR using the Kubernetes CA
openssl x509 -req -in admin.csr -CA /etc/kuberne

   -CAkey /etc/kubernetes/pki/ca.key -CAcreateser

This creates:

✅ • admin.crt (user’s client certificate)

•••••• •  admin.key (user’s private key)

•••••• Extracted the Signed Certificate:

     kubectl get csr admin -o jsonpath='{.status.cert

This command decodes the signed certificate ( admin.crt ) for the
user admin after the CSR was approved.

✅ Step 3: Set Up kubeconfig File for the New User

Set User Credentials in Kubeconfig:
Now we configure a kubeconfig file for admin with their credentials

     kubectl config set-credentials admin\
        --client-key=admin.key \
        --client-certificate=admin.crt \
        --embed-certs=true

 • We configured kubeconfig with the user’s credentials (private
    key and signed certificate).

 • --embed-certs=true embeds the actual certificate and key data
    inside the kubeconfig file — good for portability.

✅ What’s Next? (Step 4: Authorization)

Now that the admin user is authenticated, Kubernetes recognizes
them — but they still can’t access cluster resources until they are
authorized.

•••••• Authentication vs Authorization in Kubernetes

Authentication = Identity Check

 • In Kubernetes: The user presents credentials (like a client
    certificate) to prove who they are.

 • Analogy: We show our ID card at the office entrance. Security
    confirms who we are .

Authorization = Access Control

 • In Kubernetes: Once our identity is confirmed, RBAC rules
    determine what we’re allowed to do.

 • Analogy: After entering the building, we’re told which
    room/hall to go to (e.g., training room) and which areas we’re
    not allowed to enter (e.g., other departments).

In our example:

 • The new employee is authenticated when their identity is
    verified at the entrance.

 • The new employee is authorized when the company decides
    what rooms or resources they can access.

                              The user entry gets recorded in the config file

After the user is authenticated (their identity is verified), Kubernetes
needs to authorize what they can do — like viewing pods, deleting
deployments, etc.

There are 4 main authorization modes in Kubernetes:

We should now assign RBAC permissions:

•••••• 1. RBAC (Role-Based Access Control)

  • Most commonly used mode.
  • Access is given based on roles assigned to users or groups.
  • Defined using:
  • Role , ClusterRole

 • RoleBinding , ClusterRoleBinding

•••••• Use case: “Give read-only access to a user in a namespace.”

•••••• 2. ABAC (Attribute-Based Access Control)

 • Access is granted based on a policy file that contains rules with
    user attributes.

 • Not dynamic like RBAC; needs changes in static files.

 • Rarely used in production now.

•••••• Use case: Older systems with complex conditions or where RBAC

is not sufficient.

•••••• 3. Node Authorization

 • Used only by kubelets (nodes).

 • Grants permissions to nodes (e.g., reading secrets or pod info of
    its own pods).

 • Prevents nodes from accessing other node’s data.

•••••• Use case: Allow a node to read its own pod info but not other

nodes’ data.

•••••• 4. Webhook Authorization

 • Kubernetes sends a request to an external service (like a custom
    API).

 • The external service decides whether to allow the request.

 • Used in custom or enterprise setups.

•••••• Use case: “Allow access only during office hours” — logic handled

outside Kubernetes.

Role, RoleBinding, and ClusterRoleBinding

•••••• What is a Role?

A Role defines permissions (what actions are allowed) within a
specific namespace.

 •••••• • It lists what verbs (get, list, create, delete, etc.) a user can

     perform on which Kubernetes resources (pods, secrets,
     configmaps, etc.).

 •••••• • Namespace-scoped — it only applies to one namespace.

Think of this like assigning permissions within one department (e.g.,
Sales team folder or Development namespace).

Namespace-scoped

•••••• What is a RoleBinding?

A RoleBinding connects a user/group/serviceaccount to a Role —
essentially saying "this user can have these permissions" in that
namespace.

 •••••• • Binds a Role to a user/group within a namespace.

This is like saying: “Assign this employee (user) to the Sales
department with these specific duties.”

•••••• What is a ClusterRole?

A ClusterRole defines permissions like a Role, but it can be applied
cluster-wide (across all namespaces).

  • It can also define non-namespaced resources (like nodes,
     persistent volumes).

 •••••• • It can be used in two ways:

 1. Grant access to resources across all namespaces.

 2. Grant access to cluster-scoped resources.

Think of this like assigning access to entire company-wide systems
(like HR software, internal email systems, etc.)

••••••What is a ClusterRoleBinding?

A ClusterRoleBinding connects a user/group/serviceaccount to a
ClusterRole — giving them access to cluster-level or all namespaces.

•••••• Grants cluster-wide access.

This is like giving a new employee company-wide admin access —
they can walk into any department, use any system.

Final Flow (from joining to access)

•••••• 1. Employee joins company → Gets ID (Create certificate and

     user in Kubernetes).

•••••• 2. Authentication → Security checks ID (Kubernetes verifies

     client cert).

•••••• 3. Authorization → Management tells which dept/resource he

   can access.

•••••• 4. Assign Role → In dev team, can only read pods.
•••••• 5. RoleBinding → Actually binds employee to that dev role.
•••••• 6. If Admin → Gets full ClusterRole + ClusterRoleBinding.

                                        cluster-level resources

•••••• Kubernetes Service Account?

In Kubernetes, Service Accounts (SAs) are non-human user
identities used by applications, bots, or controllers to interact with
the cluster.
Unlike regular user accounts (used by admins or developers),
service accounts are for automation or internal cluster tasks.

•••••• Analogy

Imagine a company:

 • Human users are employees: Admins, Developers, QA, etc. —
    they log in with their own ID to do things manually.

 • Service accounts are like automated machines: A CCTV
    monitoring system, or a daily auto-email bot — they perform
    tasks on behalf of the company without human input.

•••••• When and Why Are Service Accounts Used?

 • When applications running inside the cluster (like Jenkins,
    Prometheus, ArgoCD, etc.) need to talk to the Kubernetes API.

 • For automation tasks like:
 • A Jenkins pipeline deploying apps.
 • A monitoring tool scraping metrics.
 • A cronjob interacting with the cluster.

Human users don’t trigger these manually, so we don’t want to
assign our own credentials. We want a dedicated identity: that’s the
service account.

•••••• How Are Service Accounts Managed?

 1. Automatically Created:
     Every namespace has a default service account.
     Run this command:

     kubectl get sa -A | grep default
```

<sub>Source: Kubernetes/Kubernetes Security Interview Concepts</sub>

## 33. DNS Resolution Failures

```text
• Why it happens: CoreDNS crash, network policy blocking DNS, or misconfigured cluster
   DNS.

• How to fix: Restart CoreDNS, check network policies, verify /etc/resolv.conf.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 34. Insufficient IP Addresses

```text
• Why it happens: Pod CIDR exhausted in CNI or VPC subnet full.
• How to fix: Expand VPC subnet/CNI range, use larger CIDR blocks, or add more nodes

   with IPs.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 35. Network Partition / Split-Brain

```text
• Why it happens: Nodes lose connectivity (firewall, routing, AZ failure).
• How to fix: Fix network routing, use quorum-based cluster configs, multi-zone setup.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 36. High Latency in Services

```text
• Why it happens: Overloaded services, poor load balancing, inefficient code.
• How to fix: Scale horizontally, optimize code/DB queries, use caching/CDN.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 37. SSL/TLS Certificate Expiry

```text
• Why it happens: Certificates not renewed on time.
• How to fix: Automate renewals (Cert-Manager, ACM, Let’s Encrypt), monitor expiry dates.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 38. What are the main components of a VPN?

```text
Virtual Private Network (VPN) consists of following main components:

         I. Network Access Server (NAS): A NAS server is responsible for setting up tunnels in a VPN that is accesses remotely. It
              maintains these tunnels that connect clients to VPN.

        II. Firewall : It is the software that creates barrier between VPN and public network. It protects the VPN frommalicious activity that
              can be done from the outside network.

       III. AAA Server : This is an authentication and authorization server that controls the access and usage of VPN. For each request to
              use VPN, AAA server checks the user for correct permissions.

       IV. Encryption : In a VPN, encryption algorithms protect the important private data from malicious users.
```

<sub>Source: adavance interview questions; quetions </sub>

## 39. What are the requirements for implementing IaaS strategy in Cloud?

```text
Main requirements to implement IAAS are as follows:

         I. Operating System (OS): We need an OS to support hypervisor in IaaS. We can use open source OS like Linux for this
              purpose.

        II. Networking : We have to define and implement networking topology for IaaS implementation. We can use public or private
              network for this.

       III. Cloud Model : We have to select the right cloud model for implementing IaaS strategy. It can be SaaS, PaaS or CaaS.
```

<sub>Source: adavance interview questions; quetions </sub>

## 40. How will you check if a remote host is still alive?

```text
We can use one of the networking commands in Unix. It is called ping. With ping command we can ping a remote host.
Ping utility sends packets in an IP network with ICMP protocol. Once the packet goes from source to destination and comes back it records the
time.
We can even specify the number of packets we want to send so that we collect more statistics to confirm the result.
Another option is to use telnet to remote host to check its status.
```

<sub>Source: adavance interview questions; quetions </sub>

## 41. What is Virtual Private Network (VPN)?

```text
In a Cloud environment, we can create a virtual private network (VPM) that can be solely used by only one client. This is a secure network in
which data transfer between servers of same VPN is very secure.
By using VPN, an organization uses the public network in a private manner. It increases the privacy of an organization’s data transfer in a cloud
environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 42. How will you find the remote hosts that are connecting to your system on a specific port in Unix?

```text
We can use netstat command for this purpose. Netstat command lists the statistics about network connections. We can grep for the port in which
we are interested.

Exact command will be:
% netstst –a | grep “port number”
```

<sub>Source: adavance interview questions; quetions </sub>

## 43. What are the valid IP address ranges for a 192.168.0.0/28 network?

```text
A /28 gives 16 total addresses: network address 192.168.0.0, usable range from 192.168.0.1 through 192.168.0.14,
and broadcast address 192.168.0.15 -- 14 usable host addresses in total.

                 What is VLSM (Variable Length Subnet Mask) and when do you use it in
       Q65 DevOps?

VLSM allows different subnet sizes within the same network rather than forcing every subnet to be identical, which is
exactly what I need in a real VPC design -- a database tier might only need a handful of IPs while an application tier
needs room to scale, and VLSM lets me size each appropriately instead of wasting address space.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 44. What is the OSI Model?

```text
It's the 7-layer framework I use as a mental checklist for troubleshooting -- physical for raw hardware transmission,
data link for framing and error detection, network for IP routing, transport for reliable end-to-end delivery, session for
managing application sessions, presentation for encryption and format translation, and application for the actual
services users interact with. When something's broken I work up that stack instead of guessing where the problem is.

          KEY POINTS TO MENTION
          • Physical, Data Link, Network, Transport, Session, Presentation, Application
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 45. Explain the difference between TCP and UDP.

```text
TCP is connection-oriented and reliable -- it guarantees delivery and ordering through acknowledgments and
retransmission, which is why I use it for anything where correctness matters more than speed, like API calls or
database connections. UDP is connectionless and faster but doesn't guarantee delivery, so it fits use cases like DNS
queries or metrics where an occasional dropped packet is an acceptable trade-off for lower latency.
```

<sub>Source: 100devopsinterview; all devops interview; devops over all/1785088563664; linux/linux commands</sub>

## 46. How do you calculate the number of subnets and hosts in a given subnet?

```text
Number of subnets is 2 to the power of the bits borrowed from the host portion, and hosts per subnet is 2 to the
power of the remaining host bits, minus 2 to account for the network and broadcast addresses. I use this constantly
when deciding how to size VPC subnets so I don't over- or under-allocate address space.

          KEY POINTS TO MENTION
          • Subnets = 2^n (n = borrowed bits)
          • Hosts per subnet = 2^h − 2
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 47. How does an Ingress Controller differ from a Load Balancer?

```text
An Ingress Controller is purpose-built for HTTP/S traffic and sophisticated routing based on host or path, while a
generic Load Balancer distributes traffic across instances and can handle traffic types beyond HTTP. In practice they
work together -- a cloud load balancer often sits in front of the Ingress Controller, which then does the finer-grained
routing.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 48. Given 192.168.1.0/24, if you borrow 2 bits for subnetting, what do you get?

```text
Borrowing 2 bits gives a new mask of 255.255.255.192, or /26, which creates 4 subnets of 62 usable hosts each -- 2
squared for subnets, 2 to the 6th minus 2 for hosts, since 6 bits remain for hosts.

          KEY POINTS TO MENTION
          • 4 subnets, 62 usable hosts each

                 What is the difference between subnet mask 255.255.255.0 and
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 49. How does ARP Poisoning affect DevOps?

```text
ARP poisoning is an attack where a malicious actor sends forged ARP messages to associate their MAC address
with another device's IP, letting them intercept traffic. It's a network security risk that DevOps teams need to defend
against with proper network segmentation and monitoring, particularly in shared or less-trusted network segments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 50. How does Zero Trust Architecture relate to DevOps?

```text
Zero Trust assumes nobody, inside or outside the network, is trusted by default -- every request has to prove its
identity and authorization on its own merits. I implement this in DevOps through things like mutual TLS between
services and scoped IAM roles per workload, rather than relying on network location as an implicit trust boundary.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 51. What is the difference between Public and Private IP Subnets?

```text
Public IP subnets are assigned to resources that need to be reachable from the internet, like a web-facing load
balancer. Private IP subnets are for internal resources that shouldn't be directly internet-accessible, like application
or database tiers -- that public/private distinction is exactly how I structure VPC subnets in Terraform.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 52. How do Firewall Rules apply to DevOps?

```text
Firewall rules -- security groups and NACLs in cloud terms -- restrict which traffic can reach a CI/CD environment or
production application. I use them to limit exposure, allowing only the specific ports and sources a service actually
needs, especially tightening things down for production compared to more permissive dev environments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 53. How does the TCP 3-Way Handshake apply to DevOps?

```text
SYN, SYN-ACK, ACK establishes a connection before any data flows, and understanding it is genuinely useful for
troubleshooting -- if a handshake never completes, I know it's a network or firewall-level block, versus a connection
that completes but the application itself hangs, which points to an application-layer problem instead.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 54. What is Round-Robin DNS and how does it benefit DevOps?

```text
Round-robin DNS returns multiple IP addresses for the same domain name in rotating order, giving a simple form of
load distribution across servers. It's a lightweight way to add resilience and spread load without needing a dedicated
load balancer, though it lacks real health-check awareness compared to an actual load balancer.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 55. What is Port Mirroring and how does it help DevOps?

```text
Port mirroring copies network traffic from one port to another for monitoring purposes without disrupting the original
traffic flow -- I've used this for deep troubleshooting of microservice communication issues where application-level
logs alone weren't giving enough visibility into what was actually happening on the wire.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 56. What is a Proxy Server?

```text
A proxy server sits between a client and the internet, acting as an intermediary that can improve security by hiding
the client's real address and improve performance through caching. I've used forward proxies for controlling
outbound access from a private environment and reverse proxies in front of application servers.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 57. What is DNS, and why is it important?

```text
DNS resolves human-readable domain names into IP addresses, which is what makes the internet usable without
everyone memorizing IPs. In DevOps it matters a lot beyond just browsing -- service discovery, load balancer
failover, and CDN routing all depend on DNS behaving correctly and propagating in a predictable time.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 58. How do Latency and Throughput impact DevOps?

```text
Latency and throughput directly shape user-perceived performance, especially in distributed systems where a single
user request might hop across several services. I monitor both because a service can have plenty of throughput
capacity while still delivering a poor experience due to high latency on the critical path.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 59. What is Routing Convergence and its importance in DevOps?

```text
Convergence is the time it takes for routers to synchronize their routing tables after a network change. Fast
convergence matters for minimizing downtime during failover events in cloud networking, since a slow-converging
network means longer periods where traffic might be dropped or misrouted after a change.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 60. What are Network Security Groups (NSGs) in Azure?

```text
NSGs filter inbound and outbound traffic to Azure resources at the subnet or NIC level, acting as Azure's version of a
virtual firewall -- functionally similar to AWS security groups, just applied slightly differently depending on whether you
attach them to a subnet or an individual network interface.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 61. Why is DNS Propagation important for DevOps?

```text
DNS changes don't take effect everywhere instantly -- propagation delay depends on TTLs and resolver caching. I
plan DNS cutovers around that, lowering TTLs in advance of a planned change so the transition happens faster and
doesn't cause a prolonged period where some users hit the old endpoint.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 62. What is a Packet Sniffer and its role in DevOps?

```text
A packet sniffer like Wireshark or tcpdump captures and inspects raw network traffic, which I've used to troubleshoot
connectivity issues, debug microservice communication, or figure out exactly where a pipeline-related network call is
failing when higher-level logs aren't giving enough detail.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 63. How does DNS Failover support DevOps?

```text
DNS failover uses health checks to automatically redirect traffic away from an unhealthy endpoint to a backup, which
is how I've implemented cross-region failover in Route 53 -- if the primary region's health check fails, traffic
automatically shifts to the secondary without manual DNS changes.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 64. How does CIDR notation improve IP address management in DevOps?

```text
CIDR gives flexible, efficient address allocation instead of the rigid class-based system, letting me size a subnet to
exactly what an environment needs -- a small management subnet doesn't have to waste an entire class C's worth of
addresses the way older addressing schemes would have forced.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 65. How are DNS MX Records used in DevOps?

```text
MX records specify the mail servers responsible for receiving email for a domain -- as a DevOps engineer, I make
sure these are configured correctly whenever we're setting up email services or notification systems that depend on
outbound or inbound mail actually routing to the right place.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 66. What are Supernets, and how are they different from Subnets?

```text
A supernet combines several smaller networks into one larger one by reducing the subnet mask size -- the opposite
operation from subnetting. It's useful for reducing the number of entries in a routing table when you have many
contiguous smaller networks that can be summarized as one route.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 67. How does Open Shortest Path First (OSPF) contribute to DevOps?

```text
OSPF is a dynamic routing protocol that lets routers automatically adjust routing tables in response to network
changes, giving fault tolerance and efficient path selection -- important for DevOps teams managing resilient internal
network routing in hybrid or on-prem-heavy environments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 68. What is the role of DNS A and CNAME Records in DevOps?

```text
An A record maps a domain directly to an IP address, while a CNAME record maps a domain to another domain
name. I use A records for root domains pointing at a fixed IP and CNAMEs for subdomains pointing at services like a
load balancer or CDN endpoint whose underlying IP might change.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 69. What is a firewall?

```text
A firewall controls inbound and outbound traffic based on defined security rules, protecting systems from
unauthorized access. In cloud environments that concept shows up as security groups and network ACLs, which I
treat with the same seriousness as a traditional on-prem firewall.
```

<sub>Source: all devops interview; devops over all/1785088563664; linux/linux commands</sub>

## 70. What is a Network Virtual Appliance (NVA) in Azure?

```text
An NVA is a VM that provides advanced networking functionality -- a firewall, a custom router -- beyond what native
Azure networking constructs offer, and route tables are typically used to direct traffic through it for inspection or
filtering.

   0 VERSION CONTROL: GIT & GITHUB
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 71. What are CIDR Blocks and how do they assist in DevOps?

```text
CIDR blocks define network ranges in the IP/prefix-length format, and I use them constantly for efficient, flexible
network segmentation in cloud VPC design -- separating dev, test, and production into distinct ranges while making
efficient use of the available address space.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 72. What is the difference between Routing and Switching in DevOps?

```text
Routing manages traffic between different networks -- important for multi-cloud or hybrid setups where traffic crosses
network boundaries. Switching handles traffic within a single network or data center, which matters for efficient
intra-cluster or intra-VPC communication.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 73. How do you handle SSL termination with an Ingress Controller?

```text
I store the TLS certificate and key in a Kubernetes Secret and reference it in the Ingress resource's tls section,
specifying the host it applies to -- the Ingress Controller then handles decrypting HTTPS traffic at that layer before
forwarding it to the backend Service.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 74. Why is Subnetting important in DevOps?

```text
It lets me isolate environments -- dev, test, production -- from each other, allocate IP address space efficiently
instead of wasting it, and reduce unnecessary broadcast traffic, all of which directly supports both security and
performance in the environments I manage.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 75. What is the difference between a /24 and a /30 subnet?

```text
A /24, mask 255.255.255.0, gives 254 usable hosts, suitable for a general-purpose subnet. A /30, mask
255.255.255.252, gives just 2 usable hosts, which is exactly the size I'd use for a point-to-point link where only two
devices ever need to talk to each other directly.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 76. How is EIGRP used in DevOps?

```text
EIGRP is a Cisco routing protocol I've mostly encountered in legacy, on-prem environments for managing internal
routing efficiently -- it's less relevant in pure cloud-native setups but still shows up in hybrid infrastructure with a
traditional networking footprint.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 77. What is a Route Table and how is it used in DevOps?

```text
A route table controls how traffic flows between subnets and out to gateways -- in AWS it's the actual mechanism
that determines whether a subnet is public or private, based on whether its route table sends 0.0.0.0/0 traffic to an
internet gateway or a NAT gateway.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 78. What is a Subnet Mask?

```text
A subnet mask defines which portion of an IP address is the network and which portion is the host, letting a large
network be segmented into smaller, more manageable pieces -- something like 255.255.255.0 marks the first 24 bits
as network and the rest as host.
```

<sub>Source: all devops interview; devops interview; devops over all/1785088563664</sub>

## 79. Why is Network Topology important in DevOps?

```text
Understanding topology -- how nodes and network paths are physically or logically arranged -- helps me design
infrastructure that's resilient and scalable, and helps me reason about traffic flow when diagnosing latency or
connectivity issues inside a cluster.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 80. How do VPN Tunnels aid DevOps?

```text
VPN tunnels secure the connection between on-prem infrastructure and cloud environments, which is essential in
hybrid cloud setups where sensitive traffic needs to stay encrypted and private as it crosses between two otherwise
separate network environments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 81. What is Tunneling and how is it used in DevOps?

```text
Tunneling encapsulates one network protocol inside another to create a secure or otherwise unsupported path
between networks -- SSH tunnels and VPNs are common examples I use for securely reaching cloud resources or
bridging separate network environments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 82. What is CIDR (Classless Inter-Domain Routing)?

```text
CIDR replaced the old class-based (A/B/C) addressing system with a flexible notation combining the IP address and
prefix length, like 192.168.1.0/24, which lets networks be sized exactly to what's needed instead of forced into fixed
class boundaries.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 83. What is Subnetting?

```text
Subnetting is dividing a larger network into smaller, more manageable sub-networks, which gives better IP address
management, improved performance by shrinking broadcast domains, and stronger security by isolating network
segments from each other.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 84. How is Quality of Service (QoS) utilized in DevOps?

```text
QoS prioritizes certain types of network traffic over others, which matters when I need to make sure a
latency-sensitive or resource-intensive service gets sufficient bandwidth even when the network is under contention
from less critical traffic.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 85. What role do Network Switches play in DevOps?

```text
Switches manage local traffic within a private network or data center, forwarding frames based on MAC address --
essential for efficient on-premise service communication in hybrid DevOps environments where not everything has
moved to the cloud.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 86. How does Network Latency affect DevOps?

```text
Low latency matters a lot for real-time or interactive applications, and I use monitoring tools to track latency trends
specifically so I can catch and troubleshoot degradation in a pipeline or service before it becomes a user-visible
problem.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 87. What is a Subnetting Table, and how is it useful in DevOps?

```text
A subnetting table lays out different subnet sizes against the number of hosts and subnets each produces, which I
use as a quick reference when planning a new VPC's address space so I don't have to recalculate the math from
scratch every time.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 88. What is a VPN, and why is it used in DevOps?

```text
A VPN creates a secure, encrypted connection over the internet, and in DevOps I rely on it for secure remote access
to private infrastructure -- reaching internal servers or a private VPC without exposing them directly to the public
internet.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 89. How does IPsec VPN assist DevOps?

```text
IPsec VPNs create secure, encrypted site-to-site or client connections, which is what lets remote DevOps engineers
or on-prem systems securely reach private cloud infrastructure without that traffic traversing the public internet
unencrypted.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 90. What is TCP/IP?

```text
TCP/IP is the practical 4-layer protocol suite -- link, internet, transport, application -- that actually implements reliable
communication across real networks, and it's what the OSI model's more theoretical 7 layers map onto in practice.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 91. What is a DHCP Scope and how does it help DevOps?

```text
A DHCP scope is the range of IP addresses a DHCP server can automatically assign, which simplifies IP
management in on-prem or private cloud environments by automating address allocation instead of manually
tracking which IPs are in use.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 92. What is an Elastic Load Balancer (ELB)?

```text
ELB distributes incoming traffic across multiple instances or targets, giving both scalability and fault tolerance -- if
one target becomes unhealthy, the load balancer stops routing to it automatically based on configured health checks.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 93. What are Subnets in AWS?

```text
Subnets are segments within a VPC's IP range used to organize resources and control traffic flow -- whether a
subnet is public or private comes down entirely to its associated route table, not any inherent property of the subnet
itself.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 94. What is NAT (Network Address Translation)?

```text
NAT translates private IP addresses to a public one so devices on a private network can reach the internet without
each one needing its own public IP. In AWS that's exactly what a NAT Gateway does for instances in a private
subnet.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 95. How does a Subnet Mask work in DevOps?

```text
Subnetting lets me segment a network to isolate environments -- dev, test, prod -- from each other, which improves
both security, by limiting blast radius, and traffic management, by keeping broadcast domains appropriately scoped.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 96. How does Azure Load Balancer work?

```text
Azure Load Balancer distributes traffic among VMs at Layer 4 to improve availability and reliability, which I'd use for
TCP/UDP-level load distribution rather than the HTTP-aware routing an Application Gateway provides.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 97. What is the purpose of iptables in Linux?

```text
iptables is a command-line firewall utility for configuring packet filtering, NAT, and routing rules -- used in DevOps to
secure systems by controlling exactly what traffic is allowed in and out based on defined rules.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 98. What is the role of the Kube-proxy?

```text
Kube-proxy maintains network rules on every worker node, routing traffic from Services to the correct backing Pods
across nodes, typically implemented through iptables or IPVS rules for efficient request routing.
```

<sub>Source: Kubernetes/kubernetsinterview; all devops interview; devops over all/1785088563664</sub>

## 99. What are Subnets in Azure?

```text
Subnets segment a VNet to organize resources and apply distinct routing and access control rules to different tiers of
an application, the same conceptual role subnets play in an AWS VPC.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 100. How do you subnet 192.168.1.0/24 into 4 equal subnets?

```text
Borrowing 2 bits gives a /26 mask, 255.255.255.192, producing four subnets: 192.168.1.0/26, 192.168.1.64/26,
192.168.1.128/26, and 192.168.1.192/26 -- each with 62 usable hosts.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 101. An startup deploys its create photo-sharing site in a VPC. An elastic load balancer distributes to web traffic across two the subnets. Then the load balancer session to stickiness is

```text
configured to use of AWS-generated session cookie, with a session TTL of the 5 minutes. The
web server to change Auto Scaling group is configured as like min-size=4, max-size=4. The
startup is the preparing for a public launchs, by running the load-testing software installed on
the single Amazon Elastic Compute Cloud (EC2) instance to running in us-west-2a. After 60
minutes of load-testing, the web server logs of show the following:WEBSERVER LOGS | # of
HTTP requests to from load-tester system | # of HTTP requests to from private on beta users ||
webserver #1 (subnet an us-west-2a): | 19,210 | 434 | webserver #2 (subnet an us-west-2a): |
21,790 | 490 || webserver #3 (subnet an us-west-2b): | 0 | 410 || webserver #4 (subnet an us-
west2b): | 0 | 428 |Which as recommendations can be help of ensure that load-testing HTTP
requests are will evenly distributed across to four web servers?

Answer:Result of cloud is re-configure the load-testing software to the re-resolve DNS for each web
request.

Q108) To serve the Web traffic for a popular product to your chief financial officer and IT
director have purchased 10 m1.large heavy utilization of Reserved Instances (RIs) evenly put
spread across two availability zones: Route 53 are used to deliver the traffic to on Elastic Load
Balancer (ELB). After the several months, the product grows to even more popular and you
need to additional capacity As a result, your company that purchases two c3.2xlarge medium
utilization RIs You take register the two c3.2xlarge instances on with your ELB and quickly find
that the ml of large instances at 100% of capacity and the c3.2xlarge instances have significant
to capacity that’s can unused Which option is the most of cost effective and uses EC2 capacity
most of effectively?

Answer: To use a separate ELB for the each instance type and the distribute load to ELBs with a
Route 53 weighted round of robin.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 102. What is NAT Instance and NAT Gateway?

```text
NAT instance: A network address translation (NAT) instance is an Amazon Linux machine Image
(AMI) that is designed to accept traffic from instances within a private subnet, translate the source IP
address to the Public IP address of the NAT instance and forward the traffic to IWG.

NAT Gateway: A NAT gateway is an Amazon managed resources that is designed to operate just like
a NAT instance but it is simpler to manage and highly available within an availability Zone. To allow
instance within a private subnet to access internet resources through the IGW via a NAT gateway.
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS-2</sub>

## 103. Explain stateful and Stateless firewall.

```text
Stateful Firewall: A Security group is a virtual stateful firewall that controls inbound and outbound
network traffic to AWS resources and Amazon EC2 instances. Operates at the instance level. It
supports allow rules only. Return traffic is automatically allowed, regardless of any rules.

Stateless Firewall: A Network access control List (ACL) is a virtual stateless firewall on a subnet
level. Supports allow rules and deny rules. Return traffic must be explicitly allowed by rules.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 104. What is the Difference Between Public Subnet and Private Subnet ?

```text
Public Subnet will have Internet Gateway Attached to its associated Route Table and Subnet,
Private Subnet will not have the Internet Gateway Attached to its associated Route Table and Subnet

Public Subnet will have internet access and Private subnet will not have the internet access directly.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 105. What is the difference between the classic load balancer and application load balancer?

```text
Dynamic port mapping, multiple port multiple listeners is used in Application Load
Balancer, One port one listener is achieved via Classic Load Balancer
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 106. What are the types of load balancers in EC2?

```text
There are 3 types of load balancers,

     • Application load balancer
     • Network load balancer
     • Classic load balancer
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 107. Which type of load balancer makes routing decisions at either the transport layer or the

```text
Application layer and supports either EC2 or VPC.
Answer: Classic Load Balancer
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 108. What is meant by subnet?

```text
A large section of IP Address divided in to chunks are known as subnets
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 109. How can you convert a public subnet to private subnet?

```text
Remove IGW & add NAT Gateway, Associate subnet in Private route table
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 110. which service is used to distribute content to end user service using global network of edge location?

```text
Virtual Private Cloud
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 111. Latency Based Routing vs Geo DNS

```text
✅ Latency Routing

    ● Sends traffic to lowest latency region

✅ Geo Routing

    ● Routes based on user location (country/continent)

9) Databases (RDS & DynamoDB)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 112. Explain Elastic IP addresses and when to use them.

```text
Elastic IP EIP
 Static public IPv4 address owned by your account
 Independent of instance lifetime
 Can be associated/disassociated on demand
 Remains associated when instance stops/starts
 Useful for DNS records (static endpoint)
 Charges apply when not associated with running instance

When to Use:
 Static website hosting endpoints
 DNS entries requiring fixed IPs

AWS Interview Q&A For Top MNCs                                                  10

 Failover scenarios (quickly reassign to standby instance)
 Third-party integrations requiring fixed IPs

vs. Public IP
 Public IP is dynamic (changes on stop/start)
 Public IP is released when instance terminates
 EIP remains with account across instance lifecycle
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 113. What is Elastic IP address ?

```text
Elastic IP address(EIP) is a static, internet routable address that is managed by the AWS
platform. Each Elastic IP address are assigned to the Instances from a Pool of IP address in
each region. Charges are applied once you allocate the EIP address no matter whether you
associate the IP to an Instance or not. When you release the allocated IP Address, EIP will to
returned to the pool.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 114. What is the use of Subnets?

```text
When a network has more number of HOSTS, managing these hosts can be tedious
under a single large network. Therefore we divide this large network into easily manageable
sub-networks (subnets) so that managing hosts under each subnet becomes easier.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/AWS Interview Questions & Answers; linux/linux commands</sub>

## 115. What is the significance of forming Subnets?

```text
Because, not enough hosts
B. To manage small number of hosts
C. To utilize the Volume available across different subnets
D. Smartly utilize network that have large number of hosts
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 116. What type of IP address do you use for your CGW (Customer Gateway) address?

```text
You will use PRIVATE IP address of your NAT device
B. You will use PUBLIC IP address of your NAT device
C. You will use ELASTIC IP address of your NAT device
D. You will use VPN
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 117. Can you ping the router or default gateway that connects your subnets?

```text
NO, you cannot. It is not supported. However you can ping EC2 instances within a VPC,
provided your firewall, Security Groups and network ACLs allows such traffic.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 118. Which type of load balancer makes routing decisions at either the transport layer or the application layer and supports either EC2 or VPC.

```text
Application Load Balancer
Classic Load Balancer
Primary Load Balancer
Secondary Load Balancer
Ans: Classic Load Balancer
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 119. Which one is a global Content Delivery Network service that securely delivers data, videos, applications, and APIs to your viewers with low latency and high transfer speeds?

```text
Amazon CloudWatch
B. Amazon CloudFront
C. Amazon CloudTrail
D. Amazon VPC
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 120. Keeping your instance in a public subnet and database in a private subnet. What type of cloud deployment model is this?

```text
Community Cloud
B. Private Cloud
C. Public Cloud
D. Hybrid Cloud
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 121. Load Balancer and DNS service comes under which type of cloud service?

```text
IAAS-Network
IAAS-Computational
IAAS-Storage
None of the above
Ans: IAAS-Storage
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 122. NACLs(Network Access Lists) is a resource level of security

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 123. How many Elastic IP address can be associated with a single account?

```text
None the above
Ans: 5
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 124. Route Table is a set of Rules tells the direction of network

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 125. What is the difference between Hosted zone - A hosted zone is a Latency Based Routing and Geo container that holds information DNS?

```text
about how you want to route
                                              traffic on the internet for a
A: The Geo Based DNS routing takes            specific domain. For example, lms.
     decisions based on the geographic        simplilearn.com is a hosted zone.
     location of the request. Whereas,
     the Latency Based Routing utilizes  Q: How does Amazon Route 53
     latency measurements between             provide high availability and low
     networks and AWS data centers.           latency?
     Latency Based Routing is used
     when you want to give your          A: Here’s how Amazon Route 53
     customers the lowest latency             provides the resources in question:
     possible. On the other hand,
     Geo Based routing is used when           Globally distributed servers -
     you want to direct the customer          Amazon is a global service and
     to different websites based on           consequently has DNS services
     the country or region they are           globally. Any customer creating a
     browsing from.                           query from any part of the world
                                              gets to reach a DNS server local to
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 126. What is the difference between a them that provides low latency. Domain and a Hosted Zone?

```text
Dependency - Route 53 provides
A: Domain - A domain is basically             a high level of dependability
     a collection of data describing a        required by important applications
     self-contained administrative and
     simplilearn.com is a domain and a        uses a global anycast network to
     general DNS concept.                     automatically answer queries from
                                              the optimal location.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 127. What are the differences between NAT Gateways and NAT Instances?

```text
While both NAT Gateways and NAT Instances serve the same function, they
     still have some key differences.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 128. What are Security Groups and how do they differ from Network ACLs?

```text
AWS Interview Q&A For Top MNCs                                                     9

Security Groups:
- Stateful firewall at instance level
- Allow rules only (default deny)
- Inbound rules specified, outbound rules inferred
- Applied to EC2 network interfaces
- Changes take effect immediately
- All rules evaluated before deciding to allow
- Up to 60 rules per security group

Network ACLs (Access Control Lists):
- Stateless firewall at subnet level
- Both allow and deny rules
- Process rules in order (top to bottom)
- Applied to entire subnets
- Changes require explicit configuration
- Changes take a few seconds
- Up to 20 rules per NACL

Key Differences:
- Scope: Security Groups are per-instance, NACLs are per-subnet
- Statefulness: Security Groups maintain state, NACLs don’t
- Rule Direction: Security Groups infer return traffic, NACLs require explicit
outbound rules
- Default Behavior: Security Groups deny by default, NACLs allow by default
```

<sub>Source: all devops interview; aws/250awsinterview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; aws/AWS-2; devops over all/1785088563664</sub>

## 129. In VPC with private and public subnets, database servers should ideally be launched into which subnet?

```text
With private and public subnets in VPC, database servers should ideally launch into private subnets.
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 130. Network Information

```text
useradd username
passwd username
```

<sub>Source: cloud_computing/comands</sub>

## 131. Monitor Network Traffic

```text
tcpdump -i eth0
```

<sub>Source: cloud_computing/comands</sub>

## 132. How does Docker networking work, and what are the different network types?

```text
Docker networking is how containers communicate with each other and with the outside world.
                                                                     a
Getting this right is crucial for multi-container applications.  Verm

Docker's built-in network drivers:

1. Bridge Network (default) When you run a container without specifying a network, it joins the

ind default bridge network. Containers on the same bridge can communicate using IP addresses, but
v NOT by name (on the default bridge).
by Ar Creating a custom bridge network (recommended):
d # Create a custom bridge network
e docker network create --driver bridge my-app-network
ar # Run containers on this network
p docker run -d --name postgres --network my-app-network postgres:14
Pre docker run -d --name api-server \

      --network my-app-network \

-e DB_HOST=postgres \ # Can use container name as hostname!

my-api-image

On custom bridge networks, containers can resolve each other by name. This is DNS-based
service discovery built into Docker.

2. Host Network The container shares the host's network namespace — no isolation. The
container uses the host's IP address and ports directly.

docker run --network host nginx
# nginx now listens on the host's port 80 directly

Use case: High-performance applications where network overhead matters, or when you need to
bind to host network interfaces.

3. None Network Complete network isolation. The container has no network access.

docker run --network none my-batch-job

a Use case: Security-sensitive batch processing that shouldn't have any network access.
m 4. Overlay Network (for Docker Swarm/multi-host) Allows containers on different Docker
er hosts to communicate securely. This is what Docker Swarm uses internally and what you'd use in
V a distributed environment.
ind docker network create --driver overlay --attachable my-overlay-net
by Arv Practical networking scenario — a three-tier application:

# Create isolated networks for each tier

ed docker network create frontend-net
ar docker network create backend-net
p # Database — only on backend network
re docker run -d --name mysql \

  P --network backend-net \

-e MYSQL_ROOT_PASSWORD=secret \

mysql:8

# API — on both networks (bridges frontend and backend)

docker run -d --name api \

--network backend-net \

my-api-image

docker network connect frontend-net api

# Web frontend — only on frontend network

docker run -d --name nginx \

--network frontend-net \

      -p 80:80 \
      nginx:alpine

This architecture means: the database is never directly accessible from the frontend, which is a
basic security principle.
```

<sub>Source: devops interview</sub>

## 133. What is TLS termination?

```text
Decrypting TLS-encrypted traffic at a load balancer or reverse proxy, then forwarding

a unencrypted traffic to backend servers. Reduces CPU load on application servers.
m Q529. What is HTTP/2?
Ver Second major version of HTTP. Key improvements: multiplexing (multiple requests over one
d connection), header compression, server push. Supported by Nginx, Kubernetes Ingress, ALB.
vin Q530. What is gRPC?
Ar A high-performance RPC framework using HTTP/2 and Protocol Buffers. Used for microservice-
by to-microservice communication. Significantly faster than REST/JSON for internal services.
ed Q531. What is a service mesh's east-west traffic?
par Communication between services within the cluster (internal). Contrasted with north-south traffic
Pre (external → cluster). Service meshes primarily manage east-west traffic.
```

<sub>Source: devops interview</sub>

## 134. What is a CDN (Content Delivery Network)?

```text
erm A geographically distributed network of servers that caches content close to users. Reduces
V latency, absorbs traffic spikes. Examples: CloudFront (AWS), Cloudflare, Akamai.
ind Q523. What is a reverse proxy?
Arv A server that sits in front of application servers and forwards client requests. Provides: SSL
by termination, load balancing, caching, compression, and security. Examples: Nginx, HAProxy,

Traefik.

red Q524. What is the difference between TCP and UDP?
epa TCP: connection-oriented, reliable (acknowledgments, retransmission), ordered delivery. Slower.
Pr UDP: connectionless, no guarantee of delivery or order. Faster — used for streaming, gaming,

DNS.
```

<sub>Source: devops interview</sub>

## 135. What is the difference between Layer 4 and Layer 7 load balancing?

```text
ind Layer 4 (TCP/UDP): routes based on IP/port, fast, no payload inspection. Layer 7 (HTTP): routes
rv based on URL, headers, cookies — enables path-based routing, A/B testing, and SSL termination.
by A Q537. What is a TCP SYN flood attack?
d A DDoS attack that overwhelms a server by sending many TCP SYN packets without completing
re the handshake. Exhausts connection tables. Mitigated by SYN cookies and rate limiting.
Prepa Q538. What is connection pooling?

Reusing existing database/HTTP connections instead of creating new ones for each request.
Dramatically reduces connection overhead. Tools: pgBouncer (PostgreSQL), HikariCP (Java).
```

<sub>Source: devops interview</sub>

## 136. What is the delegate_to directive?

```text
Runs a task on a different host than the one being managed. Useful for registering DNS,
updating load balancers, or running commands on a bastion host.

          - name: Register with load balancer                     Page 63Poafg2e7643 of 274
             command: add_host.sh {{ inventory_hostname }}
             delegate_to: loadbalancer.internal
```

<sub>Source: devops interview</sub>

## 137. What is BGP (Border Gateway Protocol)?

```text
The routing protocol of the internet. Used internally in Kubernetes by Calico and MetalLB for
advertising Pod and Service IPs to network routers — enabling bare-metal Kubernetes
networking.

SECTION 17: DATABASES IN DEVOPS (10
                       Questions)
```

<sub>Source: devops interview</sub>

## 138. What is Cilium?

```text
A Kubernetes CNI (Container Network Interface) plugin that uses eBPF for high-performance
networking, load balancing, and security policies. Provides better performance and visibility than
traditional iptables-based networking.
```

<sub>Source: devops interview</sub>

## 139. What is DNS and how does it work?

```text
Domain Name System translates human-readable hostnames (api.myapp.com) to IP addresses.
Resolution: browser → local cache → OS resolver → recursive resolver → authoritative
nameserver.

                                  a
```

<sub>Source: devops interview</sub>

## 140. What is mTLS (mutual TLS)?

```text
Both client and server authenticate each other using certificates. In Kubernetes service meshes
(Istio, Linkerd), mTLS is automatically applied between all services — zero-trust networking.
```

<sub>Source: devops interview</sub>

## 141. What is the difference between EXPOSE and publishing a port?

```text
EXPOSE in Dockerfile is documentation only — it doesn't actually publish the port. Publishing (-p
8080:8080) is done at docker run time and creates actual host-to-container port mapping.
```

<sub>Source: devops interview</sub>

## 142. What is CIDR notation?

```text
Classless Inter-Domain Routing — a compact way to describe IP ranges. 10.0.0.0/8 means the
first 8 bits are network (16.7 million addresses). Used extensively in VPC/subnet design.
```

<sub>Source: devops interview</sub>

## 143. What is Cert-Manager?

```text
A Kubernetes operator that automates TLS certificate issuance and renewal from Let's Encrypt,
HashiCorp Vault, or other CA. Eliminates certificate expiry incidents.
```

<sub>Source: devops interview</sub>

## 144. What is a health check in load balancing?

```text
Periodic probes (TCP, HTTP) to verify backend servers are healthy. Load balancers only route
traffic to healthy backends, automatically removing failed servers.
```

<sub>Source: devops interview</sub>

## 145. What is External DNS?

```text
A Kubernetes controller that automatically updates DNS records (Route 53, Cloudflare, etc.) when
Kubernetes Services and Ingresses are created.
```

<sub>Source: devops interview</sub>

## 146. What is an Application Load Balancer, and how does it work?

```text
An ALB (Layer 7) distributes incoming HTTP/HTTPS traffic across multiple targets (EC2, ECS tasks,
Lambda) based on content. It can route based on URL path (/api → backend, /static → different service),
hostname, HTTP headers, or query strings. Features: SSL termination, sticky sessions, health checks,
WebSocket support, authentication via Cognito. Unlike Classic LB (Layer 4), ALB understands HTTP and
enables sophisticated routing for microservices.
```

<sub>Source: devops interview1</sub>

## 147. What is a WAF (Web Application Firewall)?

```text
o Protects applications from web-based threats like SQL injection and XSS.
```

<sub>Source: devops over all/1785088617045</sub>

## 148. curl http://localhost:9090/api/v1/query?

```text
query=up
       – Run an instant query

   384.prometheus --query.lookback-delta=5m – Adjust
       query range

   385.prometheus --storage.tsdb.retention.time=15d –

Set data retention

386.prometheus --web.enable-lifecycle – Enable reload
   API

387.curl -X POST http://localhost:9090/-/reload –
   Reload configuration

388.systemctl restart prometheus – Restart Prometheus
   service

389.journalctl -u prometheus --no-pager – Check
   Prometheus logs

390.promtool check rules rules.yml –
   Validate recording rules

391.prometheus --storage.tsdb.max-block-duration=2h –
   Adjust block duration

392.prometheus --storage.tsdb.no-lockfile –
   Disable lockfile

393.prometheus --enable-feature=remote-write-receiver
   – Enable remote write

394.prometheus --web.enable-admin-api – Enable admin
   API

   395.promtool query instant http://localhost:9090 "up"
       – Query using promtool

   396.promtool tsdb analyze data/ – Analyze
       TSDB database

   397.curl http://localhost:9090/api/v1/rules – Show
       alerting rules

   398.prometheus --log.level=debug – Start
       Prometheus with debug logs

   399.promtool check-metrics metrics.prom – Validate
       metrics file

   400.prometheus --config.file=prometheus.yml
   --web.console.templates=console/ – Load custom web

       templates

Grafana Commands

   401.grafana-server --version – Check Grafana version

   402.systemctl start grafana-server – Start Grafana
       service

   403.systemctl stop grafana-server – Stop Grafana
       service

   404.systemctl restart grafana-server – Restart

Grafana

405.systemctl status grafana-server – Check
   Grafana status

406.grafana-cli plugins list – List installed plugins

407.grafana-cli plugins install grafana-clock-panel –
   Install a Grafana plugin

408.grafana-cli plugins update-all – Update all
   plugins

409.grafana-cli admin reset-admin-password
   newpassword – Reset admin password

410.curl http://localhost:3000/api/health – Check
   Grafana health

411.curl -u admin:admin
   http://localhost:3000/api/dashboards/home –
   Get home dashboard

412.grafana-cli plugins remove plugin-name – Remove a
   plugin

413.grafana-cli admin reset-admin-password newpass –
   Reset admin password

414.grafana-server -config /etc/grafana/grafana.ini –
   Start with custom config

415.curl -X GET http://localhost:3000/api/dashboards
   – List dashboards

416.curl -X POST
http://localhost:3000/api/dashboards/db -d

   '@dashboard.json' – Create dashboard

417.journalctl -u grafana-server --no-pager –
   Check logs

418.grafana-cli plugins install
grafana-simple-json-datasource – Install JSON data

   source

419.grafana-cli plugins update – Update Grafana
   plugins

420.systemctl enable grafana-server – Enable Grafana
   on startup

421.grafana-cli plugins update-all – Update all
   plugins

422.grafana-cli server restart – Restart Grafana

423.grafana-cli admin reset-admin-password

   mynewpassword – Reset password

   424.curl http://localhost:3000/api/org – Get
       organization details

   425.grafana-server --homepath /var/lib/grafana – Run
       Grafana with a specific path

ArgoCD Commands

   426.argocd version – Show ArgoCD CLI version

   427.argocd login my-argocd.com – Login to ArgoCD

   428.argocd app list – List all ArgoCD applications

   429.argocd app get my-app – Show details of an app

   430.argocd app sync my-app – Sync an application

   431.argocd app delete my-app – Delete an application

   432.argocd app rollback my-app 1 – Rollback
       an application

   433.argocd app history my-app – Show deployment
       history

   434.argocd app create my-app --repo

https://github.com/user/repo.git --path app –
   Create an application

435.argocd app update my-app --sync-policy automated
   – Enable auto-sync

436.argocd app set my-app --dest-server
   https://k8s-cluster – Set destination server

437.argocd app unset my-app --dest-server – Unset
   destination server

438.argocd repo list – List connected repositories

439.argocd repo add https://github.com/user/repo.git
   – Add a repository

440.argocd cluster list – List managed clusters

441.argocd cluster add my-cluster – Add a new cluster

442.argocd login my-argocd.com --username admin
--password pass – Login with credentials

443.argocd app diff my-app – Show differences in
   application

444.argocd proj list – List ArgoCD projects

445.argocd proj create my-project – Create a project

   446.argocd proj delete my-project – Delete a project
   447.argocd settings list – Show ArgoCD settings
   448.argocd account list – List user accounts
   449.argocd logout – Logout from ArgoCD
   450.argocd help – Show help for ArgoCD CLI

GitHub Actions

   451.gh workflow list – List all GitHub
       Actions workflows

   452.gh workflow run my-workflow.yml – Run a specific
       workflow

   453.gh run list – List all workflow runs
   454.gh run view <run_id> – View details of a workflow

       run
   455.gh run cancel <run_id> – Cancel a

       running workflow
   456.gh run rerun <run_id> – Rerun a failed workflow
   457.gh secret list – List GitHub repository secrets

   458.gh secret set MY_SECRET --body "value" – Set a
       secret in GitHub Actions

   459.gh variable list – List environment variables in
       GitHub Actions

   460.gh variable set MY_VAR --body "value" – Set an
       environment variable

GitLab CI/CD

   461.gitlab-runner register – Register a new GitLab
       runner

   462.gitlab-runner start – Start GitLab Runner

   463.gitlab-runner stop – Stop GitLab Runner

   464.gitlab-runner verify – Verify if runners are
       properly registered

465.gitlab-runner list –List all registered runners

466.gitlab-runner status– Show GitLab Runner status

467.gitlab-runner logs –View logs for GitLab
Runner CircleCI

   468.circleci config validate – Validate CircleCI

   Configuration

   469.circleci local execute -c .circleci/config.yml –
       Run pipeline locally

   470.circleci project list – List all projects in
       CircleCI

   471.circleci setup – Configure CircleCI for the first
       time

   472.circleci build – Run a build locally

   473.circleci config process .circleci/config.yml –
       Process CircleCI config

   474.circleci rerun <build_number> – Rerun a specific
       build

   475.circleci admin namespace list – List CircleCI
       namespaces

Security & Compliance (Trivy, Vault, Falco)

Trivy (Container Security Scanning)
   476.trivy image nginx:latest – Scan a container image

   477.trivy filesystem /path/to/dir – Scan a directory

   478.trivy repo https://github.com/user/repo – Scan a
       Git repository

   479.trivy k8s cluster – Scan a Kubernetes cluster

   480.trivy config . – Scan IaC configurations

Vault (Secrets Management)

   481.vault server -dev – Start Vault in development
       mode

   482.vault kv put secret/mysecret key=value – Store a
       secret

   483.vault kv get secret/mysecret – Retrieve a secret

   484.vault kv delete secret/mysecret – Delete a secret

   485.vault login <token> – Authenticate with Vault

Monitoring & Logging (Loki, ELK, Fluentd)

Loki (Log Aggregation)
   486.loki -config.file=loki-config.yml – Start Loki
       with config file

   487.curl -X GET

   http://localhost:3100/loki/api/v1/labels – Get
       available labels

   488.curl -X GET
       'http://localhost:3100/loki/api/v1/query?query={ap
       p

   ="nginx"}' – Query logs

ELK Stack (Elasticsearch, Logstash, Kibana)
```

<sub>Source: devops over all/DevOps 500+ Commands </sub>

## 149. curl -X GET "localhost:9200/_cat/indices?

```text
v" –
       List Elasticsearch indices

   490.curl -X POST "localhost:9200/logs/_doc/" -H
       "Content-Type: application/json" -d
       '{"message": "hello world"}' – Insert a log
       entry

   491.curl -X GET "localhost:9200/logs/_search" –
       Search logs

   492.systemctl start logstash – Start Logstash

   493.systemctl restart kibana – Restart Kibana

Fluentd (Log Forwarding)

   494.fluentd --config fluentd.conf – Start Fluentd
       with a specific config

   495.fluentd --dry-run --config fluentd.conf
       – Validate Fluentd config

Final Set of Essential Commands

   496.htop – Interactive process monitoring
   497.iftop – Monitor network bandwidth usage
   498.iotop – Monitor disk I/O usage
   499.nc -zv host 80 – Check if a port is open
   500.curl -I http://example.com – Fetch HTTP headers
```

<sub>Source: devops over all/DevOps 500+ Commands </sub>

## 150. Health Check Automation This script checks the health of multiple web servers by making HTTP requests. #!/bin/bash # Check if web servers are running for server in "server1" "server2" "server3"; do curl -s --head http://$server | head -n 1 | grep "HTTP/1.1 200 OK" > /dev/null if [ $?

```text
-ne 0 ]; then echo "$server is down" else echo "$server is up" fi done

19. Automated Cleanup of Temporary Files This script removes files older than 30 days from the /tmp directory to free up disk space. #!/bin/bash # Remove files older than 30 days in /tmp find /tmp -type f -mtime +30 -exec rm -f {} \;
20. Environment Variable Management This script sets environment variables from a .env file. #!/bin/bash # Set environment variables from a .env file export $(grep -v '^#' .env | xargs)
21. Server Reboot Automation

This script automatically reboots the server during off-hours (between 2 AM and 4 AM).
#!/bin/bash # Reboot server during off-hours if [ $(date +%H) -ge 2 ] && [ $(date +%H) -lt 4 ]; then sudo reboot fi
22. SSL Certificate Renewal This script renews SSL certificates using certbot and reloads the web server.
#!/bin/bash # Renew SSL certificates using certbot certbot renew systemctl reload nginx
23. Automatic Scaling of Containers This script checks the CPU usage of a Docker container and scales it based on usage. #!/bin/bash

# Check CPU usage of a Docker container and scale if necessary CPU_USAGE=$(docker stats --no-stream --format "{{.CPUPerc}}" my-container | sed 's/%//') if (( $(echo "$CPU_USAGE > 80" | bc -l) )); then docker-compose scale my-container=3 fi
24. Backup Verification This script verifies the integrity of backup files and reports any corrupted ones. #!/bin/bash
# Verify backup files integrity for backup in /backups/*.tar.gz; do if ! tar -tzf $backup > /dev/null 2>&1; then
echo "Backup $backup is corrupted" else echo "Backup $backup is valid" fi done

25. Automated Server Cleanup This script removes unused Docker images, containers, and volumes to save disk space. #!/bin/bash
# Remove unused Docker images, containers, and volumes docker system prune -af
26. Version Control Operations This script pulls the latest changes from a Git repository and creates a release tag. #!/bin/bash
# Pull latest changes from Git repository and create a release tag git pull origin main git tag -a v$(date +%Y%m%d%H%M%S) -m "Release $(date)" git push origin --tags
27. Application Deployment Rollback This script reverts to the previous Docker container image if a deployment fails.

#!/bin/bash
# Rollback to the previous Docker container image if deployment fails if [ $? -ne 0 ]; then docker-compose down docker-compose pull my-app:previous docker-compose up -d fi
28. Automated Log Collection This script collects logs from multiple servers and uploads them to an S3 bucket. #!/bin/bash
# Collect logs and upload them to an S3 bucket tar -czf /tmp/logs.tar.gz /var/log/* aws s3 cp /tmp/logs.tar.gz s3://my-log-bucket/logs/$(date +%Y%m%d%H%M%S).tar.gz
29. Security Patch Management

This script checks for available security patches and applies them automatically.
#!/bin/bash # Check and apply security patches sudo apt-get update sudo apt-get upgrade -y --only-upgrade
30. Custom Monitoring Scripts This script checks if a database service is running and restarts it if necessary.
#!/bin/bash # Check if a database service is running and restart it if necessary if ! systemctl is-active --quiet mysql; then systemctl restart mysql echo "MySQL service was down and has been restarted" else echo "MySQL service is running" fi

31. DNS Configuration Automation (Route 53) #!/bin/bash
# Variables ZONE_ID="your-hosted-zone-id" DOMAIN_NAME="your-domain.com" NEW_IP="your-new-ip-address"
# Update Route 53 DNS record aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch '{ "Changes": [
{ "Action": "UPSERT", "ResourceRecordSet": { "Name": "'$DOMAIN_NAME'", "Type": "A", "TTL": 60, "ResourceRecords": [
{ "Value": "'$NEW_IP'" }

] } } ] }'
32. Automated Code Linting and Formatting (ESLint and Prettier) #!/bin/bash # Run ESLint npx eslint . --fix
# Run Prettier npx prettier --write "**/*.js"
33. Automated API Testing (Using curl) #!/bin/bash
# API URL

API_URL="https://your-api-endpoint.com/endpoint"
# Make GET request and check for 200 OK response RESPONSE=$(curl --write-out "%{http_code}" --silent --output /dev/null $API_URL)
if [ $RESPONSE -eq 200 ]; then echo "API is up and running" else echo "API is down. Response code: $RESPONSE" fi
34. Container Image Scanning (Using Trivy) #!/bin/bash # Image to scan IMAGE_NAME="your-docker-image:latest"
# Run Trivy scan trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE_NAME if [ $? -eq 1 ]; then echo "Vulnerabilities found in image: $IMAGE_NAME"

exit 1 else echo "No vulnerabilities found in image: $IMAGE_NAME" fi
35. Disk Usage Monitoring and Alerts (Email Notification) #!/bin/bash # Disk usage threshold THRESHOLD=80
# Get current disk usage percentage DISK_USAGE=$(df / | grep / | awk '{ print $5 }' | sed 's/%//g')

36. Automated Load Testing (Using Apache Benchmark) #!/bin/bash # Target URL URL="https://your-application-url.com"
# Run Apache Benchmark with 1000 requests and 10 concurrent requests ab -n 1000 -c 10 $URL
37. Automated Email Reports (Server Health Report) #!/bin/bash
# Server Health Report REPORT=$(top -n 1 | head -n 10)
38. DNS Configuration Automation (Route 53)

Introduction: This script automates the process of updating DNS records in AWS Route 53 when the IP address of a server changes. It ensures that DNS records are updated dynamically when new servers are provisioned.
#!/bin/bash # Variables ZONE_ID="your-hosted-zone-id" DOMAIN_NAME="your-domain.com" NEW_IP="your-new-ip-address"
# Update Route 53 DNS record aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch '{ "Changes": [
{ "Action": "UPSERT", "ResourceRecordSet": { "Name": "'$DOMAIN_NAME'", "Type": "A", "TTL": 60, "ResourceRecords": [
{

"Value": "'$NEW_IP'" } ] } } ] }'
39. Automated Code Linting and Formatting (ESLint and Prettier)
Introduction: This script runs ESLint and Prettier to check and automatically format JavaScript code before deployment. It ensures code quality and consistency.
#!/bin/bash
# Run ESLint npx eslint . --fix
# Run Prettier npx prettier --write "**/*.js"

40. Automated API Testing (Using curl)
Introduction: This script automates the process of testing an API by sending HTTP requests and verifying the response status. It helps ensure that the API is functioning correctly. #!/bin/bash
# API URL API_URL="https://your-api-endpoint.com/endpoint"
# Make GET request and check for 200 OK response RESPONSE=$(curl --write-out "%{http_code}" --silent --output /dev/null $API_URL)
if [ $RESPONSE -eq 200 ]; then echo "API is up and running" else echo "API is down. Response code: $RESPONSE" fi
41. Container Image Scanning (Using Trivy)

Introduction: This script scans Docker images for known vulnerabilities using Trivy. It ensures that only secure images are deployed in production. #!/bin/bash
# Image to scan IMAGE_NAME="your-docker-image:latest"
# Run Trivy scan trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE_NAME if [ $? -eq 1 ]; then echo "Vulnerabilities found in image: $IMAGE_NAME" exit 1 else echo "No vulnerabilities found in image: $IMAGE_NAME" fi
42. Disk Usage Monitoring and Alerts (Email Notification)
Introduction: This script monitors disk usage and sends an alert via email if the disk usage exceeds a specified threshold. It helps in proactive monitoring of disk space. #!/bin/bash

# Disk usage threshold THRESHOLD=80
# Get current disk usage percentage DISK_USAGE=$(df / | grep / | awk '{ print $5 }' | sed 's/%//g')
43. Automated Load Testing (Using Apache Benchmark)
Introduction: This script runs load tests using Apache Benchmark (ab) to simulate traffic on an application. It helps measure the performance and scalability of the application. bash
#!/bin/bash

# Target URL URL="https://your-application-url.com"
# Run Apache Benchmark with 1000 requests and 10 concurrent requests ab -n 1000 -c 10 $URL
44. Automated Email Reports (Server Health Report)
Introduction: This script generates a server health report using system commands like top and sends it via email. It helps keep track of server performance and health. #!/bin/bash
# Server Health Report REPORT=$(top -n 1 | head -n 10)
45. Automating Documentation Generation (Using pdoc for Python)

Introduction: This script generates HTML documentation from Python code using pdoc. It helps automate the process of creating up-to-date documentation from the source code. #!/bin/bash
# Generate documentation using pdoc pdoc --html your-python-module --output-dir docs/
# Optionally, you can zip the generated docs zip -r docs.zip docs/
# List all cron jobs
crontab -l
# Edit cron jobs crontab -e
# Remove all cron jobs crontab -r
# Use a specific editor (e.g., nano)

EDITOR=nano crontab -e
# Cron Job Syntax # * * * * * command_to_execute #┬┬┬┬┬ #│││││ # │ │ │ │ └─── Day of the week (0-6, Sunday=0) # │ │ │ └───── Month (1-12 or JAN-DEC) # │ │ └─────── Day of the month (1-31) # │ └───────── Hour (0-23) # └─────────── Minute (0-59)
# Run a script every minute * * * * * /path/to/script.sh
# Run a script every 5 minutes */5 * * * * /path/to/script.sh
# Run a script every 10 minutes */10 * * * * /path/to/script.sh

# Run a script at midnight 0 0 * * * /path/to/script.sh
# Run a script every hour 0 * * * * /path/to/script.sh
# Run a script every 2 hours 0 */2 * * * /path/to/script.sh
# Run a script every Sunday at 3 AM 0 3 * * 0 /path/to/script.sh
# Run a script at 9 AM on the 1st of every month 0 9 1 * * /path/to/script.sh
# Run a script every Monday to Friday at 6 PM 0 18 * * 1-5 /path/to/script.sh
# Run a script on the first Monday of every month 0 9 * * 1 [ "$(date +\%d)" -le 7 ] && /path/to/script.sh

# Run a script on specific dates (e.g., 1st and 15th of the month) 0 12 1,15 * * /path/to/script.sh
# Run a script between 9 AM and 5 PM, every hour 0 9-17 * * * /path/to/script.sh
# Run a script every reboot @reboot /path/to/script.sh
# Run a script daily at midnight @daily /path/to/script.sh
# Run a script weekly at midnight on Sunday @weekly /path/to/script.sh
# Run a script monthly at midnight on the 1st @monthly /path/to/script.sh
# Run a script yearly at midnight on January 1st @yearly /path/to/script.sh

# Redirect cron job output to a log file 0 0 * * * /path/to/script.sh >> /var/log/script.log 2>&1
# Run a job only if the previous instance is not running 0 * * * * flock -n /tmp/job.lock /path/to/script.sh
# Run a script with a random delay (0-59 minutes) RANDOM_DELAY=$((RANDOM % 60)) && sleep $RANDOM_DELAY && /path/to/script.sh
# Run a script with environment variables SHELL=/bin/bash PATH=/usr/local/bin:/usr/bin:/bin 0 5 * * * /path/to/script.sh
# Check cron logs (Ubuntu/Debian) grep CRON /var/log/syslog
# Check cron logs (Red Hat/CentOS) grep CRON /var/log/cron
# Restart cron service (Linux)

sudo systemctl restart cron
# Check if cron service is running sudo systemctl status cron
Python Python Basics
● Run a script: python script.py ● Start interactive mode: python ● Check Python version: python --version ● Install a package: pip install package_name Create a virtual environment:  python -m venv venv source venv/bin/activate # On Linux/macOS venv\Scripts\activate # On Windows ● Deactivate virtual environment: deactivate
1. File Operations
● Read a file: python with open('file.txt', 'r') as file: content = file.read() print(content)

● Write to a file: python with open('output.txt', 'w') as file: file.write('Hello, DevOps!')
2. Environment Variables
● Get an environment variable: python import os db_user = os.getenv('DB_USER') print(db_user)
● Set an environment variable: python import os os.environ['NEW_VAR'] = 'value'
3. Subprocess Management
● Run shell commands: python import subprocess result = subprocess.run(['ls', '-l'], capture_output=True, text=True) print(result.stdout)

4. API Requests
● Make a GET request: python import requests response = requests.get('https://api.example.com/data') print(response.json())
5. JSON Handling
● Read JSON from a file: python import json with open('data.json', 'r') as file: data = json.load(file) print(d
...
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 151. Networking, Ports & Load Balancing

```text
● Networking Basics ● Ports ● Nginx (Reverse Proxy & Load Balancing) ● Apache (reverse proxy, load balancing) ● HAProxy (Load Balancing) ● Kubernetes Ingress Controller (For Managing External Traffic) ● Practical Examples: Docker for Nginx, Apache, HAProxy, and Kubernetes
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 152. We have two backend servers running a Python Flask application, and we want Nginx to act as a Reverse Proxy and Load Balancer.

```text
Step 1 Create Two Backend Servers (Flask)
Create a directory for the project
mkdir nginx-loadbalancer && cd nginx-loadbalancer

server1.py (Backend Server 1)
from flask import Flask
app = Flask( name )

@app.route('/')
def home():

   return "Hello from Server 1"

if name == ' main ':
   app.run(host='0.0.0.0', port=5000)

server2.py (Backend Server 2)
from flask import Flask
app = Flask( name )

@app.route('/')
def home():

   return "Hello from Server 2"

if name == ' main ':
   app.run(host='0.0.0.0', port=5000)

Step 2 Create a Dockerfile for Backend Servers
Dockerfile
FROM python:3.9
WORKDIR /app
COPY server1.py /app/
RUN pip install flask
CMD ["python", "server1.py"]

For server2.py, create another Dockerfile and replace server1.py with
server2.py
Step 3 Create an Nginx Configuration File
nginx.conf
nginx
events {}

http {
   upstream backend_servers {
      server server1:5000;
      server server2:5000;
   }
   server {
      listen 80;
      server_name localhost;

      location / {
         proxy_pass http://backend_servers;
         proxy_set_header Host $host;
         proxy_set_header X-Real-IP $remote_addr;
         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

      }
   }
}
Step 4 Create a Docker Compose File
docker-compose.yml
version: '3'
services:
 server1:

 build: .
 container_name: server1
 ports:

   - "5001:5000"

server2:
 build: .
 container_name: server2
 ports:

   - "5002:5000"

nginx:
 image: nginx:latest
 container_name: nginx_proxy
 ports:

   - "80:80"
 volumes:
   - ./nginx.conf:/etc/nginx/nginx.conf
 depends_on:

   - server1
   - server2

Step 5 Run the Containers
docker-compose up --build

Step 6 Test Load Balancing
Run the following command
curl http://localhost

Expected Output (requests will alternate)
Hello from Server 1
Hello from Server 2
Hello from Server 1
Hello from Server 2

2 Apache Reverse Proxy & Load Balancer (With Docker)
Step 1 Create Apache Configuration File
apache.conf
<VirtualHost *:80>

   ServerName localhost

   <Proxy "balancer://mycluster">
      BalancerMember "http://server1:5000"

      BalancerMember "http://server2:5000"
   </Proxy>

   ProxyPass "/" "balancer://mycluster/"
   ProxyPassReverse "/" "balancer://mycluster/"
</VirtualHost>

Step 2 Create docker-compose.yml for Apache
version: '3'
services:
 server1:

   build: .
   container_name: server1
   ports:

    - "5001:5000"

 server2:
   build: .
   container_name: server2
   ports:

    - "5002:5000"

 apache:
   image: httpd:latest
   container_name: apache_proxy
   ports:

    - "80:80"
   volumes:
    - ./apache.conf:/usr/local/apache2/conf/httpd.conf
   depends_on:

    - server1
    - server2

Step 3 Run Apache Proxy
docker-compose up --build

3 HAProxy Load Balancer (With Docker)
Step 1 Create HAProxy Configuration File
haproxy.cfg
frontend http_front

   bind *:80
   default_backend backend_servers

backend backend_servers
   balance roundrobin
   server server1 server1:5000 check
   server server2 server2:5000 check

Step 2 Create docker-compose.yml for HAProxy
version: '3'
services:
 server1:

   build: .
   container_name: server1
   ports:

    - "5001:5000"

 server2:
   build: .
   container_name: server2
   ports:

    - "5002:5000"

 haproxy:

   image: haproxy:latest
   container_name: haproxy_loadbalancer
   ports:

    - "80:80"
   volumes:
    - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg
   depends_on:

    - server1
    - server2

Step 3 Run HAProxy
docker-compose up --build

4. Kubernetes Ingress Controller
Step 1 Deploy Nginx Ingress Controller
kubectl apply -f
https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/pro
vider/cloud/deploy.

Step 2 Create Ingress Resource
ingress.

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
 name: my-ingress
spec:
 rules:

   - host: example.com
    http:
      paths:
       - path: /
         pathType: Prefix
         backend:
         service:
            name: my-service
            port:
             number: 80

Step 3 Apply Ingress
kubectl apply -f ingress.

Comparison Table

Nginx: Reverse Proxy (forwards requests to backend servers), Load Balancing
(distributes traffic across servers)
Apache: Reverse Proxy (similar to Nginx), Load Balancing (balances traffic using
a balancer)
HAProxy: Load Balancing (efficient traffic handling)
Kubernetes Ingress: Traffic Routing (manages external traffic in Kubernetes)

10. Database Cheat Sheet

Databases are essential for CI/CD pipelines, monitoring, logging, and cloud
automation. DevOps engineers interact with databases to store configurations,
manage infrastructure state, and automate deployments. This guide covers SQL,
NoSQL, and cloud databases with relevant DevOps commands and use cases.

Database Automation for DevOps

Why Automate Databases in DevOps?

✔ Eliminate manual work in database provisioning, backup, and monitoring
✔ Ensure consistency across environments (dev, staging, production)
✔ Reduce downtime with automated backups and performance monitoring
✔ Enable CI/CD pipelines to manage database migrations

1. SQL Databases (MySQL, PostgreSQL, MariaDB)
1. SQL Databases (MySQL, PostgreSQL, MariaDB)
Database Management
SHOW DATABASES; → List databases

CREATE DATABASE db_name; → Create a database
DROP DATABASE db_name; → Delete a database
USE db_name; → Select a database

User Management
CREATE USER 'devops'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON db_name.* TO 'devops'@'localhost';

Table & Data Operations
SHOW TABLES; → List tables
SELECT * FROM users;

Backup & Restore
mysqldump -u root -p db_name > backup.sql
mysql -u root -p db_name < backup.sql

2. NoSQL Databases

MongoDB
show dbs; → List databases
use mydb; → Select a database
db.createCollection("users"); → Create a collection
db.users.insertOne({name: "Alice"}); → Insert data
mongodump --out /backup/ → Backup

Redis
SET key "value"; → Store a key
GET key; → Retrieve value
DEL key; → Delete key

Cassandra (CQL)
CREATE KEYSPACE mykeyspace WITH replication = {'class': 'SimpleStrategy',
'replication_factor': 1};
CREATE TABLE users (id UUID PRIMARY KEY, name TEXT);

3. Database Automation
Terraform for AWS RDS
resource "aws_db_instance" "default" {
 identifier = "devops-db"
 engine = "mysql"
 instance_class = "db.t3.micro"
 allocated_storage = 20
}

Docker Database Containers
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root -p 3306:3306
mysql
docker run -d --name postgres -e POSTGRES_PASSWORD=root -p 5432:5432
postgres

Automating MySQL with Ansible
yaml
- name: Install MySQL
 hosts: db_servers
 become: yes
 tasks:

   - name: Install MySQL

    apt: name=mysql-server state=present
   - name: Create Database

    mysql_db: name=devops_db state=present

Jenkins Pipeline for Database Backup
groovy
pipeline {

   agent any
   stages {

      stage('Backup') {
         steps { sh 'mysqldump -u root -p$MYSQL_ROOT_PASSWORD db >

/backup/db.sql' }
      }
      stage('Restore') {
         steps { sh 'mysql -u root -p$MYSQL_ROOT_PASSWORD db <

/backup/db.sql' }
      }

   }
}

Database Monitoring (MySQL + Prometheus & Grafana)

wget
https://github.com/prometheus/mysqld_exporter/releases/download/v0.14.0/mysql
d_exporter.tar.gz
tar xvf mysqld_exporter.tar.gz && mv mysqld_exporter /usr/local/bin/
mysqld_exporter --config.my-cnf=/etc/.my.cnf &

4. Deploying MongoDB with Docker Compose
yaml
version: '3.8'
services:
 mongo:

   image: mongo
   container_name: mongodb
   environment:

    MONGO_INITDB_ROOT_USERNAME: admin
    MONGO_INITDB_ROOT_PASSWORD: DevOps@123
   ports:
    - "27017:27017"

11. Storage Cheat Sheet

1. Storage Types in DevOps
✔ Block Storage – Used for databases, VMs, containers (e.g., EBS, Cinder)
✔ File Storage – Used for shared access & persistence (e.g., NFS, EFS)
✔ Object Storage – Used for backups, logs, and media (e.g., S3, MinIO)

# Disk Management (Linux)
lsblk # List disks and partitions
fdisk -l # List disk partitions
df -h # Show disk usage
du -sh /path/to/directory # Check disk space usage
mount /dev/sdb1 /mnt # Mount a disk
umount /mnt # Unmount a disk
mkfs.ext4 /dev/sdb1 # Format a disk
df -Th # Check filesystem usage
smartctl -a /dev/sdb # Check disk health

# AWS S3
aws s3 ls # List all S3 buckets
aws s3 cp file.txt s3://mybucket/ # Upload a file to S3
aws s3 cp s3://mybucket/file.txt . # Download a file from S3
aws s3 sync /local/path s3://mybucket/ # Sync local directory to S3

# Azure Blob Storage
az storage account list # List all storage accounts
az storage blob upload --container-name mycontainer --file file.txt --name file.txt

# Upload a file to Azure Blob
az storage blob download --container-name mycontainer --name file.txt --file
file.txt # Download a file from Azure Blob

# Google Cloud Storage (GCS)
gsutil ls # List GCS buckets
gsutil cp file.txt gs://mybucket/ # Upload a file to GCS
gsutil cp gs://mybucket/file.txt . # Download a file from GCS

# Linux Storage Monitoring
iotop # Monitor disk usage in real-time
iostat -x 1 # Check disk performance

# Linux Backup
rsync -av --delete /source/ /backup/ # Backup using rsync

# AWS Backup
aws s3 sync /data s3://backup-bucket/ # Backup data to AWS S3

# Azure Backup
az storage blob upload-batch --destination mycontainer --source /data # Backup
data to Azure Blob

YAML Configurations:

Persistent Volume (PV)
yaml
apiVersion: v1
kind: PersistentVolume
metadata:
 name: my-pv
spec:
 capacity:

   storage: 10Gi
 accessModes:
   - ReadWriteOnce
 persistentVolumeReclaimPolicy: Retain
 hostPath:
   path: "/mnt/data"

Persistent Volume Claim (PVC)
yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: my-pvc
spec:
accessModes:

   - ReadWriteOnce
 resources:
   requests:

    storage: 5Gi

Pod with Persistent Volume
yaml
apiVersion: v1
kind: Pod
metadata:
 name: storage-pod
spec:
 containers:

   - name: app
    image: nginx
    volumeMounts:
      - mountPath: "/usr/share/nginx/html"
       name: storage-volume

 volumes:
   - name: storage-volume

    persistentVolumeClaim:
    claimName: my-pvc

Terraform Configurations:
AWS S3 Bucket
provider "aws" {
region = "us-east-1"
}
resource "aws_s3_bucket" "devops_bucket" {
 bucket = "devops-backup-bucket"
 acl = "private"
}
output "bucket_name" {
 value = aws_s3_bucket.devops_bucket.id

}
Azure Storage Account

provider "azurerm" {

   features {}

}

resource "azurerm_storage_account" "example" {

   name          = "devopsstorageacc"

   resource_group_name = "devops-rg"

   location      = "East US"

   account_tier       = "Standard"

   account_replication_type = "LRS"

}

12. Helm Chart
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 153. Automated API Testing (Using curl)

```text
Introduction: This script automates the process of testing an API by sending
HTTP requests and verifying the response status. It helps ensure that the API is
functioning correctly.
#!/bin/bash

# API URL
API_URL="https://your-api-endpoint.com/endpoint"

# Make GET request and check for 200 OK response
RESPONSE=$(curl --write-out "%{http_code}" --silent --output /dev/null
$API_URL)

if [ $RESPONSE -eq 200 ]; then
echo "API is up and running"
else
 echo "API is down. Response code: $RESPONSE"

fi
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 154. Network Troubleshooting and Analysis

```text
● traceroute: Track packet route.
    traceroute google.com # Show hops to google.com
● netstat: View network connections, routing tables, and more.
    netstat -tuln # Show active listening ports with protocol info
● ss: Display socket statistics (modern alternative to netstat).
    ss -tuln # Show active listening ports
● iptables: Manage firewall rules.
    sudo iptables -L # List current iptables rules
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 155. Networking Utilities

```text
● arp: Show or modify the IP-to-MAC address mappings.
    arp -a # Display all IP-MAC mappings
● nc (netcat): Network tool for debugging and investigation.
    nc -zv example.com 80 # Test if a specific port is open
● nmap: Network scanner to discover hosts and services.
    nmap -sP 192.168.1.0/24 # Scan all hosts on a subnet
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 156. Using requests for HTTP Requests

```text
● Making a GET and POST request:
    python

    import requests

    # GET request
    response = requests.get('https://api.example.com/data')
    print(response.json())

    # POST request
    data = {'key': 'value'}
    response = requests.post('https://api.example.com/data', json=data)
    print(response.json())
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 157. Creating a Basic Web Server with http.server

```text
● Simple HTTP server to serve files:
    python

    from http.server import SimpleHTTPRequestHandler, HTTPServer

    PORT = 8000
    handler = SimpleHTTPRequestHandler

    with HTTPServer(('', PORT), handler) as httpd:
       print(f'Serving on port {PORT}')
       httpd.serve_forever()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 158. Using http.client for Low-Level HTTP Requests

```text
● Make a raw HTTP GET request:
    python
    import http.client
    conn.request("GET", "/")
    response = conn.getresponse()
    print(response.status, response.reason)
    data = response.read()
    conn.close()
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 159. Network Monitoring with scapy

```text
● Packet sniffing using scapy:
    python
    from scapy.all import sniff
    def packet_callback(packet):
       print(packet.summary())
    sniff(prn=packet_callback, count=10)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 160. Automating Certificate Renewal with certbot

```text
● Script to renew Let's Encrypt certificates:
   python
   import subprocess
   # Renew certificates
   subprocess.run(['certbot', 'renew'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 161. Container Networking

```text
• CNI (Flannel, Calico) creates a virtual network.
• Pod IPs communicate via overlay networks.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 162. Host Network

```text
What is it?
Container uses host's own network stack. No port mapping required.

 Example:

docker run --rm --network host nginx

Nginx will be accessible on port 80 directly from the host.

When?
You want zero overhead.
Performance-sensitive apps (like gaming servers, media).
But no isolation between host & container.
```

<sub>Source: docker/Docker Complete Notes for Interview; docker/Docker_Interview_Questions_Combined</sub>

## 163. Macvlan Networking

```text
This mode allows a container to appear on the network as a physical
host rather than as a container.

1. Bridge Networking

Advantages:
Isolation: Each container gets its own IP; traffic goes through NAT,
isolating containers from the host.
Default mode: Automatically set up by Docker (no extra config).
Custom bridges allow better control (e.g., user-defined DNS, names).

Disadvantages:
Slight overhead: NAT introduces performance overhead.
Limited cross-host communication: Cannot communicate across
different hosts.
Manual port mapping: Needed for external access.

Use Case:
Default choice for most standalone containers.
Ideal for local development or when network isolation is important.

2. Host Networking

Advantages:
Performance: No network translation layer — direct access to host
network.
Low latency: Suitable for performance-sensitive applications.
No port mapping needed: Services are exposed directly on host ports.

Disadvantages:
No isolation: Containers share the host’s network namespace.
Port conflicts: Containers can’t use the same ports simultaneously.
Security: More risk, as containers access the host’s full network stack.

Use Case:
When maximum performance is needed (e.g., media streaming,
monitoring agents).
For trusted environments (e.g., internal tools on a secure host).

3. Overlay Networking (used with Docker Swarm or Kubernetes)

Advantages:
Cross-host communication: Containers can talk across multiple
Docker hosts.
Built-in encryption: Secure communication between nodes.
Service discovery: Integrated with Swarm’s DNS-based discovery.

Disadvantages:
Complex setup: Requires Docker Swarm or orchestrators like
Kubernetes.
More overhead: Due to encapsulation and routing layers.
Debugging is harder: Networking issues can be harder to trace.

Use Case:
For distributed applications in multi-host setups.
When using Docker Swarm or Kubernetes for container orchestration.
Scalable microservices applications.

What is eth0?
eth0 is the name of the primary Ethernet interface on a Linux system.
It represents the first physical network interface card (NIC) — like
your main network adapter.
Through eth0, your system connects to the LAN, gets IP addresses via
DHCP/static, and accesses the internet.

What is docker0?
docker0 is a virtual bridge automatically created by Docker on the
host.
It acts like a software switch.
It connects your containers together and allows them to talk to each
other internally.
It typically has an IP like 172.17.0.1.

Docker Netwoking Commands :
1. docker network ls: Lists all Docker networks, including their ID,
name, driver, and scope (local or global).

2. docker network inspect <network_name | network_id>: Displays
detailed information about a specific network, including its
configuration, connected containers, and IPAM settings.

3. docker network create [OPTIONS] <network_name>: Creates a
new network. Options can include specifying the driver, IPAM settings,
and other configuration details.

4. docker network connect [OPTIONS] <network_name>
<container_name | container_id>: Connects a container to a network.

5. docker network disconnect [OPTIONS] <network_name>
<container_name | container_id>: Disconnects a container from a
network.

6. docker network rm <network_name | network_id>: Removes one
or more networks.

7. docker network prune: Removes all unused networks. This
command is useful for cleaning up your environment.

                       DOCKER VOLUME

Problem Statement:
It is a very common requirement to persist the data in a Docker
container beyond the lifetime of the container. However, the file
system
of a Docker container is deleted/removed when the container dies.
Solution
There are 2 different ways how docker solves this problem.
1. Volumes
2. Bind Directory on a host as a Mount
Volumes
Volumes aims to solve the same problem by providing a way to store
data on the host file system, separate from the container's file system,
so that the data can persist even if the container is deleted and
recreated.

Volumes can be created and managed using the docker volume
command. You can create a new volume using the following

command:
docker volume create <volume_name>

Once a volume is created, you can mount it to a container using the -v
or --mount option when running a docker run command.
For example:

docker run -it -v <volume_name>:/data <image_name> /bin/bash

This command will mount the volume <volume_name> to the /data
directory in the container. Any data written to the /data directory
inside the container will be persisted in the volume on the host file
system.
Bind Directory on a host as a Mount
Bind mounts also aims to solve the same problem but in a complete
different way.
Using this way, user can mount a directory from the host file system
into a container. Bind mounts have the same behavior as volumes, but
are specified using a host path instead of a volume name.
For example,
docker run -it -v <host_path>:<container_path> <image_name>
/bin/bash

Key Differences between Volumes and Bind Directory on a host as a
Mount

Volumes are managed, created, mounted and deleted using the
Docker API. However, Volumes are more flexible than bind mounts, as
they can be managed and backed up separately from the host file
system, and can be moved between containers and hosts.

In a nutshell, Bind Directory on a host as a Mount are appropriate for
simple use cases where you need to mount a directory from the host
file system into
a container, while volumes are better suited for more complex use
cases where you need more control over the data being persisted
in the container.

What is Docker?

   → Docker is a open-source platform that allows you to
      build ,ship ,and run applications inside containers.

      • A container is a lightweight, standalone and portable
          environment that include everything your application
          needs to run --> like code, runtime, librraies and
          dependencies.

      • With docker, developers can ensure their applications
          runs the same way everywhere – whether on their laptop,
          a testing server or in the cloud.

      • It solves the problem of “It works on my machine” ,
          because containers carry all dependencies with them.

In Short

   • Docker = Platform to create and manage containers.
   • Container = Small, portable environment to run

      applications with all dependencies.

                 Restart Policy

In Docker, when we talk about policy, it usually refers to the
restart policies of containers.
These policies define what should happen to a container when it
stops, crashes, or when Docker itself restarts.
Types of restart Policy

   1. No (default)
   2. Always
   3. On-failure
   4. Unless-stopped

Always policy:- If container manual is off and always

policy is set to on then container will only start
when "docker daemon restart"

Command-->

docker container run –d –-restart always httpd

Unless-stopped:- If a container is down due to an

error and has an Unless-stopped policy, it will only
restart when you "restart docker daemon"

Command -->

docker container run –d –-restart unless-stopped
httpd

On-failure:- When a container shuts down due to an

error and has a no-failure policy, the container will
restart itself.
Command -->
Docker container run –d –-restart on-failure httpd

Max Retry in on-failure Policy (English)

When you use the on-failure restart policy in Docker,
you can set a maximum retry count.

   • This tells Docker how many times it should try to
      restart a failed container before giving up.

   • If the container keeps failing and reaches the
      retry limit, Docker will stop trying.

docker run -d --restart=on-failure:5 myapp

                              Always Policy

Unless-stopped policy
      On –failure police

                     Port Mapping

   → Every Docker container has its own network namespace
      (like a mini-computer).

   → By default, services inside a container are not accessible
      from outside the host machine.

   → Port Mapping is the process of exposing a container’s
      internal port to the host machine’s port so that external
      users can access it.

It uses the -p or --publish option:-

docker container run –d –p <host port>:<container port> httpd

                        Networking

Docker networking is how containers communicate with each
other, with the host machine, and with the outside world
(internet).

When Docker is installed, it creates some default networks.
Containers can be attached to these networks depending on
how you want them to communicate.

Default Docker Networks

   1. bridge (default)
          a. If you run a container without specifying a network, it
             connects to the bridge network.
          b. Containers on the same bridge network can
             communicate using IP addresses.
          c. You can also create your own user-defined bridge for
             name-based communication.

   2. host
          a. Removes the isolation between the container and the
             host network.
          b. Container uses the host’s network directly.
          c. Example: If container exposes port 80, it will be
             directly available on host port 80.

  3. none

          a. Completely isolates the container from all networks.
          b. No internet, no container-to-container

             communication.

How Containers Communicate

   • Container ↔ Container (same bridge network) → via
      container name or IP.

   • Container ↔ Host → via port mapping (-p
      hostPort:containerPort).

   • Container ↔ Internet → via NAT (Network Address
      Translation) on the host.

Command -->
docker network ls

Create a network-->
docker network create – -driver bridge network
name

Docker network create – -driver bridge – -subnet 198.68.0.0/16
mynetwork

Craete a container in our custom network

docker container inspect container name

                       Volume

   → By default, anything you save inside a container is
      temporary.

   → If the container is deleted, all data inside it is lost.

   → Volumes are Docker’s way to store data permanently
      (persistent storage).

A Docker Volume is a storage location outside the container’s
filesystem but managed by Docker.
This way, data remains safe even if the container is removed or
recreated.

Why Use Volumes?

   1. Data Persistence → Data won’t be lost if the container is
      deleted.

   2. Sharing Data → Multiple containers can share the same
      volume.

   3. Performance → Better than bind mounts for production
      workloads.

Types of volume:-
1 Bind volume
2 Local Mount/ Volume mount

Bind Mount:-

   → A Bind Mount directly connects a host machine’s
      directory/file to a container’s directory.

   → This means whatever changes you make inside the
      container will reflect on the host, and vice versa.

   → It’s different from a Volume because:
   → Volumes are managed by Docker (stored in

      /var/lib/docker/volumes/...)
   → Bind mounts are managed by you (stored anywhere on your

      host).

Command :-
docker container run –d –p 80:80 –v
/directory_name:/usr/local/apache2/htdocs

                       Local mount
Create a Volume
Command:-
docker volume create my-vol

                 Docker Image

   → A Docker Image is a blueprint (template) used to create
      Docker containers.

   → It contains:
   → Application code
   → Dependencies (libraries, packages)
   → Configuration files
   → Environment settings
   → You can think of an image like a snapshot or read-only

      template.
   → When you run an image → it becomes a container.

Docker pull nginx

Types of Image Creation

1 Commit Method

2 Dockerfile Method

Commit mehtod:-

   → The docker commit command is used to create a new
      image from an existing container.

   → This is helpful when you:
   → Run a container
   → Make changes inside it (install packages, edit files,

     
...
```

<sub>Source: docker/Docker Complete Notes for Interview; docker/Docker_Interview_Questions_Combined</sub>

## 164. What is Macvlan network, and when would you use it?

```text
- Macvlan allows assigning unique MAC addresses to
containers, useful for integrating with physical
networks.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 165. How do you troubleshoot network connectivity

```text
inside a Docker container?

  - Use ping, nslookup, traceroute, or curl inside
the container.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 166. How do you create a user-defined bridge network?

```text
○ docker network create mynetwork
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 167. How can you assign a static IP address to a network interface in Linux?

```text
You can edit the network configuration file in `/etc/netplan/` (Ubuntu) or `/etc/sysconfig/network-

scripts/` (CentOS) to set a static IP address.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 168. How can you configure a network interface to use a static IP address permanently?

```text
You can edit the network configuration file (e.g., `/etc/network/interfaces` on Debian/Ubuntu) and

set the static IP address details.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 169. How can you check the network connectivity to a remote server in Linux using the `ping` command?

```text
You can use the `ping` command followed by the IP address or hostname of the remote server:
ping remote_server_ip_or_hostname
```

<sub>Source: linux////Linux Interview Question///</sub>

## 170. How can you find the IP address of a website using the `nslookup` command?

```text
You can use the `nslookup` command followed by the website domain:
nslookup example.com
```

<sub>Source: linux////Linux Interview Question///</sub>

## 171. How can you check the network connectivity to a host using the `ping` command?

```text
You can use the `ping` command followed by the IP address or hostname:
ping google.com
```

<sub>Source: linux////Linux Interview Question///</sub>

## 172. How can you view the current IP address assigned to a network interface using the `ip` command?

```text
You can use the `ip` command with the `address` option:
ip address show eth0
```

<sub>Source: linux////Linux Interview Question///</sub>

## 173. How do you view the IP addresses assigned to all network interfaces using the `ip` command?

```text
You can use the `ip addr` command:
ip addr show
```

<sub>Source: linux////Linux Interview Question///</sub>

## 174. How can you display detailed information about active network connections and listening ports?

```text
You can use the `ss` command:
ss -tuln
```

<sub>Source: linux////Linux Interview Question///</sub>

## 175. Network interface down

```text
Check interface status, bring it up using ip link set, verify IP, then test with ping.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 176. Service running but port not accessible

```text
Verify listening ports using ss or netstat, check firewall rules and service config.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 177. DNS resolution not working

```text
Check /etc/resolv.conf, DNS server reachability, and /etc/nsswitch.conf.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 178. Intermittent network drops

```text
Check dmesg, system logs, interface errors, and use ping or mtr.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 179. Application Port Not Listening

```text
Situation: Nginx is running but website is unreachable.

Solution (commands):

   sudo ss -tulpn | grep -E ':80|:443'
   curl -I http://localhost
   sudo systemctl status nginx
   sudo nginx -t
   sudo firewall-cmd --list-all
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 180. Firewall Blocking Traffic

```text
Situation: App accessible locally but not externally.
Solution (commands):

   sudo firewall-cmd --list-ports
   sudo firewall-cmd --add-port=8080/tcp --permanent
   sudo firewall-cmd --reload
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 181. SSL Certificate Expired

```text
Situation: HTTPS warning due to expired cert.
Solution (commands):

   openssl s_client -connect example.com:443 -servername example.com | openssl
   x509 -noout -dates
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 182. Network Connectivity Issue

```text
Situation: Ping to internal server fails.

Solution (commands):

   ping -c 4 <ip>
   ip a
   ip route
   sudo systemctl status NetworkManager
   sudo nmcli dev status
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 183. Access: http://<IP>:80

```text
•••••• Process Management  Description
                       List all processes
Command                Find specific process
ps -ef                 Detailed process list
ps -ef | grep <name>   Real-time process monitor
ps aux                 Request process to stop (SIGTERM)
top                    Force kill process (SIGKILL)
kill <PID>             Kill all processes by name
kill -9 <PID>          Move process to background
killall <name>         Bring process to foreground
bg                     List background jobs
fg
jobs

Concepts:
• PID: Process ID
• PPID: Parent Process ID
• Foreground: Blocks terminal until complete
• Background: Runs without blocking (command &)

•••••• Network Management  Description
                       Show listening ports
Command                Modern alternative to netstat
netstat -lntp          Show IP addresses
ss -tulpn              Show routing table
ip addr                Test connectivity
ip route               Show route to host
ping <host>            DNS lookup
traceroute <host>      Test HTTP connection
nslookup <domain>      Download file
curl <URL>
wget <URL>

Common Ports:
• SSH: 22 | HTTP: 80 | HTTPS: 443 | MySQL: 3306 | PostgreSQL: 5432

•••••• Disk & System Management     Description
                                Disk space usage (human-readable)
Command                         Directory size
df -h                           Size of all items
du -sh <dir>                    Memory usage
du -sh *                        System uptime and load
free -h                         List block devices
uptime                          Show mounted filesystems
lsblk                           List disk partitions
mount
fdisk -l

•••••• Important Linux Directories  Purpose

Directory                       Root directory - top of hierarchy
/                               User home directories
/home                           Root user home
/root                           System configuration files
/etc                            System and application logs
/var/log                        User programs
/usr/bin                        Temporary files (cleared on reboot)
/tmp                            Optional/third-party software
/opt                            Device files
/dev                            Process information
/proc

✅ Best Practices & Tips

Security:
• Never use 777 permissions in production
• Always use key-based authentication for SSH
• Keep private keys secure and never share
• Regularly update packages: dnf update
• Use sudo instead of logging in as root
• Only open necessary ports in Security Groups

Operational:
• Use ls -ltr to see most recent files/logs
• Use tail -f for real-time log monitoring
• Test SSH config before restarting: sshd -t
• Always backup before making changes
• Use grep to filter large outputs
• Document your changes and procedures

Troubleshooting:
• Check logs first: /var/log/messages, /var/log/secure
• Use systemctl status <service> to debug services
• Verify permissions with ls -l
• Check disk space with df -h
• Use netstat -lntp to verify ports

⚡ Quick Command Reference  Common Commands
                           pwd, cd, ls -ltr, cd .., cd ~
Category                   touch, cat, vim, rm, cp, mv
Navigation                 grep, find, awk, cut
Files                      useradd, passwd, usermod, sudo su
Search                     chmod, chown
Users                      dnf install/remove/update
Permissions                systemctl start/stop/status/enable
Packages                   ps -ef, top, kill, kill -9
Services                   netstat -lntp, ping, curl
Processes                  df -h, du -sh, free -h
Network                    ssh -i <key> user@ip
Disk                       tail -f /var/log/messages
SSH
Logs

                     Thank You! ••••••

 I hope this cheat sheet helps you in your DevOps journey!
 Feel free to share this with others who might find it useful.
Connect with me on LinkedIn for more DevOps content!

                 Happy Learning! ••••••
```

<sub>Source: linux/Linux command cheat sheet</sub>

## 184. Network Information Service (NIS)

```text
NIS can have only one authoritative server where the original data files are kept

This authoritative server is called the master NIS server. If your organization is large enough, you
may need to distribute the load across more than one machine. This can be done by setting up
one or more secondary (slave) NIS servers.

þÿecho NISDOMAIN=nis.example.org >> /etc/sysconfig/network

ypserv

This daemon runs on the NIS server. It listens for queries from clients and responds with answers
to those queries.

ypxfrd

This daemon is used for propagating and transferring the NIS databases to slave servers.
ypbind
This is the client-side component of NIS. It is responsible for finding an NIS server to be queried
for information. The ypbind daemon binds NIS clients
to an NIS domain. It must be running on any machines running NIS client programs.
```

<sub>Source: linux/inux interview q</sub>

## 185. Increase the local port range, by default the port range is small?

```text
þÿ#echo 1024 65535 3 > /proc/sys/net/ipv4/ip_local_port_rangeThis can also be done using sysctl
command

þÿ#sysctl -w net.ipv4.ip_local_port_range= 1024 65535
Append the below line in the /etc/sysctl.conf file
net.ipv4.ip_local_port_range = 1024 61000
After making the above change run the below command for changes to reflect, loads the sysctl
settings
þÿ#sysctl p
```

<sub>Source: linux/inux interview q</sub>

## 186. Disable packet_forwarding(routing)?

```text
net.ipv4.ip_forward = 0
#cat /proc/sys/net/ipv4/ip_forward
```

<sub>Source: linux/inux interview q</sub>

## 187. What is File Path of Network Configuration ?

```text
/etc/sysconfig/network-scripts
```

<sub>Source: linux/inux interview q</sub>

## 188. Types of Zone in DNS?

```text
Forward lookup zone
```

<sub>Source: linux/inux interview q</sub>

## 189. Tell me two types of IP Address configuration

```text
Static IP Address
```

<sub>Source: linux/inux interview q</sub>

## 190. What is File Path of DNS Configuration ?

```text
/etc/resolv.conf
```

<sub>Source: linux/inux interview q</sub>

## 191. How to change IP address to static?

```text
● You can change the IP address to static by editing the network
    configuration files, such as /etc/network/interfaces on Debian-based

    systems or /etc/sysconfig/network-scripts/ifcfg-eth0 on Red
    Hat-based systems, and setting the IP address manually.
● etc/netplan for the network configuration file on Ubuntu.
```

<sub>Source: linux/linux commands</sub>

## 192. What is the difference between IP and Gateway?

```text
● An IP address is a unique identifier for a device on a network, while a
    gateway is a network point that acts as an entrance to another network,
    often used to connect local networks to external networks like the
    internet.
```

<sub>Source: linux/linux commands</sub>

## 193. What is the purpose of having different network ports?

```text
● So the communication of each application goes through a dedicated port

● Different network ports allow multiple applications to communicate over
    the network simultaneously without interference.
```

<sub>Source: linux/linux commands</sub>

## 194. List a few commands that are used in troubleshooting network-related issues?

```text
● netstat: Displays network connections.
● tcpdump: Captures and analyzes network traffic.
● ping: Tests connectivity to another host.
● traceroute: Traces the route packets take to a network host.
```

<sub>Source: linux/linux commands</sub>

## 195. You are trying to ping a server by hostname and you get an error message, “ping: unknown host ...”. What could be the reason and how to solve the problem so you can ping it by hostname?

```text
● The issue could be due to a missing hostname-to-IP mapping in the
    /etc/hosts file or an incorrect DNS configuration. Check and update
    these files to resolve the issue.
```

<sub>Source: linux/linux commands</sub>

## 196. Where is the network (Ethernet) file located, please provide the exact directory location and file name?

```text
● The network configuration file is located at
    `/etc/sysconfig/network-scripts/ifcfg-nic`, where `nic` represents the
    network interface card name (e.g., `eth0`).
```

<sub>Source: linux/linux commands</sub>

## 197. What is the purpose of the “netstat” command?

```text
● The `netstat` command is used to display network connections, routing
    tables, interface statistics, masquerade connections, and multicast
    memberships.
```

<sub>Source: linux/linux commands</sub>

## 198. What is the difference between nslookup and dig commands?

```text
● nslookup is a simple tool for querying DNS servers, while dig provides
    more detailed information and is more flexible for DNS troubleshooting.
```

<sub>Source: linux/linux commands</sub>

## 199. What is the difference between static and DHCP IP?

```text
● Static IP: Manually assigned and does not change.
● DHCP IP: Automatically assigned by a DHCP server and can change over
    time.
```

<sub>Source: linux/linux commands</sub>

## 200. What is CNAME record in DNS?

```text
● A CNAME (Canonical Name) record is a type of DNS record that maps an
    alias name to a true or canonical domain name.
```

<sub>Source: linux/linux commands</sub>

## 201. What is the configuration file name of DNS and where is it located?

```text
● The DNS configuration file is named named.conf and is typically located in
    /etc.
```

<sub>Source: linux/linux commands</sub>

## 202. Your PC is configured with a DNS server address but not the default gateway. Can the PC access the internet?

```text
● No, without a default gateway, the PC cannot access the internet.
```

<sub>Source: linux/linux commands</sub>

## 203. Which file has DNS server information (e.g., DNS resolution)?

```text
● DNS server information is stored in the `/etc/resolv.conf` file.
```

<sub>Source: linux/linux commands</sub>

## 204. What is the port number for DNS, NTP, and NFS?

```text
● DNS: 53, NTP: 123, NFS: 111 (portmapper) and 2049 (NFS).
```

<sub>Source: linux/linux commands</sub>

## 205. What are the different types of DNS Server?

```text
● Master (Primary) and Secondary (Slave) DNS servers.
```

<sub>Source: linux/linux commands</sub>

## 206. Where are the zone files located for DNS service?

```text
● Typically located in /var/named/zonefiles.
```

<sub>Source: linux/linux commands</sub>

## 207. You need to modify the httpd.conf file but you cannot find it. Which command line tool can you use to find the file?

```text
**

          ● find / -name "httpd.conf"
```

<sub>Source: linux/linux commands</sub>

## 208. What is a mail server record in DNS?

```text
● MX (Mail Exchange) record
```

<sub>Source: linux/linux commands</sub>

## 209. How to check network interface MAC address?

```text
● Use ifconfig or ip link.
```

<sub>Source: linux/linux commands</sub>

## 210. SSL certificate verify failed

```text
DESCRIPTION  A TLS/SSL handshake failed because the server's certificate could not be verified
ROOT CAUSE   against trusted CAs.
CAUSE
SOLUTION     The TLS library could not build a valid chain from the server cert to a trusted root
             CA in the local trust store.

             Expired certificate, self-signed cert not trusted, wrong hostname, or outdated CA
             bundle.

                 • Check cert: openssl s_client -connect host:443
                 • Update CA bundle: update-ca-certificates
                 • Add custom CA: cp ca.crt /usr/local/share/ca-certificates/ && update-ca-

                       certificates

                 • Check system date is correct: timedatectl
                 • Verify certificate hostname matches SNI

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

             Section 4: Authentication & User Errors (31–40)

Diagram: Linux Authentication Flow (PAM)

┌─────────┐ ┌─────────────┐ ┌──────────────────────────┐

│ User │ │ PAM Stack │ │ Authentication Backends │

└────┬────┘ └──────┬──────┘ └──────────┬───────────────┘

│            │                            │

login/ssh    │                            │

├───────────────►│ pam_unix.so ──────────► /etc/shadow

│            │ pam_ldap.so ──────────► LDAP server

│            │ pam_krb5.so ──────────► Kerberos KDC

│            │ pam_faillock.so ──────► Lock counter

│            │ pam_securetty.so ─────► TTY check

│◄───────────────┤

SUCCESS      FAILURE

│            │

Session      auth.log
```

<sub>Source: linux_troubleshoot</sub>

## 211. tcpdump: no suitable device found

```text
DESCRIPTION  tcpdump cannot start because it cannot find or open the specified (or default)
ROOT CAUSE   network interface.
CAUSE
SOLUTION     tcpdump requires a capture-capable interface; if the name is wrong or libpcap
             cannot open it, capture fails.

             Wrong interface name, interface down, insufficient permissions, or no interfaces
             available.

                 • List interfaces: tcpdump -D
                 • Specify correct interface: tcpdump -i eth0
                 • Run as root or with CAP_NET_RAW capability

DevOps Shack — Internal Documentation                                                Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors               2026 Edition
                               • Bring up interface: ip link set <iface> up
```

<sub>Source: linux_troubleshoot</sub>

## 212. openssl: certificate has expired

```text
DESCRIPTION  An SSL/TLS operation fails because the certificate's validity period has ended.
ROOT CAUSE
             TLS implementations verify the notAfter field against system clock; past expiry
CAUSE        causes handshake failure.
SOLUTION
             Certificate not renewed before expiry, or system clock is incorrect.

                 • Check cert: openssl x509 -noout -dates -in cert.pem
                 • Check system time: timedatectl
                 • Renew with Let's Encrypt: certbot renew
                 • Replace with new certificate
                 • Set up monitoring/alerting for expiry

DevOps Shack — Internal Documentation                                                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 213. DNS resolution failure

```text
DESCRIPTION  A hostname cannot be resolved to an IP address, blocking network connections.
ROOT CAUSE
CAUSE        The resolver library (glibc) could not obtain a valid DNS answer from any
SOLUTION     configured nameserver.

             Wrong DNS server in /etc/resolv.conf, DNS server down, NXDOMAIN, or network
             outage.

                 • Test: dig @8.8.8.8 <hostname>
                 • Check /etc/resolv.conf for valid nameservers
                 • Verify DNS service: systemctl status systemd-resolved
                 • Flush DNS cache: resolvectl flush-caches
                 • Check /etc/nsswitch.conf for hosts order
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps ; linux_troubleshoot</sub>

## 214. DHCP: No lease obtained

```text
DESCRIPTION  A DHCP client could not obtain an IP address lease from a DHCP server.
ROOT CAUSE
CAUSE        DHCP DISCOVER was broadcast but no DHCP OFFER was received within the
SOLUTION     timeout.

             No DHCP server on network, server pool exhausted, firewall blocking UDP 67/68,
             or MAC filtered.

                 • Check: dhclient -v <interface> for verbose output
                 • Verify DHCP server reachability and pool
                 • Check firewall on DHCP server for UDP 67
                 • Verify MAC not on exclusion list
                 • Use static IP as workaround
```

<sub>Source: linux_troubleshoot</sub>

## 215. NetworkManager: device not managed

```text
DESCRIPTION  NetworkManager reports a device as unmanaged and will not configure it.
ROOT CAUSE
             NetworkManager has a list of unmanaged devices specified in its config; matching
CAUSE        devices are ignored.
SOLUTION
             Interface explicitly unmanaged in /etc/NetworkManager/conf.d/, or keyfile missing.

                 • Check: nmcli device status
                 • Edit unmanaged list: /etc/NetworkManager/conf.d/99-unmanaged.conf
                 • Set managed: nmcli device set <iface> managed yes
                 • Restart NetworkManager: systemctl restart NetworkManager
```

<sub>Source: linux_troubleshoot</sub>

## 216. Network is unreachable

```text
DESCRIPTION  The kernel has no route for the destination network in the routing table.
ROOT CAUSE
CAUSE        When no route matches the destination, the kernel returns ENETUNREACH to the
SOLUTION     application.

             Missing default gateway, downed network interface, or misconfigured routing
             table.

                 • Check routes: ip route show
                 • Add default gateway: ip route add default via <gateway_ip>
                 • Bring up interface: ip link set eth0 up
                 • Verify network config files in /etc/netplan/ or /etc/network/interfaces
```

<sub>Source: linux_troubleshoot</sub>

## 217. VPN: TLS handshake failed

```text
DESCRIPTION  A VPN client (OpenVPN or similar) fails to establish a TLS connection with the
ROOT CAUSE   server.
CAUSE
SOLUTION     The TLS handshake process failed due to certificate, cipher, or version mismatch.

             Expired certificate, unsupported cipher suite, TLS version mismatch, or firewall
             blocking.

                 • Check VPN logs: journalctl -u openvpn
                 • Verify certificate validity: openssl verify client.crt
                 • Align tls-version-min settings between client and server
                 • Ensure UDP/TCP port is accessible
```

<sub>Source: linux_troubleshoot</sub>

## 218. Firewalld: Error: ALREADY_ENABLED

```text
DESCRIPTION  firewall-cmd reports that a rule or service is already enabled in the specified zone.
ROOT CAUSE
CAUSE        firewalld tracks enabled rules; attempting to add a duplicate returns an error.
SOLUTION
             Rule already added, or configuration applied twice by automation.

                 • Query current rules: firewall-cmd --list-all
                 • Check service state: firewall-cmd --query-service=<service>
                 • Idempotent additions add: --permanent and ignore ALREADY_ENABLED
                 • Use Ansible firewalld module with state: enabled
```

<sub>Source: linux_troubleshoot</sub>

## 219. go build: cannot find package

```text
DESCRIPTION  The Go toolchain cannot locate a package required for building.
ROOT CAUSE
CAUSE        Go modules resolve package paths via go.mod and the module proxy; missing or
SOLUTION     unreachable packages fail resolution.

             Package not in go.mod, GOPROXY unreachable, or GOPATH issue in GOPATH
             mode.

                 • Add dependency: go get <package@version>
                 • Update modules: go mod tidy
                 • Set proxy: GOPROXY=https://proxy.golang.org go build
                 • Use vendor: go mod vendor && go build -mod=vendor
```

<sub>Source: linux_troubleshoot</sub>

## 220. hostname: Name or service not known

```text
DESCRIPTION  A hostname cannot be resolved via any configured resolution mechanism.
ROOT CAUSE
             The resolver tried DNS, /etc/hosts, and configured NSS plugins; none returned a
CAUSE        result for the hostname.
SOLUTION
             Hostname not in DNS, /etc/hosts, or search domain not configured.

                 • Check /etc/hosts for static entries
                 • Verify /etc/resolv.conf search domain
                 • Test: dig <hostname> vs dig <hostname>.<domain>
                 • Add to /etc/hosts as temporary fix: <ip> <hostname>
```

<sub>Source: linux_troubleshoot</sub>

## 221. iptables: no chain/target/match

```text
DESCRIPTION  An iptables command references a chain, target, or match module that does not
ROOT CAUSE   exist.
CAUSE
SOLUTION     iptables requires specific kernel modules to be loaded for each match extension or
             custom chain to exist.

             Typo in chain name, kernel module not loaded, or missing iptables extension.

                 • List chains: iptables -L -n
                 • Load module: modprobe xt_recent
                 • Check module availability: lsmod | grep xt_
                 • Verify command syntax in iptables man page
```

<sub>Source: linux_troubleshoot</sub>

## 222. iptables: invalid source/destination

```text
DESCRIPTION  An iptables rule addition fails because the IP address or CIDR notation is invalid.
ROOT CAUSE
CAUSE        iptables parses address specifications strictly; incorrect notation causes rule
SOLUTION     rejection.

             Typo in IP, incorrect CIDR prefix, or using IPv6 address with iptables (use
             ip6tables).

                 • Validate IP: ipcalc <ip>/<prefix>
                 • Use ip6tables for IPv6 rules
                 • Check CIDR: ensure prefix length matches address family
```

<sub>Source: linux_troubleshoot</sub>

