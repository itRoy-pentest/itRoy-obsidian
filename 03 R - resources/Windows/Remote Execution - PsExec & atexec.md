---
tags:
  - windows
  - lateral-movement
  - impacket
---
# Remote Execution - PsExec & atexec

## PsExec.exe (Sysinternals)
- **Ports:** 135, 445, 4915x/TCP.
- **AV detection:** Low (signed by Microsoft).
- **How it works:** Copies a service binary to `ADMIN$` (445/TCP), creates and starts a remote service via `sc.exe` / DCERPC, executes the command, then stops and removes the service and binary.
```cmd
psexec.exe -u admin \\TARGET_IP cmd
psexec.exe -u admin -i 2 \\TARGET_IP shutdown /l
```

## psexec.py (Impacket)
- **Port:** 445/TCP.
- **AV detection:** Higher (default service binary is commonly flagged).
```bash
psexec.py -hashes LM_HASH:NT_HASH domain.local/Administrator@TARGET_IP whoami
psexec.py -file somefile.txt admin@TARGET_IP
```

## atexec.py / at.exe (Task Scheduler)
- **Port:** 445/TCP (via the `atsvc` SMB pipe / DCE/RPC).
- **AV detection:** Lower (uses built-in Task Scheduler; non-interactive).
- **Requirement:** Attacker and target clocks generally need to match (within ~1 minute).
- `at.exe` runs commands blindly; `atexec.py` redirects command output to a file and reads it back over `ADMIN$`.
```bash
atexec.py admin@TARGET_IP ipconfig
```

## Related
- [[Pass-the-Hash (PtH)]]
- [[SMB - Relay and PsExec]]
- [[Lateral vs Vertical Movement]]