---
tags:
  - active-directory
  - architecture
  - privilege-escalation
---
# AD - Trust Relationships & Privileged Groups

## Trust Relationships
A **trust relationship** defines access rights between domains or forests.
- **Transitive trust:** If Domain A trusts Domain B, and Domain B trusts Domain C, then **Domain A automatically trusts Domain C**.
- **Non-transitive trust:** Trust applies **only** to the two directly connected domains (A does not automatically trust C).

## Core Privileged Groups
1. **Enterprise Admins:** Built-in forest-level group with full administrative control over **all domains in the forest**.
2. **Builtin\Administrators:** Built-in group managing Domain Controllers and AD infrastructure itself.
3. **Domain Admins (DA):** Full control over a single domain; automatically members of local administrators on every domain-joined computer.

> **Pentest mindset:** Domain Admin ≠ end of the pentest. Compromising the DC proves total impact, but the real goal is usually **business-critical data** (1C/ERP databases, banking systems, executive email)—which you can sometimes reach without being DA.

## Related
- [[Core Roles and Attack Path]]
- [[Core Protocols & Directory Services]]