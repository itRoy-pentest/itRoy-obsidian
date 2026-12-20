---
tags:
  - web
  - sqli
  - waf-bypass
  - second-order
---
# SQLi - XML Encoding WAF Bypass & Second-Order SQLi

## Bypassing a WAF with XML Encoding
A **WAF (Web Application Firewall)** often blocks obvious SQL keywords in plain HTTP parameters. When an endpoint accepts XML, you can obfuscate the SQL payload using XML hex entities (e.g., via Burp's Hackvertor `<@hex_entities>` tag) so the WAF misses it, while the XML parser decodes it before passing it to the database:

```xml
<@hex_entities>
	UNION SELECT password FROM users--
</@hex_entities>
```

## Second-Order SQL Injection
- **First-order SQLi:** Your payload executes immediately in the same HTTP request (e.g., `' OR 1=1--`).
- **Second-order SQLi:** Your payload is safely stored in the database first (for example, registering a username like `admin'--`). Because it came from the database, the app treats it as trusted data later and executes it unsafely when processing another action.

## Related
- [[SQLi - Core Concepts & Commenting Out Queries]]
- [[SQLi - Prevention (Parameterized Queries)]]