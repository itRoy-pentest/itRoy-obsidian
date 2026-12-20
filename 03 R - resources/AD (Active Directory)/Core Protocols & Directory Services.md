---
tags:
  - active-directory
  - architecture
---
# AD Core Protocols & Directory Services

- **Directory:** A hierarchical database storing information about network objects (users, computers, printers, policies).
- **Directory Service:** The combination of two parts:
  1. The centralized database storing all network data (names, password hashes, computer names).
  2. The software services and protocols that receive queries, process them, and return responses.
- **Active Directory (AD):** Microsoft's directory service and management system for Windows networks.
- **Objects & Attributes:** Objects are entities (user, computer, printer); attributes are their properties (name, password hash, IP).
- **Schema:** The blueprint defining which attributes an object must have.
- **Domain:** An administrative boundary containing objects governed by the same policies and admins.
- **Forest:** A collection of domains that share a common schema and trust each other.
- **Replication:** Synchronization of changes between Domain Controllers using the **MS-DRSR** protocol (cannot be disabled).

## Related
- [[Key Ports and Protocols]]
- [[Core Roles and Attack Path]]