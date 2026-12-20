---
tags:
  - network
  - windows
  - smb
  - enumeration
---
# Windows Name Resolution (NetBIOS, NBT-NS, LLMNR) & MS17-010

- **DNS:** Translates domain names into IP addresses.
- **NetBIOS:** Legacy protocol used to register names and locate neighboring hosts on a local network.
- **NBT (NetBIOS over TCP/IP):** Maps NetBIOS requests onto TCP/IP.
- **NBT-NS (NetBIOS Name Service):** Windows protocol that resolves NetBIOS names to IP addresses on the local network.
- **LLMNR (Link-Local Multicast Name Resolution):** Serverless name resolution; broadcasts queries to all devices on the **local network only** when DNS fails.
- **MS17-010 (EternalBlue):** Security update patching critical vulnerabilities in Windows **SMBv1** that allow remote code execution (RCE) via crafted SMBv1 packets.

## Related
- [[SMB]]
- [[SMB - Relay and PsExec]]
- [[Nmap - Fast Internal Host Discovery Flags]]