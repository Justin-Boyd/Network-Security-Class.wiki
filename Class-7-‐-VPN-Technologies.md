# VPN Concept

## Virtual Private Network

* Establishes a virtual private tunnel
* Prevents unauthorized people from eavesdropping on traffic
* Enables transmission of sensitive data via encrypted connections

## Hpw VPNs Work

* Use remote servers that redirect traffic
* Encapsulate Ethernet frames in IP packets
* Can be used both for internet networks and large corporate networks

![VPN](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Images/VPN.png)

## Tunnel

* A virtual path created between two networks
* Performs encapsulation and decapsulation
* Encapsulation adds specific information to data

## VPN Chains

* VPN servers can be chained together.
* Multi-hop VPNs use servers connected by VPN tunnels to mask traffic.
* They are available through paid services, like ExpressVPN.

![VPN Chains](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Images/VPN%20Chains.png)

# VPN Types

## VPN Tunneling Protocols

* PPTP
* L2TP
* IPsec
* OpenVPN
* There are many types of VPN tunneling protocols, with each offering a different level of security and features.

## PPTP

* Cross-platform data-link layer protocol developed by Microsoft
* Considered obsolete due to many vulnerabilities
* Encapsulates packets in PPP frames

## L2TP

* Tunneling protocol that supports VPNs as part of delivered ISP services
* Doesn’t provide encryption
* Relies on the tunnel’s encryption

## IPsec (Internet Protocol Security)

* A suite of cryptographic security protocols
* Includes core and supporting protocols
* Protocols work together to achieve confidentiality, integrity, and authentication of data among devices.

## IPsec Operation Modes

**IPsec Tunnel Mode**
* All transmitted data is encrypted with updated headers and ESP.

**IPsec Transport Mode**
* Not all data is encrypted, only the payload.

# Remote Access VPN

## Main Features

* Allows secure connection to remote computers
* Behaves as if the user is directly connected to the network’s environment
* Also known as virtual private dial-up network

## Workflow

1. **Preparation** - User installs client software.
2. **Configuration** - Software connects to the RAS.
3. **Authentication** - RAS requires valid credentials from the user.
4. **Connection** - Client can use network resources.

# Site-to-Site VPN

## Main Features

* Enables connection of geographically separated locations or networks
* Eliminates the need for computers to run VPN client software
* Can be used in both intranets and extranets

## Workflow

1. **preparation** - Sharing authentication details between gateways
2. **Configuration** - Configure both sites with the same configuration
3. **Connection** - Establish a connection between the gateways
4. **Testing** - Share resources to test the connection

# Modern VPN

## VPN Service Providers

* IPVanish VPN
* ExpressVPN
* SurfShark
* CyberGhost
* Many providers offer VPN services, and each has its unique pros and cons.

## Tor Browser

* A layered approach to internet security
* Includes many tools that help set up proxy chains and monitor them
* Also comes with built-in plug-ins for defense against malicious scripts

## Onion Traffic

* The onion method of traffic uses three layers of encryption.
* The client chooses three random relays and their exchange keys.
* Each relay removes a layer of encryption and transmits data to the next station.

![Onion Traffic](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Images/Onion.png)

## OpenVPN

* OpenVPN is an open-source implementation of VPN software.
* OpenVPN uses SSL/TLS for key exchange and openSSL for encryption.
* OpenVPN can be used in layers 2 and 3 of the OSI model.

## OpenVPN Connection

OpenVPN connection is configured in two steps.
The first step is to load a configuration file.
After loading the VPN configuration file, the user must be authenticated.

![OPenVPN Connection](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Images/OpenVPN%20Connection.png)

# VPN Risks & Limitations

**Hacking Attacks**
* VPN hijacking and On-Path attacks can disrupt VPN operation.

**User Authentication**
* In some cases, the authentication method is not strong enough to prevent unauthorized access.

**Client-Side Risks**
* If a VPN network machine is compromised, it can affect all connected clients as well.

**Virus or Malware Infections**
* A client machine that was infected with malware can damage the entire network.

**Misconfigured Access Rights**
* Clients are often granted more access rights than they require.

**Incompatibility**
* Software from different vendors may not always work together.

# Security Considerations

## General Security Advice

* **Firewalls** - VPN security is enhanced when firewalls are used.
* **IDS / IPS** - Monitor attacks more effectively
* **Antivirus Software** - Help isolate malware 
* **Auditing** - Monitor unauthorized access attempts
* **Policies** - Necessary to prevent security breaches 
* **Training** - Administrators require high-level training.
* **DMZ** - VPN entry points should be placed in DMZs.
* **Access** - Unnecessary access should be restricted.

## External Security Considerations

* Strong user authentication mechanism enforcement (certificates, smart cards, tokens, etc.)
* Access rights should be granted only to those who need them.
* VPN entry points must be secured.

## Client-Side Security Considerations

* Client machines should be properly configured with all relevant security measures.
* Users should be aware of the need to physically secure their machines.