---
tags:
  - windows
  - active-directory
  - pentest
---
# Lateral vs. Vertical Movement

- **Lateral Movement:** Moving from one compromised host to another with the **same level of privileges**. It typically combines two steps:
  1. Extracting credentials or secrets after gaining access.
  2. Authenticated remote code execution (RCE) on other hosts.
- **Vertical Movement:** Escalating privileges on the **same host** (e.g., standard user → local admin / `SYSTEM`).

## Typical Flow
Use lateral movement to reach a target machine, then use vertical movement on that host to escalate privileges.

## Related
- [[Core Roles and Attack Path]]
- [[Pass-the-Hash (PtH)]]
- [[Remote Execution - PsExec & atexec]]