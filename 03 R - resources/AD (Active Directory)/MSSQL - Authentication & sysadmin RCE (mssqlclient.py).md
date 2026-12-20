---
tags:
  - active-directory
  - mssql
  - impacket
  - enumeration
---
# MSSQL - Authentication & `sysadmin` RCE (`mssqlclient.py`)

## Guest SMB Enumeration
Using the username `Guest` with an empty password can sometimes authenticate and list accessible shares:
```bash
netexec smb TARGET_IP -u 'Guest' -p '' --shares
smbclient //TARGET_IP/backups -N
```

## Connecting with Impacket `mssqlclient.py`
**`mssqlclient.py`** opens an interactive console to Microsoft SQL Server:
```bash
mssqlclient.py -windows-auth DOMAIN/sql_svc:'PASSWORD'@TARGET_IP
```

## MSSQL Authentication Modes
- **Windows Authentication:** Verifies credentials via NTLM or Kerberos, which SQL Server trusts (use the `-windows-auth` flag).
- **SQL Server Authentication:** Verifies logins stored directly inside SQL Server (e.g., `sa` with a password). Do **not** use `-windows-auth`.

## Checking for `sysadmin` Privileges
```sql
SELECT IS_SRVROLEMEMBER('sysadmin');
```
- A return value of `1` confirms the account has the **`sysadmin`** role, which gives full control over SQL Server and allows OS command execution via **`xp_cmdshell`**.

## Related
- [[Quick Enumeration & Exploitation Commands]]
- [[Windows - WinPEAS & Post-Exploitation Checklist]]