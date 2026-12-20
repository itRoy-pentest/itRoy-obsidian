---
tags:
  - network
  - ssh
  - pivoting
---
# SSH - Dynamic SOCKS Proxy (`-D`)

Creates a local **SOCKS4/SOCKS5** proxy (Layer 5) that routes traffic to any host reachable from the compromised SSH server over an encrypted SSH tunnel.

```bash
ssh -f -N -D 4444 user@10.0.0.1
```
- `-f` — Sends SSH to run in the background so your terminal stays free.
- `-N` — Do not execute remote commands; just keep the tunnel open (useful for tools like BloodHound or ProxyChains).
- `-D 4444` — Opens local port `4444` as a dynamic SOCKS proxy.

## Related
- [[Pivoting - Core Concepts]]
- [[SSH - Remote Port Forwarding (-R)]]