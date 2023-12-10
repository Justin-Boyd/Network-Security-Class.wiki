# Introduction

## Common Network Devices: Recap

* Routers
* Switches
* Firewalls
* Servers

## Why Monitor a Network?

* Networks are the essence of an IT infrastructure.
* They operate in dynamic environments with constant changes and adaptations.

* Monitoring reduces network issues.
* It identifies the root cause of an issue before users are affected.

* An IT department is responsible for the entire technological operation of an organization.

## Network Operations Center (NOC)

**Introduction**
* The NOC monitors and manages the entire IT infrastructure. It independently resolves technical, machine-related issues

**Additional NOC Capabilities**
* Backup and storage management
* Network discovery and assessment

* The NOC is often confused with a help desk

## Network Monitoring Functions

* Discover
* Map
* Monitor
* Alert & Report

# Simple Network Management Protocol (SNMP)

## What Is SNMP?

* Application-layer protocol that allows devices on a network to share information
* Simple Network Management Protocol Cross-platform and multi-protocol
* Agents on devices and services communicate with a network management system (NMS)

## Who Uses SNMP?

* Network devices, printers, computers, IoT devices, and remote telemetry unit (RTU)
* An RTU monitors devices and relays status updates to a primary machine
* An RTU can be found in power stations, cell towers, server rooms, and other locations.

## Differences Among Versions

* SNMPv1: An open standard protocol that lacks critical security features
* SNMPv2c: An additional inform-response feature that lacks critical security features
* SNMPv3: An additional EngineID feature that uniquely identifies each SNMP entity

## Architecture & Implementation

* Two basic components: agent and manager
* Additional components of the SNMP architecture include OID, MIB, and WMI.

## SNMP Sniff

* SNMPv1 and v2 depend on sending a clear text password and an MD5 hash to gain partial access to a device’s management planes.
* SNMP can be manipulated to gain unauthorized access to a network device.
* A solution that prevents unauthorized access via SNMP was implemented in SNMPv3.

# NetFlow

## What Is NetFlow?

* NetFlow is a proprietary Cisco network monitoring protocol.
* It is used to collect all IP traffic to and from NetFlow-enabled switches and routers.
* Collected data can be analyzed by using dedicated programs.

## NetFlow Records

**v5**
* Consists of IP addresses, SNMP index, packets in the flow, port numbers, protocol information, and more

**v9**
* Template-based with additional support for IPv6, which is the most common version in use today

* Records begin with a NetFlow header consisting of version information, a time stamp, and a sequence number.

## Product Options

* SolarWinds
* ManageEngine
* Paessler PRTG
* Nagios

# Nagios

**Nagios Core**
* Monitors enterprise IT infrastructure with no limitation on the number of monitored devices

**Nagios XI**
* Web configuration, performance graphs and visualization, and SNMP trap support

* Nagios is an open-source project with a community of contributing developers and hundreds of free add-ons.

## Why Use Nagios?

* Continuous monitoring
* Increased availability
* Fast detection

## How Nagios Works

* Agents collect and report detailed data:
  * Nagios Cross-Platform Agent
  * NSClient++
  * Nagios Remote Plugin Executor
  * Nagios Remote Data Processor
* Nagios also offers agent-less monitoring

# Deep Packet Inspection

## Deep Packet Inspection Features

* Allows real-time packet payload inspection
* In the past, only packet headers were inspected.
* The header includes packet transfer information.

## Packet Inspection Levels

**Shallow Packet Inspection (SPI)**
* Inspects only packet headers

**Medium Packet Inspection (MPI)**
* Compares data with a list of specific packet and data format types

**Deep Packet Inspection (DPI)**
* Inspects all traffic from a specific IP address 

## DPI as a Product

* Originated as a security tool to prevent malicious programs from reaching users
* Currently used for network management, targeted advertising, government surveillance, and more

# Protocol Analyzer

## What Is a Protocol Analyzer?

* Allows traffic capture and display on an interface
* Can distinguish between different protocols
* A must-have tool for development, debugging, troubleshooting, and more

## Protocol Analyzer Features

* Captures data on a communication bus
* Helps engineers and developers test and debug products
* Helps system administrators get a better picture of the network environment

## Protocol Analyzer Tools

* SolarWinds Deep Packet Inspection and Analysis
* ManageEngine NetFlow Analyzer
* Paessler Packet Capture Tool
* Omnipeek Network Protocol Analyzer

# Wireshark Refresh

## What Is Wireshark? 

* Wireshark Platform application
* Can process and analyze data
* Can capture live data or process pre-captured data
* Network analysis or network security

## How It Works

* Audits and monitors all traffic
* Logs all network activities
* Translates activities to a readable format
* Filters can be added to live captures and imported captures.