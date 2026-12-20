---
tags:
  - network
  - pivoting
  - tunneling
---
# ICMP & Tunneling Tools (Socat, GOST)

- **ICMP:** A Layer 3 protocol used for network diagnostics and error reporting (e.g., unreachable hosts). It does not use ports.
- **Socat (`SOcket CAT`):** An upgraded version of `netcat` (`nc`). Beyond basic port connections, it can bridge network sockets, file descriptors, Unix domain sockets, TCP, UDP, and more.
- **GOST (`GO Simple Tunnel`):** A lightweight tunneling tool that creates encrypted proxy tunnels over TCP and UDP.

## Related
- [[Pivoting - Core Concepts]]
- [[Port Forwarding - Netcat Backpipe & Bash dev-tcp]]