---
tags:
  - network
  - smb
  - windows
---
# SMB (Server Message Block)

- **Port:** 445/TCP (legacy NetBIOS uses 139/TCP).
- **Purpose:** File sharing, printer sharing, and inter-process communication on a local network.
- **SMB vs. FTP:** With SMB you can interact with and edit files directly without downloading them first; FTP requires transferring the file first.

## Share Types
- **Custom shares (`Sharename`):** Folders created manually by an admin pointing to real directories on disk.
- **Default administrative shares (`Sharename$`):** Hidden by default and created by Windows:
  - `C$` — Root of the `C:\` drive.
  - `ADMIN$` — Maps to `C:\Windows` (used by admins for remote management).
  - `IPC$` — Inter-Process Communication channel used for remote service calls.

## Basic Enumeration
```bash
# List shares anonymously / as Guest
netexec smb TARGET_IP -u 'Guest' -p '' --shares

# Connect to a share with smbclient
smbclient //TARGET_IP/share_name -N
```
