# Network Traffic Analysis Report

## Overview
This report summarizes the analysis of network traffic captured using Wireshark.

## Protocols Identified
1. **DNS (Domain Name System)**
   - Packets querying and resolving hostnames.
   - Example: Query for `www.example.com`.

2. **TCP (Transmission Control Protocol)**
   - Reliable transport protocol.
   - Seen in HTTP requests and acknowledgments.

3. **HTTP (HyperText Transfer Protocol)**
   - Application-level protocol for web browsing.
   - Example: HTTP GET request to a website.

## Sample Packet Details
- **DNS Query:** Source: `192.168.x.x`, Destination: `8.8.8.8`, Query: `example.com`
- **TCP Handshake:** SYN → SYN/ACK → ACK between client and server.
- **HTTP GET:** Request for `/index.html` on port 80.

## Conclusion
The capture demonstrated different layers of communication:
- Application layer: HTTP, DNS  
- Transport layer: TCP  
- Network layer: IP  

This shows how multiple protocols interact to enable basic web browsing and connectivity.
