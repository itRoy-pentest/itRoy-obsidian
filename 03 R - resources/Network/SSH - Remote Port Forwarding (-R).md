---
tags:
  - network
  - ssh
  - pivoting
---
# SSH - Remote Port Forwarding (`-R`)

Opens a port on the **remote SSH server** and forwards traffic sent to it back through the SSH tunnel.

## Expose a Local Service on a Remote Host
```bash
ssh -R 0.0.0.0:10080:127.0.0.1:80 user@10.0.1.3
```
- Connects to `10.0.1.3` and opens port `10080` on all interfaces (`0.0.0.0`).
- Traffic hitting `10.0.1.3:10080` forwards to `127.0.0.1:80` on your local machine.

## Forward to a Third Remote Host
```bash
ssh -R 0.0.0.0:10033:10.0.2.5:1433 user@10.0.1.3
```
- Opens port `10033` on `10.0.1.3` and forwards traffic to `10.0.2.5:1433` (an internal host reachable from your side).

## Related
- [[Pivoting - Core Concepts]]
- [[Port Forwarding - Netcat Backpipe & Bash dev-tcp]]