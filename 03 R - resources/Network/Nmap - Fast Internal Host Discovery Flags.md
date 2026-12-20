---
tags:
  - network
  - nmap
  - enumeration
---
# Nmap - Fast Internal Host Discovery Flags

```bash
nmap -Pn -n -F -sT --open 192.168.10.0/24
```
- `-Pn` (**No Ping**): Treats all hosts in the subnet as online and skips ICMP discovery. Essential inside corporate networks where ping is commonly blocked.
- `-n` (**No DNS resolution**): Skips reverse DNS lookups to speed up scanning.
- `-F` (**Fast mode**): Scans only the **top 100** most common ports instead of the default 1,000.
- `-sT` (**TCP Connect Scan**): Completes the full TCP three-way handshake (`SYN` → `SYN-ACK` → `ACK`). Useful when running without raw-socket privileges or through a proxy.
- `--open`: Shows only open ports.

## Related
- [[Pivoting - Core Concepts]]
- [[Key Ports and Protocols]]