---
tags:
  - web
  - ssrf
  - oast
  - burp-suite
---
# SSRF - Blind SSRF & OAST

**Blind SSRF** occurs when the server processes your forged request, but you cannot see the response directly (it returns a generic page, empty body, or error). You cannot read data directly from the response, though blind SSRF can still confirm internal reachability or lead to RCE.

## Confirming with OAST (Out-of-Band Application Security Testing)
- Use **Burp Collaborator** (or an Interactsh server) to generate a unique domain and place it in the suspected parameter.
- Check the Collaborator logs for incoming **DNS** and **HTTP** requests.
- **DNS hit, no HTTP hit:** SSRF is typically confirmed, while a firewall is likely blocking outbound HTTP. It is still a valid finding for a report.

## Related
- [[SSRF - Core Concepts & Filter Bypasses]]
- [[SSRF - Hidden Attack Surface]]