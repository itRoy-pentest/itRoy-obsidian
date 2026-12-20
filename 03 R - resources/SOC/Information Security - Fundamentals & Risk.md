---
tags:
  - soc
  - infosec
  - fundamentals
  - risk
---
# Information Security - Fundamentals & Risk

**Information Security** is the continuous process of protecting the confidentiality, integrity, and availability of information.

## Parkerian Hexad (6 Properties)
- **CIA Triad:** Confidentiality, Integrity, and Availability.
- **Authenticity:** Verifying that data is genuine and trustworthy.
- **Possession (Control):** Defining ownership and usage rights over information.
- **Utility:** Ensuring information remains useful to its intended users.

## Security Event vs. Security Incident
- **Security Event:** Any logged occurrence in a system related to security (for example, a normal successful user login).
- **Security Incident:** A realized cyber threat (e.g., system compromise) or an unusual event that violates security policy. Investigation confirms whether the activity is expected or malicious.

## Security Policies
Documented principles, rules, and procedures governing how information is managed, protected, and shared. Their main functions are to:
- Define what qualifies as a security incident.
- Assign responsibility for actions and incident response.

## Vulnerabilities & Scoring
- **Technical:** Flaws in software code or system configuration.
- **Organizational:** Gaps in security rules, workflows, or processes.
- **Human:** User mistakes, such as clicking suspicious links.
- **Databases & Standards:** **CVE** (international) and **BDU FSTEC** (Russian equivalent). Severity is commonly rated using **CVSS v3.0** on a scale from `0` to `10` (`10` = critical).

## Threats, Risk & Actors
A **threat** is a set of conditions and actions that can compromise CIA principles. It has three characteristics:
1. **Threat source (subject):** e.g., an attacker.
2. **Threat target (object):** e.g., a database server.
3. **Threat realization:** e.g., unauthorized access to the database.

$$\text{Risk} = \text{Threat Probability} \times \text{Vulnerability Criticality} \times \text{Potential Damage Cost}$$

- **Hacktivists:** Threat actors motivated by drawing attention to social or political issues.

## Related
- [[SOC - Architecture, Types & Maturity Levels]]
- [[Blue Team - Security Tools (EDR, EPP, SIEM, NGFW, IDS)]]