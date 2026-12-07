# Network Traffic Analysis and Investigation Using Wireshark

## Project Overview
This is a beginner-level, hands-on cybersecurity project focused on understanding and analysing network traffic using Wireshark.
The project uses a sample DNS packet capture (PCAP) to explore DNS communication, examine network endpoints and investigate potentially unusual DNS activity.

## Objectives
- Understand packet capture files and network protocols.
- Analyse DNS queries and responses.
- Identify DNS record types and response codes.
- Examine IPv4 endpoints and UDP conversations.
- Investigate repeated DNS queries and unsuccessful DNS resolutions.
- Document technical observations using packet-level evidence.

## Tools Used
- Wireshark
- DNS PCAP sample
- Windows

## Investigation Activities

### 1. PCAP Fundamentals
Explored packet capture structure, packet details and protocol encapsulation.
### 2. DNS Traffic Analysis
Examined DNS queries, responses, transaction IDs, record types and response codes.
### 3. Network Endpoint Analysis
Identified IPv4 endpoints, examined conversations and reviewed UDP traffic.
### 4. DNS Anomaly Investigation
Investigated repeated DNS queries, NXDOMAIN responses and LDAP service discovery requests.

## Key Findings
- Analysed 38 packets, consisting of 19 DNS queries and 19 responses.
- Identified multiple DNS record types, including A, AAAA, MX, TXT, PTR and SRV.
- Examined four IPv4 endpoints and two IPv4 conversations.
- Investigated repeated DNS lookups and unsuccessful hostname resolutions.
- Observed unsuccessful LDAP SRV service discovery lookups.

No malicious activity was established from the available capture.

## Repository Structure
- `screenshots/` – Wireshark investigation screenshots.
- `report/` – Final technical investigation report.
- `pcap/` – Sample capture file, if redistribution is permitted.

## Learning Outcomes
This project provided practical exposure to:

- Network packet inspection.
- DNS traffic analysis.
- Wireshark display filters.
- Network endpoint and conversation analysis.
- Basic investigation and technical documentation.

## Disclaimer
This is an educational, beginner-level project using a sample packet capture. The observations are limited to the supplied capture and should not be interpreted as confirmation of malicious activity.

## PCAP Source
Wireshark Sample Captures:  
https://wiki.wireshark.org/SampleCaptures
