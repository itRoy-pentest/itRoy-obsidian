---
tags:
  - active-directory
  - networking
---
# AD - Key Ports and Protocols

| Port      | Protocol            | Role / What to Check                                                                                                                                |
| --------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 88        | Kerberos            | Indicates a DC. Check [[Kerberos - AS-REP Roasting vs Kerberoasting]].                                                                              |
| 389 / 636 | LDAP / LDAPS        | Enumerate the entire domain structure.                                                                                                              |
| 445       | SMB                 | Windows host. Check shares via [[SMB]] and [[SMB - Relay and PsExec]].                                                                              |
| 135       | RPC                 | Remote Procedure Call. Sends commands/calls to a remote server and returns the result. Used with [[Windows - Remote Management (WMI, WinRM, RDP)]]. |
| 5985      | WinRM               | Windows Remote Management. Used by PowerShell Remoting and Evil-WinRM.                                                                              |
| 3389      | RDP                 | Full graphical remote desktop access (GUI), unlike terminal-only tools.                                                                             |
| 3268      | Global Catalog (GC) | Stores a full copy of its own domain and a partial copy of other domains in the forest. Supports cross-forest LDAP queries.                         |
| 80 / 443  | HTTP / HTTPS        | Web services. Check for **AD CS** (Active Directory Certificate Services) web interfaces to find certificates.                                      |