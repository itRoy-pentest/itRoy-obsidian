---
tags:
  - web
  - path-traversal
  - access-control
  - pentest
---
# Path Traversal & Access Control Basics

## Path Traversal (Directory Traversal)
Allows an attacker to read arbitrary files on the server running the application—such as source code, internal credentials, or sensitive OS files.

If images are normally served from `/var/www/images`, you can traverse up to the filesystem root:
```text
# Linux
[https://insecure-website.com/loadImage?filename=../../../etc/passwd](https://insecure-website.com/loadImage?filename=../../../etc/passwd)

# Windows
[https://insecure-website.com/loadImage?filename=](https://insecure-website.com/loadImage?filename=)..\..\..\windows\win.ini
```

## Access Control vs. Authentication vs. Session Management
- **Authentication:** Verifies that the user is who they claim to be.
- **Session management:** Identifies which subsequent HTTP requests belong to the same user.
- **Access control:** Determines whether the user is allowed to perform the requested action.

## Unprotected Functionality (Client-Side Leaks)
Security by obscurity fails when "hidden" admin URLs are referenced inside client-side JavaScript. Inspecting page source (`Ctrl + U`) can expose them:
```javascript
adminPanelTag.setAttribute('href', '[https://insecure-website.com/administrator-panel-yb556](https://insecure-website.com/administrator-panel-yb556)');
```

## Parameter-Based Access Control
Some applications assign roles on login and store them in client-modifiable locations (hidden form fields, cookies, or query parameters). Changing the value can escalate privileges:
```text
[https://insecure-website.com/login/home.jsp?admin=true](https://insecure-website.com/login/home.jsp?admin=true)
[https://insecure-website.com/login/home.jsp?role=1](https://insecure-website.com/login/home.jsp?role=1)
```

## Related
- [[Horizontal Access Control]]
- [[Vertical Access Control]]
- [[IDOR]]