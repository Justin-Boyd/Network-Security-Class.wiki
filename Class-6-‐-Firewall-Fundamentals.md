# Firewall Introduction

## What Is a Firewall?

* Can be software, hardware, or a cloud service
* Monitors and filters network traffic
* Based on a defined set of security-related rules
* Filters external traffic from internal nodes and vice versa

## Why Use a Firewall?

**A First Line of Defense**
* Examines incoming and outgoing packets
* Raises alerts of suspicious traffic or policy violations and blocks that traffic

**Monitoring & Control**
* Implements policies to monitor and control the traffic of connected nodes

## How It Works

* Firewalls filter data according to a set of rules.
* Packets that reach the firewall are examined.
* Packets are checked against a table.
* Each rule in the table is applied to the packet.
* Packets arriving at the firewall are handled by the first rule in the table that they match.

## Firewall Actions

* **Accept**: Allows traffic to pass through the firewall to its destination
* **Drop**: Blocks the packet without notification
* **Reject**: Blocks the packet with an error notification

## Stateful vs. Stateless Firewall

**Stateless Filtering**
* Permits or denies packets based on their source or destination IP addresses and ports

**Stateful Filtering**
* Requires the server to store connection states and session information

## Firewall Rule Table Example

![Firewall Rule Table](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Firewall%20Rule%20Table.png)

## Fail Open vs. Fail Close

**Fail-Open**
* Allows access even if the device is in a failed state (Availability is more important than security.)

**Fail-Close**
* Blocks access if the device is in a failed state (Security is more important than availability.)

# pfSense

* Open-source firewall project; based on FreeBSD
* Basic firewall capabilities
* Can be used for home or small enterprises
* FreeBSD is an operating system similar to UNIX by Berkeley Software Distribution.

## pfSense Terminology

* **Inside**: Private network, considered the most trusted
* **Outside**: Public network, considered the least trusted
* **DMZ**: Demilitarized zone in which devices can be accessed from public networks 

## Interfaces

* The default pfSense interfaces are **WAN** and **LA**N.
* Other types of network interfaces supported by pfSense include PPP and VLANs.
* Each interface can be configured for any type of connectivity or role.

## Firewall Rules

All packets that reach the firewall are examined against its rules.
The rules are listed in a rule table.
To troubleshoot rule actions, view the logs (**Status > System Logs** in the **Firewall** menu) and adjust the rules if necessary.

## System Logs

* pfSense centralizes all logs in a single web interface.
* You can filter log entries to match specific patterns.
* System logs can be sent to third -party applications via Syslog.

## DHCP Server

* A DHCP server is enabled on the LAN interface by default.
* It supports static IP mapping and reservation.
* It allows or blocks the ability of MAC addresses to receive IP addresses.

## VPN

* Site-to-site VPNs are used by companies that include multiple branches.
* VPNs encrypt and authenticate traffic across untrusted networks.
* They provide additional security for remote connection among corporate networks.

# Firewall Types

## Commercial Firewalls

* Check Point
* Cisco ASA
* Palo Alto
* pfSense
* Various vendors offer firewall services as software or hardware.

## Firewall Types

**Hardware Firewall**
* A physical device, with dedicated OS for packet filtration, that is connected to the network

**Software Firewall**
* Unlike hardware-based firewall devices, software firewalls, such as iptables and pfSense, are installed on the OS.

**Proxy Firewall**
* Also known as application layer firewalls, proxy firewalls act as intermediaries between the server and client.

**Cloud Firewall**
* A service provided by cloud providers to filter data before it reaches applications in the cloud

# Additional Firewall Features

## Services

**NAT**
* Supports the use of NAT to enable the flow of traffic from LAN to WAN and vice versa

**IPS/IDS**
* Snort, which is included in pfSense, is an IPS/IDS tool that examines packets that pass through the firewall.

## Port Forwarding

**Forwarding Action**
* In the gateway, packets are redirected from one address and port combination to another.

**Port-Forwarding Benefit**
* Allows remote machines to connect to a particular device in the LAN

## High Availability

* To ensure high availability, a secondary firewall must be set up.
* Backup should be configured to operate in failover mode to prevent single-point failures.

## AAA & Routing

**Authentication, Authorization, Accounting**
* AAA rules control access to network resources, based on user privileges

**Routing**
* Firewalls such as pfSense use routing tables to find the best routes for data transfers.