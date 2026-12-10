
# Network Connectivity Diagnostics

## Scenario
An employee reports being unable to access the internet.
The objective is to diagnose potential network connectivity
and DNS resolution issues in a Windows environment.

## Tools Used
- Windows Command Prompt
- ipconfig
- ping
- nslookup

## Troubleshooting Procedures

### 1. Verify Network Configuration
Command: `ipconfig`

Verified that the computer had a valid IPv4 address,
subnet mask, and default gateway.

### 2. Test External Connectivity
Command: `ping 8.8.8.8`

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average latency: 35 ms

### 3. Verify DNS Resolution
Command: `nslookup google.com`

Successfully resolved the domain name to IPv4
and IPv6 addresses.

### 4. Test Domain Reachability
Command: `ping google.com`

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average latency: 15 ms

## Conclusion
All diagnostic tests passed. Network connectivity
and DNS resolution were functioning correctly.
No connectivity issues were detected during testing.

## Skills Demonstrated
- Network troubleshooting
- IP configuration analysis
- DNS diagnostics
- Packet loss and latency analysis
- Technical documentation


## Screenshots

### Network Configuration
![Network Configuration](network-configuration.png)

### Connectivity and DNS Testing
![Connectivity and DNS Testing](connectivity-and-dns.png)

