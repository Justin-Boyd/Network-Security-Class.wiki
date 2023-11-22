# Cisco Certified CyberOps Associate

## About This Course

* Topics in this course are based on Cisco’s Certified CyberOps Associate certification program.
* The general aim is to become proficient in building a secure network architecture.
* Once the architecture is set up, the daily tasks of the system will include monitoring the network and defending it against potential threats.
* Cisco’s Certified CyberOps Associate certification focuses on network security devices.

## Certification Topics

1. Network Concepts
2. Security Concepts
3. Cryptography
4. Host-Based Analysis
5. Security Monitoring
6. Attack Methods
7. Endpoint Threat Analysis and Computer Forensics
8. Network Intrusion Analysis
9. Incident Response
10. Data and Event Analysis
11. Incident Handling

* Topics associated with the certification are covered throughout this program (including Network Security, Ethical Hacking, and DFIR).

# Networking Recap

## Network Devices

Network Interface Card (NIC)  -  Enables interaction among devices over the network
Switch  -  Layer 2 communication device (within a LAN)
Router  -  Layer 3 communication device that connects networks
Firewall  -  Hardware or software that filters traffic
End Device  -  Source or destination network device
Access Point  -  Device that provides wireless network connection (WLAN)

## Routing Process

* The routing process determines which route the traffic will take on its way to a different network that is also connected to a router.
* Routes and delivers packets via layer 3 devices
* Routing decisions are based on routing tables.
* Routers can send packets to directly connected networks.

## Subnetting

* Subnets help design an efficient IP-addressing plan by creating network divisions.
* Reduce overall traffic in a network by sharing the load among sub-networks
* Also used as a security measure to enable easier security policy distribution

## VLANs

* Popular concept implemented in most administrative networks
* VLANs are logical network divisions, as opposed to physical divisions.
* Data transfer among VLANs requires layer 3 routing.

## Access-Control List

* Rule-based security feature used for basic traffic filtering 
* Filters inbound and outbound traffic 
* There must be at least one permit statement in the access list rules.

## Servers

* A single server can serve many clients.
* Individual clients can work with several servers.
* A device or service that manages network resources
* Servers typically are dedicated, which means they do not perform functions other than those they were meant to perform.

## Server Types

* Web Server
* Database Server
* Mail Server
* Communication Server
* Application Server

# Redundancy Methods

## Virtual IP

IP addresses that are not associated with a machine
Enhance redundancy by providing alternative failover possibilities for a machine

## Failover Cluster

* Method used to back up a network in case of a failure
* Acts like a single system
* If a node (cluster server) fails, another node will begin offering its service

## Load Balancer

* A device that distributes traffic across multiple devices
* Used to create persistence when a server fails
* Unlike clustering, load balancing is not aware of other servers to which traffic may be directed.

# Network Security Design

## DMZ

* A demilitarized zone (DMZ) is an external-facing network.
* It protects the internal network by forming a layer that includes only external services.
* Databases are located in the LAN, web servers will be in the DMZ, and clients will be in a WAN.

## Forward Proxy vs. Reverse Proxy

* Forward proxies operate on the client side.
* They can be used to bypass IP restrictions, maintain anonymity, and filter web traffic

* Reverse proxies operate on the server side.
* They can be used to mitigate DDoS attacks and as web application firewalls.

## Mail Relay Server

* Forwards emails from the sender to the receiver
* Can be used for anti-spam, blacklisting, and whitelisting

## Network ACL

* A security layer that controls traffic on one or more subnets
* Restricts or allows traffic using rules based on ports, protocols, sources, and destinations

# Network Security Systems

## Firewall

* Monitors and controls incoming and outgoing network traffic
* Secures traffic between trusted internal networks and untrusted external networks

## IDS

* IDS: Intrusion Detection System
* Passive mode: Able to detect, log, and notify via alerts
* Active mode: Can take action on a threat and block/drop suspected traffic

## IPS & IDPS

* IPS: Intrusion Prevention System
* An active IDS is commonly known as an IPS.

* IDPS: Intrusion Detection Prevention System
* Provides real-time response to an attack

## Web Application Firewall (WAF)

* Filters and blocks unwanted HTTPS traffic to and from a web server
* XSS and SQLi are types of web attacks and examples of unwanted traffic blocked by WAF.