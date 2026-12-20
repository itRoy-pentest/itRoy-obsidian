---
tags:
  - web
  - command-injection
  - rce
---
# OS Command Injection - Basics

OS command injection lets you append shell commands to an application parameter (for example, using `;` as a command separator):
```text
stockreport.pl 381 29; whoami
```

## Quick Recon Commands
| Purpose | Linux | Windows |
| --- | --- | --- |
| Current user | `whoami` | `whoami` |
| Operating system | `uname -a` | `ver` |
| Network configuration | `ifconfig` | `ipconfig /all` |
| Network connections | `netstat -an` | `netstat -an` |
| Running processes | `ps -ef` | `tasklist` |

## Related
- [[OS Command Injection via Filename]]
- [[File Upload - Web Shells Basics]]