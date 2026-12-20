---
tags:
  - windows
  - privilege-escalation
  - credentials
---
# Windows - Credential Hunting (findstr & WinPEAS)

Search configuration and text files on disk for hardcoded passwords or secrets.

## Searching with `findstr`
```cmd
cd C:\ & findstr /s /p /i /n /m "password" *.xml *.ini *.txt *.config
```
- `/s` — Search in all subdirectories.
- `/p` — Skip files with non-printable characters.
- `/i` — Case-insensitive search.
- `/n` — Print line numbers for matches.
- `/m` — Print only the filename if it contains a match.

## Automated Enumeration
- **WinPEAS:** Script/binary from `PEASS-ng` that automates privilege escalation and credential discovery (commonly dropped into `%TEMP%`).

## Related
- [[Windows - LSASS & Mimikatz]]
- [[Windows - File Transfer with certutil]]