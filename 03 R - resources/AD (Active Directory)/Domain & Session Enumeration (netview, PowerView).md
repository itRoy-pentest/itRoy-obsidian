---
tags:
  - active-directory
  - enumeration
  - powerview
  - impacket
---
# AD - Domain & Session Enumeration (`netview`, PowerView)

## What to Enumerate in a Domain
- Domain & Forest
- Domain Controllers
- Domain Policies & GPOs (Group Policy Objects)
- Users, Computers, and Groups
- OUs (Organizational Units)
- ACLs (Access Control Lists)
- Trusts (Trust Relationships)
- User Sessions
- DNS

## Session Enumeration with Impacket `netview.py`
```bash
# Check active sessions on a single host (prompts for password)
netview.py -target 192.168.1.10 username

# Enumerate all domain machines and their active sessions
netview.py domain.local/username
```

## Session Enumeration with PowerView (PowerSploit)
```powershell
Get-NetLoggedon -ComputerName <servername>
Get-NetSession -ComputerName <servername>
Get-LoggedOnLocal -ComputerName <servername>
Get-LastLoggedon -ComputerName <servername>
Get-NetRDPSession -ComputerName <servername>
```

## Related
- [[PowerView - Loading & Execution Policy]]
- [[Quick Enumeration & Exploitation Commands]]
- [[Trust Relationships & Privileged Groups]]