---
tags:
  - soc
  - blue-team
  - architecture
---
# SOC - Architecture, Types & Maturity Levels

## The SOC Triad (PPT Framework)
A **SOC (Security Operations Center)** is built around three interconnected domains:
1. **Processes:** Workflows, documentation, role definitions, and access policies that keep operations efficient.
2. **People:** Analysts and administrators, staffing levels, and skill development.
3. **Technologies:** Detection, diagnostics, and response tooling (selection, deployment, and tuning).

### Extended Domains
- **Environment / Physical Space:** Physical location, access control, entry methods, and workplace conditions.
- **Security:** Measures protecting staff, data, and equipment from unauthorized access.
- **Data:** What telemetry is collected, retention periods, access controls, and analysis methods.
- **Capacity / Potential:** Strategy for scaling the SOC, expanding processes, and adopting new technology.

## SOC Classification

### By Service Model
- **In-house:** Built internally from scratch (dedicated hiring, hardware, and full control).
- **Outsourced (MSSP):** Operated by a third-party Managed Security Services Provider.
- **Hybrid:** Combines in-house operations with outsourced coverage for specific tasks.

### By Deployment Location
- **On-premise:** Infrastructure and monitoring systems reside inside the company (can be in-house, outsourced, or hybrid).
- **Cloud:** Infrastructure and tooling run on external cloud servers.

## Maturity Levels
- **Level 1:** Basic event monitoring, primarily using a SIEM; processes are still evolving.
- **Level 2:** Adds structured log monitoring, collection, and incident investigation.
- **Level 3:** Adds documentation, threat intelligence, threat hunting, expanded SIEM stack, and network traffic analysis.
- **Level 4:** Cross-functional operations, regular proactive threat hunting, and tabletop/cyber exercises.
- **Level 5:** Full integration of the above with heavy automation.

## Evolution of Cyber Threat Response
1. **Ad Hoc Security Response:** Reactive handling with no formal SOC.
2. **Security as Additional Duty:** Side task handled by existing staff (e.g., sysadmins reviewing logs).
3. **Distributed SOC:** Specialists and tools spread across locations working together.
4. **Centralized SOC:** Single leadership with clearly defined roles and permissions.
5. **Federated SOC:** Collaborative SOCs that maintain operational autonomy.
6. **Coordinating SOC:** Central body coordinating multiple SOC teams.
7. **Hierarchical SOC:** Multi-tiered organizational SOC structure.
8. **National SOC:** Country-level coordination and defense.

## Related
- [[Information Security - Fundamentals & Risk]]
- [[Blue Team - Security Tools (EDR, EPP, SIEM, NGFW, IDS)]]