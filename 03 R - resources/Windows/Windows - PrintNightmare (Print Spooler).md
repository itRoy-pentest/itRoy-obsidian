---
tags:
  - windows
  - privilege-escalation
  - rce
---
# Windows - PrintNightmare (Print Spooler)

**PrintNightmare** is a critical vulnerability in the **Windows Print Spooler** service (`spoolsv`), which runs as **`SYSTEM`**. Loading a malicious DLL through it executes code with `SYSTEM` privileges.

## Impact
- Remote Code Execution (RCE)
- Local Privilege Escalation (LPE)

## Quick Checks
- **On the host:** Check running processes (`ps` / `tasklist`) for `spoolsv`.
- **Remotely (via RPC):** Check for exposed printing RPC interfaces (`MS-RPRN` / `MS-PAR`):
```bash
rpcdump.py @TARGET_IP | egrep 'MS-RPRN|MS-PAR'
```

## Related
- [[Windows - AlwaysInstallElevated]]

