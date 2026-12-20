---
tags:
  - pentest
  - audit
  - iot
  - cve
---
# Audit - Network & IoT Devices (MikroTik, Teltonika, IP Cameras)

## MikroTik (RouterOS)
Common risks include misconfigurations, outdated firmware, Winbox brute-forcing, and open DNS/NTP services.
- **`CVE-2023-30799`:** Privilege escalation via Winbox or HTTP to super-admin/root on earlier RouterOS v6/v7 versions.
- **`CVE-2018-14847`:** Directory traversal in Winbox (versions prior to `6.42.1`) allowing unauthenticated reading of `user.dat` credentials.
- **`CVE-2018-7445` / `CVE-2018-1156`:** Buffer overflow and RCE in SMB and web interfaces.
- **`CVE-2019-3924`:** Proxy service flaw enabling SSRF-like requests into internal networks.
- **`CVE-2025-10948` / `CVE-2024-54952`:** Memory corruption flaws leading to DoS or RCE.

## Teltonika / 4G LTE Routers (RutOS / OpenWrt)
- **`CVE-2023-32347`:** Command injection in the RutOS web interface yielding root execution.
- **`CVE-2023-43640`:** API authentication bypass allowing unauthorized device control.

## IP Cameras (HiWatch / Hikvision)
Common risks include default credentials (`admin/admin`, `admin/12345`) and unencrypted RTSP streams.
- **`CVE-2021-36260`:** Unauthenticated command injection (RCE as root) in the camera web server.
- **`CVE-2017-7921`:** Authentication bypass allowing config and password hash retrieval via `/System/configurationFile?auth=YWRtaW46MTEK`.

## VPN & Tunneling Audit Checks
- Protocol downgrade risks (PPTP, L2TP without IPsec).
- Weak authentication (PSK vulnerable to brute-forcing in IKEv1 Aggressive Mode).
- VPN traffic leaks when the tunnel drops (verify Kill Switch behavior).
- Missing PFS (Perfect Forward Secrecy), allowing past traffic decryption if session keys leak.

## Related
- [[Audit - Wireless, RF & CAN Bus Testing]]
- [[CVE Watchlist & Pentest Bookmarks]]