---
tags:
  - active-directory
  - kerberos
  - enumeration
---
# Kerbrute - User Enumeration

**Kerbrute** enumerates and brute-forces domain usernames over Kerberos with low noise and without triggering account lockout (when only testing usernames).

- **How it works:** It sends TGT requests for each username in a list. The DC returns different error responses depending on whether the account exists.

```bash
kerbrute userenum -d domain.local --dc DC_IP userlist.txt
```
- `-d` — Target domain name.
- `--dc` — Domain Controller IP address.

## Related
- [[Kerberos - Authentication Flow (KDC, TGT, TGS)]]
- [[Password Lockout Policy Enumeration]]