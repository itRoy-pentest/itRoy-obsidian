---
tags:
  - active-directory
  - windows
  - lateral-movement
---
# Pass-the-Hash (PtH)

**Pass-the-Hash** authenticates to a Windows host or service using a user's **NTLM hash** directly, without cracking it to plaintext.

## Requirements
- Valid NTLM hash (not the empty hash `31d6cfe0d16ae931b73c59d7e0c089c0`).
- Works on domain accounts or the built-in Administrator (RID 500) on modern Windows systems (Windows 7+ with KB2871997 restricts other local admin accounts from remote PtH).

## Supported Services
- **Usually allows RCE:** MSRPC (SMB), DCERPC (WMI), WinRM, MSSQL, RDP (Windows 8.1 / Server 2012 R2+ with Restricted Admin).
- **Typically relay-only:** LDAP, IMAP, HTTP.

## Example (Impacket `psexec.py`)
```bash
psexec.py -hashes LM_HASH:NT_HASH domain.local/Administrator@TARGET_IP whoami
```

## Related
- [[SAM & NTLM Hashes]]
- [[Remote Execution - PsExec & atexec]]
- [[SMB - Relay and PsExec]]