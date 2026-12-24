# Infrastructure Monitoring Lab (Uptime Kuma)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian_Bookworm-A81D33?style=flat-square&logo=debian&logoColor=white)
![Uptime Kuma](https://img.shields.io/badge/Uptime_Kuma-5CDD8B?style=flat-square&logo=uptimekuma&logoColor=black)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=flat-square&logo=windows11&logoColor=white)

Self-hosted infrastructure and availability monitoring lab built on VMware NAT (`192.168.191.0/24`).  
**DEB01** runs **Uptime Kuma** in Docker to monitor a Windows Server domain controller (**DC01**) and a domain-joined Windows client (**PC01**).

## Topology & Addressing

| Host | Role | OS / Stack | IP Address | Gateway / DNS |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Domain Controller, DNS (`support.local`) | Windows Server | `192.168.191.10` | GW: `192.168.191.2` |
| **PC01** | Domain-joined Client | Windows Client | `192.168.191.20` | GW: `192.168.191.2`, DNS: `192.168.191.10` |
| **DEB01** | Monitoring Host | Debian Bookworm + Docker | `192.168.191.30` | GW: `192.168.191.2` |

## Active Monitors (Uptime Kuma)

- **DC01 - Ping** (`192.168.191.10`) — ICMP reachability and RTT
- **DC01 - TCP** (`192.168.191.10:53`) — DNS service port check
- **PC01 - Ping** (`192.168.191.20`) — ICMP reachability and RTT

## Firewall & Troubleshooting Notes

- **ICMPv4 Echo on PC01:** Windows firewall blocked incoming pings by default, causing initial `Pending` / 100% packet loss in Uptime Kuma. Added an inbound ICMPv4 echo rule (`protocol=icmpv4:8,0` in `netsh advfirewall`).
- **PC01 TCP monitor cleanup:** Removed the extra TCP check on `PC01` because no matching service listener was exposed for portfolio monitoring; kept `DC01 - TCP` (`53`) for service-level verification.

## Simulated Outage Verification

1. Stopped **PC01** (`192.168.191.20`) to verify alerting while **DC01** remained `Up`.
2. Confirmed `PC01 - Ping` transitioned to **Down** (`Destination Host Unreachable`, 100% packet loss).
3. Powered **PC01** back on and verified recovery to **Up**.

## Screenshots

Healthy baseline (`DC01` and `PC01` checks) ![Dashboard](screenshots/kuma-dashboard.png) 
Simulated `PC01` outage (`Down` event) ![PC01 Down](screenshots/kuma-pc01-down.png)
Recovery back to `Up` ![PC01 Recovered](screenshots/kuma-pc01-recovered.png) 
