---
tags:
  - active-directory
  - enumeration
---
# AD - Password Lockout Policy Enumeration

Check the account lockout policy before password spraying (anonymous queries do not always work).

```bash
# NetExec
netexec smb DC_IP -u '' -p '' --pass-pol

# rpcclient
rpcclient -U '' -N DC_IP -c 'getdompwinfo'
```
