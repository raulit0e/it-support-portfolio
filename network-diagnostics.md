# Network Diagnostics Report

**Date**: 11.30.2026
**Environment**: Windows 11, Home Network

## Overview

This report documents network diagnostic commands used to verify connectivity and identify potential issues on a Windows workstation. These are the first commands a help desk technician runs when a user reports network problems.

## 1. ipconfig /all

**What it does**: Displays all network adapter configurations including IP address, subnet mask, default gateway, DNS servers, and DHCP status.

**Command**:
```
ipconfig /all
```

**Key Findings**:
- **Adapter**: Realtek Gaming 2.5GbE Family Controller
- **IPv4 Address**: 192.168.0.94
- **Subnet Mask**: 255.255.255.0
- **Default Gateway**: 192.168.1.1
- **DNS Servers**: 192.168.0.1
- **DHCP Enabled**: Yes

**What this tells me**: The workstation has a valid IP address in the local network range, confirming it received an address from the DHCP server (the router). The default gateway is reachable, which means local network connectivity should be working.

## 2. ping google.com

**What it does**: Sends four ICMP echo request packets to google.com to test internet connectivity and measure response time.

**Command**:
```
ping google.com
```

**Key Findings**:
- **Packets Sent/Received/Lost**: 4/4/0
- **Average Response Time**: 59ms

**What this tells me**: All packets returned successfully with low latency, confirming the workstation can reach the internet and DNS is resolving domain names correctly.

## 3. tracert google.com

**What it does**: Traces the route packets take from your PC to google.com, showing every network hop along the way.

**Command**:
```
tracert google.com
```

**Key Findings**:
- **Total Hops**: 6
- **First Hop**: 192.168.0.1 - local router
- **Notable Hops**: ISP gateway at hop 2-3

**What this tells me**: The route to Google completes successfully. The first hop is the local gateway, confirming local network connectivity. No timeouts or excessive latency at any hop, indicating a healthy network path.

## 4. nslookup google.com

**What it does**: Queries the configured DNS server to resolve a domain name to an IP address.

**Command**:
```
nslookup google.com
```

**Key Findings**:
- **DNS Server Used**: 94.140.14.14
- **Resolved Address**: 172.253.124.139

**What this tells me**: DNS resolution is working correctly. The domain name google.com resolves to a valid IP address, confirming the DNS server is reachable and responding.

## Summary

All four diagnostic commands returned healthy results. This workstation has valid network configuration, internet connectivity, a working route to external servers, and functioning DNS resolution. If a user reported connectivity issues on this machine, these results would confirm the local configuration is not the problem, and investigation should move to the specific application or service the user is trying to reach.