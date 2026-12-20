---
tags:
  - windows
  - lateral-movement
---
# Windows - Remote Management (WMI, WinRM, RDP)

- **WMI (Windows Management Instrumentation):** A built-in Windows management system holding a large database of system state and activity. Attackers use it for **enumeration** (gathering information instead of guessing blindly).
- **WinRM (Windows Remote Management):** A built-in modern transport (port 5985) for remote administration.
  - **PowerShell Remoting:** Uses WinRM as its transport to run commands remotely (similar to SSH, but for Windows).
  - **Evil-WinRM:** An offensive tool that connects over WinRM to give an interactive shell.
- **RDP (Remote Desktop Protocol):** Port 3389. Gives full graphical remote access, unlike terminal-only tools.

## Related
- [[Key Ports and Protocols]]2