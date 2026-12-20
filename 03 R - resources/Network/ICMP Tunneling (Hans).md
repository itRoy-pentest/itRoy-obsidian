---
tags:
  - network
  - pivoting
  - icmp
  - tunneling
---
# ICMP Tunneling (Hans)

An **ICMP tunnel** creates a covert channel by encapsulating IPv4 traffic inside ICMP echo (ping) packets. Useful when general outbound traffic is blocked but pings are allowed.

## Hans Usage (as root)
```bash
# Server (creates a tun interface assigned 10.1.2.1)
./hans -s 10.1.2.0 -p password

# Client (creates a tun interface with an IP from 10.1.2.0/24)
./hans -c server_address -p password
```
Once connected, you can run a proxy on the server or route traffic via NAT to reach other networks.

## Related
- [[ICMP & Tunneling Tools (Socat, GOST)]]
- [[DNS Tunneling (dnscat2 & Iodine)]]