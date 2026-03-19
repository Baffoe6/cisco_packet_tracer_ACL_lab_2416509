# ACL Test Plan — Extended ACL Lab 2416509

**Lab:** Extended ACL Configuration Lab 2416509  
**Date:** March 19, 2026  
**Tester:** Student  
**Platform:** Cisco Packet Tracer

---

## Pre-Test Checklist

Before running any tests, confirm the following:

- [ ] Router R0 interfaces are all `up/up` (`show ip interface brief`)
- [ ] PC1 IP: `10.10.10.2`, Gateway: `10.10.10.1`
- [ ] PC2 IP: `10.10.10.3`, Gateway: `10.10.10.1`
- [ ] PC0 IP: `10.10.20.2`, Gateway: `10.10.20.1`
- [ ] Server IP: `10.10.30.2`, Gateway: `10.10.30.1`
- [ ] Server has FTP and HTTP services enabled
- [ ] ACL 100 is applied **inbound** on `GigabitEthernet0/0`
- [ ] LAN2_ACL is applied **inbound** on `GigabitEthernet0/1`
- [ ] Confirm with: `show ip interface GigabitEthernet0/0` and `show ip interface GigabitEthernet0/1`

---

## Test Cases

### GROUP 1 — PC1 Tests (LAN1 → Various Destinations)

| TC # | Test Description             | Source | Destination | Protocol | Port | Expected Result | Matched ACL Rule | Pass/Fail |
|------|------------------------------|--------|-------------|----------|------|-----------------|------------------|-----------|
| TC-01 | PC1 ping to Server          | PC1 (10.10.10.2) | Server (10.10.30.2) | ICMP | —  | **PASS** (Ping replies) | ACL 100 Rule 20 (Permit ICMP) | |
| TC-02 | PC1 FTP to Server           | PC1 (10.10.10.2) | Server (10.10.30.2) | TCP  | 21 | **PASS** (FTP connected) | ACL 100 Rule 10 (Permit TCP/21) | |
| TC-03 | PC1 HTTP to Server          | PC1 (10.10.10.2) | Server (10.10.30.2) | TCP  | 80 | **FAIL** (Blocked) | ACL 100 Implicit Deny | |
| TC-04 | PC1 ping to PC0 (LAN2)      | PC1 (10.10.10.2) | PC0 (10.10.20.2)   | ICMP | —  | **FAIL** (Blocked) | ACL 100 Implicit Deny (dest not 10.10.30.x) | |
| TC-05 | PC1 ping to R0 Gig0/0       | PC1 (10.10.10.2) | R0 (10.10.10.1)    | ICMP | —  | **PASS** (Same subnet, not routed) | No ACL (local) | |

---

### GROUP 2 — PC0 Tests (LAN2 → Various Destinations)

| TC # | Test Description             | Source | Destination | Protocol | Port | Expected Result | Matched ACL Rule | Pass/Fail |
|------|------------------------------|--------|-------------|----------|------|-----------------|------------------|-----------|
| TC-06 | PC0 ping to Server          | PC0 (10.10.20.2) | Server (10.10.30.2) | ICMP | —  | **PASS** (Ping replies) | LAN2_ACL Rule 20 (Permit ICMP) | |
| TC-07 | PC0 HTTP to Server          | PC0 (10.10.20.2) | Server (10.10.30.2) | TCP  | 80 | **PASS** (Web page loads) | LAN2_ACL Rule 10 (Permit TCP/80) | |
| TC-08 | PC0 FTP to Server           | PC0 (10.10.20.2) | Server (10.10.30.2) | TCP  | 21 | **FAIL** (Blocked) | LAN2_ACL Rule 30 (Deny TCP/21) | |
| TC-09 | PC0 ping to PC1 (LAN1)      | PC0 (10.10.20.2) | PC1 (10.10.10.2)   | ICMP | —  | **FAIL** (Blocked) | LAN2_ACL Rule 40 (Deny IP any) | |
| TC-10 | PC0 ping to R0 Gig0/1       | PC0 (10.10.20.2) | R0 (10.10.20.1)    | ICMP | —  | **PASS** (Same subnet, not routed) | No ACL (local) | |

---

### GROUP 3 — Verification & Integrity Tests

| TC # | Test Description             | Command / Action | Expected Output | Pass/Fail |
|------|------------------------------|------------------|-----------------|-----------|
| TC-11 | ACL 100 hit counters increment after TC-01/TC-02 | `R0# show access-lists` | Match counters for rules 10 and 20 are non-zero | |
| TC-12 | LAN2_ACL hit counters increment after TC-06–TC-09 | `R0# show access-lists` | Match counters for rules 10, 20, 30, 40 are non-zero | |
| TC-13 | ACL 100 applied to Gig0/0 inbound | `R0# show ip interface GigabitEthernet0/0` | Output shows: `Inbound access list is 100` | |
| TC-14 | LAN2_ACL applied to Gig0/1 inbound | `R0# show ip interface GigabitEthernet0/1` | Output shows: `Inbound access list is LAN2_ACL` | |
| TC-15 | No ACL on Gig0/2 | `R0# show ip interface GigabitEthernet0/2` | Output shows: `Inbound access list is not set` | |
| TC-16 | Running config matches expected | `R0# show running-config \| section access` | ACL 100 and LAN2_ACL statements present and correct | |

---

## Test Execution Steps

### How to Run Ping in Cisco Packet Tracer (PC Command Prompt)

```
Click PC → Desktop tab → Command Prompt

> ping 10.10.30.2          // Ping to Server
> ping 10.10.20.2          // Ping to PC0
```

### How to Run FTP in Cisco Packet Tracer

```
Click PC → Desktop tab → Command Prompt

> ftp 10.10.30.2
Username: cisco
Password: cisco
> (Connected: success)  OR  > (Refused/timeout: blocked)
```

### How to Run HTTP in Cisco Packet Tracer

```
Click PC → Desktop tab → Web Browser

Enter URL: http://10.10.30.2
> (Page loads: success)  OR  (Request timeout: blocked)
```

---

## Test Results Summary

| Test Group | Total Tests | Expected Pass | Expected Fail | Actual Pass | Actual Fail | Status |
|------------|-------------|---------------|---------------|-------------|-------------|--------|
| GROUP 1 (PC1) | 5         | 2             | 3             |             |             |        |
| GROUP 2 (PC0) | 5         | 3             | 2             |             |             |        |
| GROUP 3 (Verification) | 6 | 6           | 0             |             |             |        |
| **TOTAL**  | **16**      | **11**        | **5**         |             |             |        |

---

## ACL Rule Coverage Matrix

| ACL Rule          | Test Cases That Exercise It         |
|-------------------|-------------------------------------|
| ACL 100 — Rule 10 (Permit TCP/21) | TC-02                |
| ACL 100 — Rule 20 (Permit ICMP)   | TC-01                |
| ACL 100 — Implicit Deny           | TC-03, TC-04         |
| LAN2_ACL — Rule 10 (Permit TCP/80)| TC-07                |
| LAN2_ACL — Rule 20 (Permit ICMP)  | TC-06                |
| LAN2_ACL — Rule 30 (Deny TCP/21)  | TC-08                |
| LAN2_ACL — Rule 40 (Deny IP any)  | TC-09                |

All 7 ACL rules are covered by the test suite.

---

*Lab: Extended ACL Configuration Lab 2416509 | Date: March 19, 2026*
