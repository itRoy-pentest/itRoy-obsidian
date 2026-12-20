---
tags:
  - active-directory
  - pentest
---
# AD - Core Roles and Attack Path

- **Domain Controller (DC):** The main server that stores the database of users, password hashes, and groups. The database file is **`NTDS.dit`**. Whoever gets access to it compromises the entire domain.
- **Domain Admin (DA):** An administrator with full control over the current domain. This is usually the final goal.
- **Local Admin (LA):** An administrator on a single PC. They have full control over that PC, but not over the rest of the domain. Getting LA is often an intermediate step toward DA.

## What you CANNOT do without LA
- Dump hashes from memory (`lsass`)
- Dump the local password database (`SAM`)
- Run Mimikatz or similar credential-dumping tools
- Connect to other hosts via PsExec or WMI
- Perform many privilege escalation attacks

## Typical Attack Path
Standard user → Local Admin on one host → Dump hashes → Find a DA hash (or a path to DA) → Domain Admin → DCSync → Full compromise

## Related
- [[Key Ports and Protocols]]
- [[Password Lockout Policy Enumeration]]