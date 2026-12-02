# Secure Enterprise Network Home Lab

A guided Cisco Packet Tracer home lab modelling a headquarters and branch office. Built and tested between 28 November and 2 December 2026 to develop practical networking, troubleshooting and network security skills.

![Final Packet Tracer topology](33_Final_Enterprise_Network_Topology.png)

## Lab scope

- 2 Cisco 1941 routers, 3 Cisco 2960-24TT switches, 6 PCs and 1 server.
- Five VLAN IDs (Administration, Finance, Servers, Branch Staff and Management) across seven IPv4 subnets using VLSM.
- IEEE 802.1Q trunks, router-on-a-stick, management SVIs and six static routes across a simulated WAN.
- SSH v2 with 2048-bit RSA keys and local authentication on all five network devices.
- Standard ACL 10 on VTY lines and extended ACL 100 for departmental traffic filtering.

## Security policy and validation

| Test | Observed result |
| --- | --- |
| Administration PC0 → all five network devices via SSH | 5 successful logins |
| Finance PC2 → all five network devices via SSH | 5 connections refused |
| Branch PC4 → BR-SW1 via SSH | Connection refused |
| Branch PC4 → Finance PC2 and PC3 via ICMP | 0/4 replies each; blocked |
| Branch PC4 → Server0 via ICMP | 4/4 replies on retest; allowed |
| Branch PC4 → Administration PC0 via ICMP | 4/4 replies; allowed |
| BR-R1 inbound ACL 100 | 8 deny and 8 permit matches at the captured checkpoint |

## Troubleshooting

I investigated a failed SSH connection to BR-SW1, identified missing RSA keys and corrected the configuration. I also corrected an ACL test that had been initiated from an existing router SSH session rather than the intended PC. Configuration and connectivity were verified with Cisco IOS show commands, ping and traceroute. The startup configuration was saved on all five network devices.

## Documentation and evidence

- [Technical documentation (PDF)](Cisco_Enterprise_Network_Technical_Documentation.pdf) — addressing plan, routing, security configuration, test results and limitations.
- [Selected screenshots](screenshots/) — representative configuration and verification evidence. File numbers correspond to the original lab evidence log; this is a curated subset, not the complete log.

## Limitations

This is a simulation, not a production deployment. The extended ACL is stateless and may also block return traffic from Branch Staff to Finance. Server connectivity was tested using ICMP, not application services. Local password authentication is used; no real credentials are published. Full reload persistence was not retested. The original Packet Tracer project is kept separately.
