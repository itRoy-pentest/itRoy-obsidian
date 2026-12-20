---
tags:
  - network
  - anonymity
  - tor
  - defense-evasion
---
# Defense Evasion - Tor, Proxychains & IP Rotation

## Routing Tools Through Tor with ProxyChains
```bash
sudo apt install proxychains tor -y
service tor start   # Starts Tor on default port 9050
```
Edit `/etc/proxychains4.conf`:
```text
proxy_dns
socks4 127.0.0.1 9050
socks5 127.0.0.1 9050
```
Run a tool through Tor:
```bash
proxychains nmap <TARGET_ADDRESS>
```

## Common Attacks Against Tor
1. **Correlation attack:** An entity controlling both the entry and exit nodes links traffic using timing and packet sizes.
2. **Traffic confirmation / watermarking:** An entry node marks traffic (delays or duplicates) and the exit node looks for those marks.
3. **Exit-node attacks:** A malicious exit node attempts to expose your real IP via content spoofing or DNS leaks.

## IP Rotation Options
- **Commercial proxy services:** ProxyRotator, Storm Proxies, Bright Data.
- **Burp Suite plugin:** IP Rotate.
- **CLI tool:** Fireprox.
- **Cloud providers:** Cloud Functions, AWS API Gateway, AWS Lambda.

## Related
- [[Defense Evasion - Stealth & Network Noise Reduction]]
- [[Pivoting - Core Concepts]]