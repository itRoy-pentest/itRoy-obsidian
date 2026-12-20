---
tags:
  - network
  - windows
  - smb
  - enumeration
---
# Windows File & RPC Protocols (MSRPC, FTP, NetBIOS, SMB)

- **MSRPC (`135/tcp`):** A Windows mechanism allowing one program to invoke functions of another program, even across different networks or subnets.
- **FTP (`21/tcp`):** A file transfer protocol for uploading and downloading files between hosts.
- **NetBIOS (`139/tcp`):** A legacy Windows transport protocol historically used for file sharing within a single local network.
- **SMB (`445/tcp`):** A protocol for local file sharing, inter-process communication (IPC), and network resource access.

## SMB vs. FTP
- **SMB:** Grants direct access to shared files—you can interact with and modify them without downloading the entire file first.
- **FTP:** More limited; requires downloading files locally to interact with them and re-uploading changes.

## `smbclient`
A Linux/Unix client commonly used in Windows penetration testing to:
- Enumerate SMB shares
- Test authentication
- Transfer files and interact with Windows shares via an interactive shell
- Automate share checks with scripts

*Topics to read later:* SFTP, NFS, FTPS, Samba.

## Related
- [[SMB]]
- [[SMB - Relay and PsExec]]
- [[Key Ports and Protocols]]