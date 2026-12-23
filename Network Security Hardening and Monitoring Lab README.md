# Network Security Hardening and Monitoring Lab

A segmented campus LAN built and secured in Cisco Packet Tracer, with Layer 2 protections, access control, secure management and centralized logging. Each control was tested with simulated attacks.

## Tools

- Cisco Packet Tracer
- Cisco 2911 router and 2960 switch
- Syslog and NTP (on a Server-PT)

## Network design

| VLAN | Purpose | Subnet | Gateway |
| --- | --- | --- | --- |
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Guest | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

The router connects to the switch over a single trunk link (G0/0 to G0/1) and routes between VLANs using subinterfaces (router-on-a-stick). The router also provides DHCP for the staff and guest VLANs. The server (192.168.30.10) hosts Syslog and NTP.

## What was implemented

### Segmentation and routing

- VLANs for staff, guests, servers and management
- Router-on-a-stick inter-VLAN routing with 802.1Q subinterfaces
- DHCP pools on the router with excluded address ranges
- Trunk with an unused native VLAN (999) and an allowed VLAN list

### Layer 2 protections

- Port security with sticky MAC addresses, maximum one per port, violation mode shutdown
- DHCP snooping on VLANs 10 and 20, with the trunk port trusted
- Dynamic ARP Inspection on VLANs 10 and 20

### Device hardening

- SSH version 2 only, Telnet disabled on all VTY lines
- Local AAA accounts
- Encrypted passwords (enable secret, service password-encryption)

### Access control

- Extended ACL on the guest subinterface that blocks guests from the server and management VLANs and from SSH to any device, while still allowing internet-style traffic and DHCP

### Logging and time

- NTP server on the server VLAN, with devices synchronized to it
- Syslog sent to the central server with millisecond timestamps

## Test results

| Test | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| Rogue DHCP server on Fa0/15 | Guest keeps the real gateway | Guest1 received 192.168.20.11 with gateway 192.168.20.1 | Pass |
| Unauthorized device on Fa0/1 | Port shuts down | Ping failed and the port went down (port security violation) | Pass |
| ARP inspection (static IP on a guest PC) | Traffic blocked | Ping succeeded, although inspection shows Enabled and Active | Not enforced (Packet Tracer limitation) |
| Guest to server VLAN | Blocked | Ping failed | Pass |
| Staff to server VLAN | Allowed | Ping succeeded | Pass |
| Telnet to switch | Refused | Refused | Pass |
| SSH to switch | Allowed | Login succeeded | Pass |
| NTP | Clock synchronized | Synchronized to 192.168.30.10, stratum 2 | Pass |
| Syslog | Timestamped entries on server | Entries received from 192.168.99.2 | Pass |

## Known limitation

Dynamic ARP Inspection was configured and shows as Enabled and Active, but Packet Tracer did not drop the spoofed traffic in testing, even with source MAC, destination MAC and IP validation turned on. This is believed to be a simulator limitation, since full ARP inspection enforcement is not reliably supported in Packet Tracer. The control should be re-tested on real hardware or a more complete emulator.

## Useful verification commands

- show vlan brief
- show ip dhcp snooping binding
- show port-security interface fa0/1
- show ip arp inspection vlan 20
- show access-lists
- show ntp status
- show logging

## Files

- The Packet Tracer file (.pkt)
- A screenshots folder with evidence for each test
- Configuration files for the router and switch

## What I learned

- How Layer 2 attacks such as rogue DHCP servers and unauthorized devices work, and how snooping and port security stop them
- Why the trunk port must be trusted for DHCP snooping
- Why an ACL is best placed close to the traffic source
- How to document test results honestly, including where a tool falls short
