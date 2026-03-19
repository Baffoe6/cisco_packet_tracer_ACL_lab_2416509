# Extended ACL Configuration Lab — Project Index

**Lab ID:** 2416509  
**Course:** Cisco Networking / CCNA Security  
**Topic:** Extended Access Control Lists (ACLs)  
**Platform:** Cisco Packet Tracer  
**Date:** March 19, 2026

---

## Project Files

| File | Description |
|------|-------------|
| [Extended_ACL_Lab_2416509.pkt](Extended_ACL_Lab_2416509.pkt) | Cisco Packet Tracer simulation file — open to run the lab |
| [Extended_ACL_Lab_Report_2416509.md](Extended_ACL_Lab_Report_2416509.md) | **Main lab report** — full theory, configuration, results, and analysis |
| [R0_Startup_Config.txt](R0_Startup_Config.txt) | Complete Cisco IOS startup-config for Router R0 |
| [IP_Addressing_Table.md](IP_Addressing_Table.md) | Full IP addressing scheme for all devices and networks |
| [ACL_Test_Plan.md](ACL_Test_Plan.md) | Comprehensive test plan with 16 test cases and expected results |
| [Troubleshooting_Guide.md](Troubleshooting_Guide.md) | Step-by-step guide for diagnosing and fixing common ACL issues |

---

## Lab Summary

### Network Overview

```
LAN 1 (10.10.10.0/24)   ──[ACL 100 in]──┐
  PC1: 10.10.10.2                        │
  PC2: 10.10.10.3                        │
                                         ├── Router R0 ──[Gig0/2]── Server (10.10.30.2)
LAN 2 (10.10.20.0/24)──[LAN2_ACL in]──  │                          LAN 3: 10.10.30.0/24
  PC0: 10.10.20.2                        ┘
```

### ACL Policies

| ACL         | Interface     | Direction | LAN  | Permits                     | Blocks              |
|-------------|---------------|-----------|------|-----------------------------|---------------------|
| ACL 100     | Gig0/0        | in        | LAN1 | FTP (TCP/21), ICMP → Server | Everything else     |
| LAN2_ACL    | Gig0/1        | in        | LAN2 | HTTP (TCP/80), ICMP → Server| FTP + everything else|

### Traffic Matrix (✅ = Allowed, ❌ = Blocked)

| From → To      | ICMP (Ping) | FTP (21) | HTTP (80) |
|----------------|:-----------:|:--------:|:---------:|
| PC1 → Server   | ✅           | ✅        | ❌         |
| PC1 → PC0/LAN2 | ❌           | ❌        | ❌         |
| PC0 → Server   | ✅           | ❌        | ✅         |
| PC0 → PC1/LAN1 | ❌           | ❌        | ❌         |

---

## Quick Start

1. Open `Extended_ACL_Lab_2416509.pkt` in Cisco Packet Tracer
2. If router is not configured, paste commands from `R0_Startup_Config.txt` into the R0 console
3. Run tests following `ACL_Test_Plan.md`
4. Reference `Troubleshooting_Guide.md` if results are unexpected
5. Read `Extended_ACL_Lab_Report_2416509.md` for full theory and analysis

---

## Key Concepts Covered

- Extended ACL syntax: `access-list [number] [permit|deny] [protocol] [src] [wildcard] [dst] [wildcard] [eq port]`
- Named ACL syntax: `ip access-list extended [name]` with sequence numbers
- Wildcard masks (inverse of subnet mask)
- ACL direction: `in` vs `out` on router interfaces
- ACL placement best practice: extended ACLs near the **source**
- Implicit deny-all at the end of every ACL
- Verifying ACLs: `show access-lists`, `show ip interface`
- Numbered ACL limitation: no per-line editing (must delete and recreate)
- Named ACL advantage: per-sequence-number editing

---

*Lab: Extended ACL Configuration Lab 2416509 | Date: March 19, 2026*
