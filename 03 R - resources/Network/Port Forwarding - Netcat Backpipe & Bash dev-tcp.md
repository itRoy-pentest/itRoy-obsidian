---
tags:
  - network
  - pivoting
  - linux
---
# Port Forwarding - Netcat Backpipe & Bash `/dev/tcp`

## Netcat Relay with a Named Pipe (FIFO)
```bash
mknod backpipe p
nc -lvnp 443 0<backpipe | nc -lvnp 3333 1>&backpipe
```
- `mknod backpipe p` — Creates a named pipe (`FIFO` file) in Linux.
- `0<backpipe` — Reads input from the pipe.
- `1>&backpipe` — Redirects output back into the pipe so traffic relays bidirectionally between port `443` and port `3333`.

## Bash `/dev/tcp` Alternative
```bash
exec 3<>/dev/tcp/192.168.1.2/443
exec 4<>/dev/tcp/0.0.0.0/3333
cat <&3 >&4 &
cat <&4 >&3 &
```
- `exec 3<>` / `exec 4<>` — Opens bidirectional file descriptors bound to the external host and the jump host port.
- `cat <&3 >&4 &` and `cat <&4 >&3 &` — Relays input/output between the two descriptors in the background.

## Related
- [[Pivoting - Core Concepts]]
- [[SSH - Remote Port Forwarding (-R)]]