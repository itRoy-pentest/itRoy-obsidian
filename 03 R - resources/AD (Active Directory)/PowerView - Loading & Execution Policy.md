---
tags:
  - active-directory
  - powershell
  - enumeration
---
# PowerView - Loading & Execution Policy

**PowerView** is a PowerShell script used to enumerate Active Directory domain objects.

## Disable Execution Policy & Load into Memory
```powershell
powershell -ep bypass
. .\PowerView.ps1
```
- `-ep bypass` — Bypasses PowerShell's default Execution Policy, which blocks running scripts.
- `. .\` (dot-sourcing) — Loads the script directly into the current session's memory so its functions stay available.

## Related
- [[Quick Enumeration & Exploitation Commands]]
- [[Windows - Remote Management (WMI, WinRM, RDP)]]
