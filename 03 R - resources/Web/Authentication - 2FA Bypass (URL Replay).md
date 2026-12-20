---
tags:
  - web
  - authentication
  - 2fa-bypass
---
# Authentication - 2FA Bypass (URL Replay)

- **Authentication:** Verifying that a user is who they claim to be.
- **Authorization:** Checking whether that user is allowed to perform a specific action.

## Simple 2FA Bypass (Direct URL Access / Parameter Swap)
1. Log in with your own valid credentials and pass through the 2FA step in **Burp Repeater**.
2. Copy the post-2FA/target URL (or exploit endpoint) and note the user identifier inside it.
3. Log out, then log in as the victim up to the 2FA verification prompt.
4. Navigate directly to the saved URL while replacing the ID with the victim's ID.

## Related
- [[2FA & MFA Implementation Flaws]]
- [[Authentication Mechanisms & Weaknesses]]