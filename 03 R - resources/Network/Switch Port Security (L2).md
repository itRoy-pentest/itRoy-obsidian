---
tags:
  - network
  - switching
  - defense
---
# Switch Port Security (L2)

**Port Security** is a Layer 2 (OSI) switch feature that blocks unauthorized MAC addresses and protects against **MAC flooding** (spamming the switch's MAC address table until it overflows).

## Violation Modes
| Mode | Blocks Traffic? | Logs / SNMP Trap? | Shuts Down Port? |
| --- | --- | --- | --- |
| **Protect** | Yes | No | No |
| **Restrict** | Yes | Yes (error counter + SNMP) | No |
| **Shutdown** | Yes | Yes | Yes (port disables completely) |

**Recommended defaults:**
- Servers → `shutdown`
- IP phones → `restrict`
- Dynamic networks → `protect`

## MAC Address Learning Methods
- **Static:** MAC addresses are entered manually into the table.
- **Dynamic:** The switch learns the first MAC address(es) automatically; entries clear on reboot.
- **Sticky:** Learned MAC addresses are saved into the configuration file and persist after a reboot.

## Related
- [[Switching table]]
- [[ARP]]