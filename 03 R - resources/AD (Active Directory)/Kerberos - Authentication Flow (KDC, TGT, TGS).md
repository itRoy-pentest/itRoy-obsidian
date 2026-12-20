---
tags:
  - active-directory
  - kerberos
---
# Kerberos - Authentication Flow (KDC, TGT, TGS)

- **Key Distribution Center (KDC):** The Domain Controller service that issues tickets. Passwords are never sent over the network (neither in plaintext nor as hashes) to prevent interception.
- **AS-REQ (Authentication Service Request):** The client encrypts the current timestamp with the user's password hash and sends it to the DC. The DC verifies the timestamp using its copy of the hash.
- **AS-REP (Authentication Service Response):** The DC returns a **TGT (Ticket Granting Ticket)**, which is typically valid for 10 hours by default.
- **TGS (Ticket Granting Service) Ticket:** Requested using the TGT to access a specific service (e.g., file server or email). Once received, the TGS is cached in RAM for reuse during the session.

## Related
- [[Kerberos - AS-REP Roasting vs Kerberoasting]]
- [[Kerbrute - User Enumeration]]
- [[Key Ports and Protocols]]

