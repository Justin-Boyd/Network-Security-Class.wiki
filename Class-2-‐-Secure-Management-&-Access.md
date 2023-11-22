# AAA Concepts

## System Access

* AAA = Authentication, Authorization, Accounting
* Access can be granted locally or remotely.
* Users declare their identities to gain access.
* Identity proving is known as authentication.

## Local Authentication

* User credentials are stored locally on the device.
* The device compares user input to stored data.
* A device can be a PC, switch, firewall, etc.
* When a user logs in to a computer, Windows verifies the credentials against the credentials in a local "SAM" file.

## Remote Authentication

* User credentials are stored on a remote server.
* Devices ask the server to authenticate users based on its user database.
* Example: A PC password is checked against Active Directory in a domain environment.

## What Does AAA Do?

* AAA is a model that describes how to:
* * Authenticate user accounts
* * Control access to resources
* * Audit network activity
* * Ensure policy compliance
* The service is provided by dedicated servers and standard protocols, such as RADIUS and TACACS+.

## AAA Components

* Authentication verifies the user’s identity
* Authorization enforces user permissions.
* Accounting tracks user activity.

## Local vs Remote Authentication

* Local
* * Manages each device individually
* * Secures each device individually
* * Configures users on each device individually 

* Remote
* * Central management
* * Central security
* * Central user configuration

# RADIUS & TACACS+

## AAA Protocols

* RADIUS - Remote Authentication Dial-In User Service
* * Developed as an open standard by IETF

* TACACS+ - Terminal Access Controller, Access Control System Plus
* * Developed by Cisco
* * Cisco’s latest AAA protocol version
* * Supported by many vendors

* There are older versions of TACACS protocols: TACACS (1984) and XTACACS (1990)

## RADIUS Features

* Operates on multiple platforms
* Can be standalone or on an existing system
* Integrates with Active Directory
* Suitable for wired and wireless networks
* Allows Cisco routers to authenticate via Microsoft servers
* Originally developed to authenticate via Layer 2
* Encrypts only the password in the packet
* UDP ports 1812/1813 (Current) or 1645/1646 (Legacy)

## TACACS+ Features

* Supported by Cisco and other vendors
* AAA is implemented as separate functions.
* Encrypts the entire packet
* TCP port 49
* A Cisco switch can authenticate and authorize administrative access via a TACACS+ server.

## Radius vs TACACS+

* TACACS+
* * Uses TCP
* * AAA functions are independent
* * Encrypts the entire packet
* * Supports command authorization
* * Supports accounting
* * Supported by Cisco and other vendors
* * Commands are logged

* RADIUS
* * Uses UDP
* * Authentication and authorization are combined
* * Encrypts only the password in the packet
* * Doesn’t support command authorization
* * Supports more accounting details
* * Open standard
* * Commands are not logged

## AAA Configuration Example

* aaa new-model enables AAA in the device.
* radius-server sets the server IP and pre-shared key.
* aaa authentication sets the device to use AAA for login and enable, via RADIUS.

# 802.1X Authentication

## What Is 802.1X?

* A security protocol defined by IEEE
* Known as port-based network access control
* Authenticates new users and devices requesting access to the network
* It can operate on wired or wireless LANs, on campuses, and on enterprise premises.

## 802.1X Overview

* Access Control
* * Offers unmatched secure, identity-based access control at network endpoints

* Network Security
* * Ensures secure networks with minimal impact on end users and infrastructure

* Provides flexibility and an intelligent method of operation
* A modern way to secure solutions against network endpoint vulnerabilities

## 802.1X Components

* Supplicant
* Authenticator
* Authentication Server

## Supplicant

* Receives credentials from a user and submits them to the authenticator
* Can be a PC OS or a component of a software application

## Authenticator

* Relays credentials received from a supplicant to the authentication server
* Typically, an accessible network device (switch or access point)

## Authentication Server

* Validates credentials that are received from an authenticator
* Determines the level of access in the network for an end user or device
* Cisco Secure Access Control System (ACS) is used for two protocols.
* TACACS+
* RADIUS

## EAP

* EAP is an authentication framework that provides transport for the request and response parameters.
* EAP includes many methods, such as EAP-MD5 and EAP-TLS.

## 802.1X & EAP

* EAP
* * EAP is used in almost every internet protocol authentication process.

* 802.1X
* * 802.1X encapsulates data and parameters in EAP packets.

* The EAP type, in this case, is EAP over LAN (EAPOL).

## 802.1X Process

* Step 1
* * Authenticator sends an EAP request/ identity to supplicant.

* Step 2
* * Supplicant sends an EAP response/identity to the server via authenticator.

* Step 3
* * Server sends a challenge back to the supplicant via the authenticator (EAPOL).

* Step 4
* * Supplicant responds to the server challenge via the authenticator

* Step 5
* * The server allows or blocks the supplicant.


## dot1x Configuration Example

* dot1x enables the protocol on the device.
* radius-server sets the server IP and pre-shared key.
* aaa authentication sets the primary authentication method with 802.1X, using radius.
* The feature is enabled on a specific port.
* Note: A port must be defined as Access or Trunk to work with 802.1X.