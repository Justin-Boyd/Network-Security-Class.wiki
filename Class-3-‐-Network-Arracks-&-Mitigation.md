# MAC Spoofing

## ARP Poisoning

* The attacker’s MAC (Media Access Control) address is associated with the IP address of the target.
* Places the attacker between a victim and a traffic destination.
* Intercepts data and can modify some of it, unknowingly to the victim.
* ARP (Address Resolution Protocol) poisoning is a common layer 2 attack.

## ARP Poisoning Aims

* On-Path: ARP poisoning can enable an attacker to intercept traffic.
* Denial of Service (DoS): An attacker can perform a DoS attack by poisoning ARP tables and creating false traffic routes.
* Spoofing Identity: An attacker can use ARP Poisoning to hide in the network.

## ARP Poisoning Attack Process

1. Attacker identifies target IP addresses
2. Attacker sends false ARP to targets
3. Target’s ARP cache is populated with fake entries
4. Attacker redirects traffic to specific addresses

## ARP Poisoning Protection

* Identify duplicate MAC addresses.
* Check for suspicious ARP traffic.
* Use static ARP entries.
* Configure Port Security.
* Use encrypted protocols.
* Prevent traffic interception and eavesdropping.

# CAM Table overflow

* Used to store MAC addresses on a switch.
* Has limited space for MAC addresses.
* When a CAM table is flooded, the switch will fall back to behaving like a hub.

## MAC Flood Attack Flow

1. The attacker sends a large number of packets with false MAC addresses
2. The switch’s CAM table is overwhelmed, and the table exceeds its limit
3. The switch starts behaving like a hub as a fallback
4. The broadcast traffic is intercepted by the attacker

## CAM Overflow Tools

Macof
* Part of the dsniff toolset used for MAC flooding.

Yersinia
* Framework for creating network attacks.

Network packets can also be manually created using programing languages such as Python.

## Yersinia

* Yersinia exploits network protocol vulnerabilities.
* Comes with ready-made attacks against multiple network protocols.
* Supports attacks on: STP, CDP, DTP, DHCP, HSRP 802.1x, 802.1q ISL, and VTP.

## Protection and Prevention

**Protection**
* Can be implemented by configuring Port Security, using static MAC addresses, and working with 802.1x.

**DAI**
* Feature that rejects fabricated ARP packets using DHCP snooping.

Various MAC address filtering tools are available

# Port Security

## Port Security Operation

* Restricts input to an interface.
* Limits the number of MAC addresses that can access a specific physical port.
* The port will forward packets with source MAC addresses that match only preconfigured addresses.
* Port security is not enabled on switches by default and requires configuration.

## Violation Modes

* Shutdown (default mode) – the port shuts down automatically, and a notification is sent.
* Restrict – drops frames with unfamiliar source MAC addresses and sends a notification.
* Protect – frames with unknown source MAC addresses are dropped. No notification is sent.

## Manual vs Sticky

**Manual**
* Most secure method. Requires manual configuration of each allowed MAC per interface.

**Sticky**
* MACs are learned dynamically and limited to a maximum number per interface.

Port Security allows a maximum number of MAC addresses of between 1 and 3072 (default is 1).

## Port Security Configuration

Port Security configuration recommendations:
* Enable the feature on the interface.
* Limit the number of allowed MAC addresses to two.
* Define the allowed MAC addresses using the Sticky method.
* Set the desired violation mode to two.

```
S1(config)#interface fastEthernet 0/1
S1(config-if)#switchport mode access
S1(config-if)#switchport port-security
S1(config-if)#switchport port-security maximum 2
S1(config-if)#switchport port-security mac-address sticky
S1(config-if)#switchport port-security violation restrict
```

# VLAN Hopping

* The attacker bypasses switch restrictions and intercepts traffic from various VLANs.
* Two common methods are: switch spoofing and double tagging.

## Switch Spoofing

* Manipulates a Cisco proprietary protocol called DTP (Dynamic Trunking Protocol)
* DTP automatically creates trunk links between Cisco switches.
* DTP negotiation is enabled by default, even if the interface runs in Access mode.

## Switch Spoofing Process

1. Attacker impersonates a legitimate switch Attacker sends false
2. DTP packets to the victim's switch
3. A trunk connection is established
4. Traffic from multiple VLANs is intercepted

## Switch Spoofing Prevention

* To prevent switch spoofing, disable DTP on all interfaces connected to end devices.
* A more effective method is to disable DTP and configure trunk links manually.

### Example

* Configure the interface to run in Access mode and assign a VLAN.
* Disable DTP negotiation.
* Configure trunk links manually.

```
S1(config)#interface fastethernet 0/1
S1(config-if)#switchport mode access
S1(config-if)#switchport access vlan 10
S1(config-if)#switchport nonegotiate
S1(config-if)#exit

S1(config)#interface gigabitethernet 0/1
S1(config-if)#switchport mode trunk
S1(config-if)#exit

S2(config)#interface gigabitethernet 0/1
S2(config-if)#switchport mode trunk
S2(config-if)#exit
```

## Double Tagging

* Takes advantage of the 802.1q tagging process.
* A switch removes the first tag when it processes a frame and sends it through a trunk connection.
* The next switch in line will process the second tag that points to the destination VLAN.
* The second switch does not notice the frame’s source, only its tag.

## Double Tagging Attack Process

* The example on the right shows how a switch can be vulnerable to double tagging.
* In the example, the default native VLAN (1) is used.

![Attack Process](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Double%20Tagging%20Attack%20Process.png)

## Double Tagging Prevention

* The success of double tagging depends on the default native VLAN settings, meaning VLAN 1.
* To prevent the attack, simply assign the native VLAN a different ID, such as 150.
* The native VLAN ID must be identical on each pair of interconnected switches.

## Native VLAN Configuration

The example shows how the native VLAN is configured.

```
S1(config)#interface gigabitEthernet 0/0
S1(config-if)#switchport trunk native vlan 100
S1(config-if)#exit

S2(config)#interface gigabitEthernet 0/1
S2(config-if)#switchport trunk native vlan 100
S2(config-if)#exit
```

# CDP/LLDP Reconnaissance

**LLDP**
* Layer 2 discovery protocols, for which updates are sent in an unsecure manner (plain text)

**CDP**
* Cisco Discovery Protocol is enabled by default on many Cisco devices

## Attack & Prevention

**Interception**
* CDP and LLDP updates can be intercepted and faked, and their neighbor tables which contain the details of other network devices can be manipulated.

**Disabling**
* The protocols can be disabled on specific interfaces.

## Disabling CDP and LLDP

* CDP can be disabled for an entire device, or for individual interfaces within the device.
* LLDP uses the same command syntax

```
S1(config)#no cdp run
S1(config)#interface fastEthernet 0/1
S1(config-if)#no cdp enable
S1(config-if)#exit
```

# Secure Dynamic Routing

## Dynamic Routing Updates

* In dynamic routing, updates are sent among routers to map data routes across the topology (such as RIP, OSPF, etc.).
* Updates are sent in plain text, without authentication.
* This enables attackers to craft fake updates and manipulate the routers for malicious purposes.
* Recent routing versions support authentication, but the feature is not enabled by default.

## Fake Routing Update Attacks

**Rogue Router**
* A rogue router is connected to the network and causes changes in the routing table.

**Forged Routing Update Packets**
* Packets are crafted with false routing update information to alter the routing table.

## False Update Prevention

* Enable authentication: Routing updates can be verified using pre-shared keys.
* Common authentication methods include MD5 and HMAC-SHA
* Passive interface: Disable updates on interfaces not connected to routers.
* A router interface connected to a LAN, for example, should be passive.

## OSPF MD5 Authentication

* The example shows pre-shared MD5 key configuration

```
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip ospf message-digest-key 1 md5 Pineapple16
R1(config-if)#ip ospf authentication message-digest
R1(config-if)#exit

// In Packet Tracer you would write:

R2(config)#interface gigabitEthernet 0/1
R2(config-if)#ip ospf authentication-key Pineapple16
R2(config-if)#ip ospf authentication message-digest
R2(config-if)#exit
```

## OSPF HMAC-SHA Authentication

The example shows preshared HMAC-SHA key configuration (more secure).

```
R1(config)#key chain R1_OSPF
R1(config-keychain)#key 1
R1(config-keychain-key)#cryptographic-algorithm hmac-sha-256
R1(config-keychain-key)#key-string Apple272
R1(config-if)#exit
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip ospf authentication key-chain R1_OSPF

R2(config)#key chain R2_OSPF
R2(config-keychain)#key 1
R2(config-keychain-key)#cryptographic-algorithm hmac-sha-256
R2(config-keychain-key)#key-string Apple272
R2(config-if)#exit
R2(config)#interface gigabitEthernet 0/1
R2(config-if)#ip ospf authentication key-chain R2_OSPF
```

# NTP Attacks

## NTP Purpose

* NTP = Network Time Protocol
* Synchronizes time information over a network
* Accurate time is necessary for functions such as DHCP leases, log events, domain authentication, and more.

## Common NTP Attacks

**NTP Spoofing**
* Attacker impersonates a legitimate time server and can manipulate network device clocks.

**NTP Amplification**
* A DoS attack that exploits open NTP servers to flood targets with UDP traffic.

## NTP Amplification Process

1. Attacker sends a UDP packet with a spoofed IP address
2. Each packet makes a request to the server
3. The server responds to the spoofed address
4. The targeted victim’s IP receives 20 to 200 times more responses

## NTP Attack Prevention

* Configure NTP authentication mechanism.
* Configure NTP access control lists.
* Disable the monlist command on the server.
* Additional techniques can be used to secure an NTP server.

## NTP Authentication

* The example shows NTP MD5 authentication configuration.
* The same configuration is performed on the NTP server.
* Recently, a more secure NTP standard, NTS, was developed. The newer method uses TLS.

```
R1(config)#ntp authenticate

#Define NTP key-id and password

R1(config)#ntp authentication-key 1 md5 Zebra
R1(config)#ntp trusted-key 1

#Define trusted server

R1(config)#ntp server 10.0.0.250 key 1
```

# DHCP Attacks

## Common DHCP Atttacks

**DHCP Spoofing**
* A rogue DHCP server is connected to the network and manipulates network settings.

**DHCP Starvation**
* Continuous IP address assignment requests with fake MACs drain the DHCP pool.

## DHCP Spoofing Attack Process

1. Attacker responds to a DHCPDISCOVER message before the real server does
2. Attacker sends forged DHCP responses to devices on the network 
3. Forged responses consist of new DG (Default Gateway) and DNS server IP addresses
4. All traffic associated with the victim passes through the attacker’s machine

## DHCP Attack Prevention

* Enable DHCP snooping, which is a Cisco feature. DHCP snooping works with a special binding table to validate DHCP packets sent to the server.
* Configure IPs for network devices statically (not recommended).
* DHCP snooping is supported by a number of vendors and software companies. 

## DHCP Snooping Configuration

* The example shows how DHCP snooping is configured.
* Although DHCP operates on layers 3-7, it is configured mainly on switches.

```
#Enable the feature

S1(config)#ip dhcp snooping
S1(config)#ip dhcp snooping vlan 1

#Limit the number of DHCP requests that can pass the uplink interface to the server

S1(config)#interface GigabitEthtnet 0/1
S1(config-if)#ip dhcp snooping trust
S1(config-if)#ip dhcp snooping limit rate 5
```