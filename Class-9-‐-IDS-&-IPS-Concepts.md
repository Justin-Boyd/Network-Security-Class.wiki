# Intrusion Detection & Prevention

## Network Security Monitors

* Systems that monitor network activity
* Inspect traffic and generate alerts
* Often include traffic analysis tools
* May include visualization components
* NSM is a broad term that includes IPS, IDS, and any other technology used to monitor networks.

## IDS & IPS

**IDS: Intrusion Detection System**
* A monitoring system capable of detecting malicious traffic and generating alerts

**IPS: Intrusion Prevention System**
* Enhanced IDS that can not only detect malicious traffic but block it as well

## Detection vs. Prevention

**Detection**
* Functionality that exists in both IPS and IDS
* Requires a set of rules for identification
* Efficient even in the case of many false positives
* Shouldn’t be a part of the traffic’s route
* Efficiently monitors internal networks

**Prevention**
* Functionality that exists only in IPS
* Requires a set of rules for identification
* Efficient only in the case of a few or no false positives
* Should be a part of the traffic’s route
* Efficiently monitors traffic between networks

## IDS Deployment Strategies

* IDS should ingest as much traffic as possible.
* The best location for it is on a switch’s SPAN port.
* SPAN ports mirror the entire traffic of a switch to a single port.

## IPS Deployment Strategies

* IPS should be able to block traffic.
* The best location for it is on a gateway or proxy.
* It is typically integrated in advanced routers. 

# Popular Solutions

## Snort & Suricata

**Snort**
* An open-source IDS maintained by Cisco that is capable of advanced traffic analysis

**Suricata**
* An advanced IDS and IPS capable of offline PCAP processing and various output formats

## Standalone Installation

* Can be installed from a repository or compiled locally
* Supports Windows, MacOS, and many Linux distributions
* Continuously updated installation guides

## pfSense Installation

* Can be installed as a firewall and router
* Installs all additional packages
* Can be integrated with an IDS and IPS

## pfSense Suricata Configuration

* Straightforward configuration when installed as a package
* Rules, alerts, and logs are accessed by tabs.

## Suricata Rules

* Suricata uses the same rule structure as Snort and ET.
* Specific Suricata rules can also be added.

# Detection Methods

## Firewall vs. IPS/IDS

**Firewall**
* Inspects packets based on IPs, ports, source, and destination

**IPS/IDS**
* Inspects packets based on their content and signatures

## Protocol Detection

* The most basic form of detection
* Analyzes the protocol type and headers
* Useful for protocols that do not use encryption
* For encrypted protocols, such as SSH, the content of packages cannot be checked.

## Anomaly Detection

* Searches for irregular protocols on the network, including protocols that don’t match designated ports
* Network traffic analysis is not included in IPS and IDS functionality.

## IPS/IDS Rules

* Rules for IDS and IPS contain source and destination filters.
* The rules include plain text or binary content, as well as alert content and general documentation, all of which can be checked.
* Rules consist of both conditions and alerts.

## Pattern Matching 

* Advanced rules can match binary patterns.
* Such rules are meant to detect malware.
* Advanced rules are not based on checking plain text data or source and destination.

# Working with IPS & IDS

## Fine-Tuning the System

* Creating new rules
* Fixing false positives
* Retrieving information from logs

## False Positives

* Legitimate packages identified as threats
* Misconfigured rules and environments
* Different types for different business logic
* False positives are commonly encountered during the first stages of an investigation.

## Logging Traffic

* Suricata includes traffic logging functionality.
* This is useful in cases where no proxy exists.
* Can be used to perform in-depth investigations.

## Barnyard2

* Suricata can work with Barnyard2.
* Barnyard is a popular spooler used for both Snort and Suricata.
* Barnyard can reduce a workload by performing data parsing.

## External Monitoring

* IPS/IDS logs can be exported as syslogs.
* This enables better log management and information correlation.
* Can be used to collect information from multiple IDS/IPS systems.

# The Analyst’s Role

## What Does an Analyst Do?

* Reviews triggered alerts
* Investigates the cause of an alert
* Determines if an alert is a false positive
* Improves rules and detection processes 

## Analyst Workflow

1. Review triggered rule.
2. Gather additional data from the system.
3. Investigate the alert and its cause.
4. Summarize conclusions about the alert.

## Extensive Analysis

* Check Reputation
* Check Content
* Check Behavior
* Check Metadata