---
tags:
  - active-directory
  - privilege-escalation
---
# AD - Alternative Privileged Groups

After obtaining `NT AUTHORITY\SYSTEM` on a host, gather tokens, credentials, and keys to move laterally toward **Domain Admin** / **DCSync**. If you cannot reach Domain Admins directly, look for accounts in these privileged groups:

- **Group Policy Creators Owners**
- **Account Operators**
- **Schema Admins**
- **Event Log Readers**
- **Backup Operators**
- **Remote Management Users**
- **Server Operators**
- **DnsAdmins**

## Related
- [[Trust Relationships & Privileged Groups]]
- [[Core Roles and Attack Path]]
- [[DCSync & NTDS.dit Extraction]]