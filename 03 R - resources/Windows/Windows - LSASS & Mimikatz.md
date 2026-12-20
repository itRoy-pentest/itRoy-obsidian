---
tags:
  - windows
  - credentials
  - mimikatz
  - privilege-escalation
---
# Windows - LSASS & Mimikatz

- **LSASS (Local Security Authority Subsystem Service):** The Windows system process (`lsass.exe`) running as `NT AUTHORITY\SYSTEM` that handles authentication. Its memory holds:
  - **NTLM hashes** of logged-on users
  - **Kerberos tickets** (TGT, TGS)
  - **Plaintext passwords** on older Windows systems (e.g., to support HTTP Digest Auth / SSO)
- **SeDebugPrivilege:** A privilege that allows a process to read and write another process's memory. Even administrators cannot read `lsass.exe` by default until this privilege is enabled.

## Mimikatz Usage
**Mimikatz** extracts credentials (NTLM hashes, plaintext passwords, Kerberos tickets, and certificates) from memory.

```text
privilege::debug
sekurlsa::logonPasswords
```
- `privilege::debug` — Enables `SeDebugPrivilege` (requires Administrator rights).
- `sekurlsa::logonPasswords` — Dumps stored hashes and plaintext credentials from LSASS memory.

## Related
- [[SAM & NTLM Hashes]]
- [[Pass-the-Hash (PtH)]]
- [[Windows - File Transfer with certutil]]