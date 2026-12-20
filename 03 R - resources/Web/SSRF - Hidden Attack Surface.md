---
tags:
  - web
  - ssrf
  - xxe
---
# SSRF - Hidden Attack Surface

- **Partial URLs in parameters:** When an application appends your input to a base URL, use path traversal to reach another internal endpoint:
  ```text
  api_[provider.com/v1/get_info?user=../../../admin](https://provider.com/v1/get_info?user=../../../admin)
  ```
- **URLs inside XML (XXE → SSRF):** Define an external XML entity pointing to an internal address (e.g., `http://192.168.0.1/admin`) so the parser fetches it.
- **`Referer` HTTP header:** Some analytics or logging backends visit the URL in the `Referer` header. Replace it with an internal address (e.g., `http://192.168.8.2/admin`) or a Burp Collaborator domain.

## Related
- [[SSRF - Core Concepts & Filter Bypasses]]
- [[SSRF - Blind SSRF & OAST]]