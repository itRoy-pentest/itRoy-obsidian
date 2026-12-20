---
tags:
  - windows
  - credentials
  - hashes
---
# SAM & NTLM Hashes

- **SAM (Security Account Manager):** The database storing **local** user password hashes.
  - File path: `C:\Windows\System32\config\SAM` (no file extension).
  - Registry hive: `HKLM\SAM` (domain admin hashes are **not** stored here—those live in `NTDS.dit` on the DC, though they can still appear in `lsass.exe` memory).
  - Account hashes are stored in `HKLM\SAM\SAM\Domains\Account\Users\[RID]\V` (the V-block) and encrypted with the bootkey/syskey (RC4 on older Windows versions).
- **Access:** Even an Administrator cannot open `HKLM\SAM` directly in `regedit.exe` (only `SYSTEM` can), though `reg.exe` can export the hives for offline extraction.

## Extracted Hash Format
```text
Username:RID:LM-hash:NTLM-hash:::
```
Example of an empty password hash:
```text
admin:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
```
- `aad3b435b51404eeaad3b435b51404ee` — Empty **LM** hash (LM is disabled by default since Windows Vista/7).
- `31d6cfe0d16ae931b73c59d7e0c089c0` — Empty **NTLM** hash (discard these for remote login attempts).

## NTLM vs. NetNTLMv2
- Standard **NTLM hashes** (from `SAM`, `lsass.exe`, or `NTDS.dit`) are not sent over the network directly and **can** be used for Pass-the-Hash.
- **NetNTLM / NetNTLMv2** challenge-response hashes are transmitted over the network; they are single-use and **cannot** be used for Pass-the-Hash (use **NTLM relay** instead).

## Related
- [[Pass-the-Hash (PtH)]]
- [[Core Roles and Attack Path]]