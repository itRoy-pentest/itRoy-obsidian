---
tags:
  - network
  - pivoting
  - pentest
---
# Pivoting - Core Concepts

- **Pivoting:** A set of techniques for reaching other network segments from an already compromised host (the "pivot").
- **Proxy Server:** An intermediary server between a client and a target that forwards traffic and hides the client's real IP address.
- **Tunneling:** Encapsulating (and usually encrypting) traffic inside another protocol between two devices.
- **Port Forwarding:** Redirecting network traffic from a port on one node to another node/port.
  - **Common drawbacks:** Unstable connections, limited to Layer 4+ / Layer 7 protocols, traffic can be detected, and firewall/segmentation/port restrictions may apply.
- **Peer-to-Peer (P2P):** A decentralized architecture where each host acts as both client and server; if one node drops, traffic can route through another with no single point of failure.

## Reverse Shell vs. Port Forwarding
- **Reverse Shell (Process Control):** The target connects back to you and executes commands you send (e.g., `ls`).
- **Port Forwarding (Traffic Control):** You expose an internal service (e.g., an internal web app on port `8080`) outside the LAN through a forwarding listener (e.g., port `9000` via `chisel`).

## Built-in vs. External Tools
| Type | Examples | Pros | Cons |
| --- | --- | --- | --- |
| **Built-in / Standard** | `bash`, `zsh`, `powershell`, `nc`, `ssh`, `nmap` | Less suspicious, no need to upload binaries, easier setup | Often unencrypted (e.g., plain `nc`), connections can drop |
| **External / Non-standard** | `chisel`, `gost`, etc. | Encryption support, often supports auto-reconnect | Must be uploaded to the target; more likely to trigger AV/EDR |

## Related
- [[Port Forwarding - Netcat Backpipe & Bash dev-tcp]]
- [[SSH - Remote Port Forwarding (-R)]]