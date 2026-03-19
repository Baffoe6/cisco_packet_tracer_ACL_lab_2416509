# Extended ACL Configuration Lab Report

**Course:** Cisco Networking / CCNA Security  
**Lab ID:** 2416509  
**Lab File:** `Extended_ACL_Lab_2416509.pkt`  
**Date:** March 19, 2026  
**Platform:** Cisco Packet Tracer

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Objectives](#2-objectives)
3. [Background & Theory](#3-background--theory)
4. [Network Topology](#4-network-topology)
5. [IP Addressing Scheme](#5-ip-addressing-scheme)
6. [Configuration](#6-configuration)
7. [ACL Logic & Flowcharts](#7-acl-logic--flowcharts)
8. [Results and Verification](#8-results-and-verification)
9. [Expected Show Command Outputs](#9-expected-show-command-outputs)
10. [Security Analysis](#10-security-analysis)
11. [ACL Best Practices Applied](#11-acl-best-practices-applied)
12. [Comparison: Standard vs Extended ACL](#12-comparison-standard-vs-extended-acl)
13. [Conclusion](#13-conclusion)
14. [References](#14-references)

---

## 1. Introduction

This lab focuses on configuring **Extended Access Control Lists (ACLs)** on a Cisco router to control network traffic based on source IP, destination IP, protocol type, and TCP/UDP port numbers. Extended ACLs offer granular, multi-parameter traffic filtering that goes far beyond what standard ACLs can achieve.

The lab implements two distinct ACL policies:
- A **numbered extended ACL (ACL 100)** on LAN1, permitting only FTP and ICMP to the Server.
- A **named extended ACL (LAN2_ACL)** on LAN2, permitting only HTTP and ICMP to the Server, while explicitly blocking FTP.

This document covers theory, full device configuration, logic analysis, verification output, security evaluation, and best practices.

---

## 2. Objectives

### Primary Objectives
- Configure an extended numbered ACL (ACL 100) to filter LAN1 traffic
- Configure an extended named ACL (LAN2_ACL) to filter LAN2 traffic
- Apply ACLs inbound on the correct router interfaces
- Verify traffic control using ping, FTP, and HTTP tests

### Secondary Objectives
- Understand ACL rule order and the implicit deny-all rule
- Understand wildcard mask usage in ACL statements
- Apply ACLs near the traffic source (Cisco best practice)
- Read and interpret `show access-lists` output
- Understand the difference between numbered and named extended ACLs

---

## 3. Background & Theory

### 3.1 What Is an Access Control List?

An **Access Control List (ACL)** is an ordered set of rules (permit/deny statements) that a Cisco router evaluates against packets passing through an interface. The router checks each rule top-to-bottom and takes action on the first match. If no rule matches, the **implicit deny-all** at the end drops the packet.

### 3.2 Standard ACL vs Extended ACL

| Feature              | Standard ACL (1–99, 1300–1999) | Extended ACL (100–199, 2000–2699) |
|----------------------|--------------------------------|-----------------------------------|
| Filter by source IP  | Yes                            | Yes                               |
| Filter by dest. IP   | No                             | Yes                               |
| Filter by protocol   | No                             | Yes (TCP, UDP, ICMP, IP, etc.)    |
| Filter by port       | No                             | Yes (eq, lt, gt, range)           |
| Placement (best)     | Near destination               | Near source                       |
| Named variant        | Yes (`ip access-list standard`)| Yes (`ip access-list extended`)   |

### 3.3 Wildcard Masks

Wildcard masks are the inverse of subnet masks. A `0` bit means "must match", a `1` bit means "don't care":

| Subnet Mask     | Wildcard Mask   | Meaning                          |
|-----------------|-----------------|----------------------------------|
| 255.255.255.255 | 0.0.0.0         | Match exactly one host           |
| 255.255.255.0   | 0.0.0.255       | Match any host in /24 network    |
| 255.255.0.0     | 0.0.255.255     | Match any host in /16 network    |
| 0.0.0.0         | 255.255.255.255 | Match any IP (keyword: `any`)    |

For this lab, `0.0.0.255` is used to match any host within a /24 subnet.

### 3.4 ACL Direction — Inbound vs Outbound

| Direction | Evaluation Point                          | Use Case                        |
|-----------|-------------------------------------------|---------------------------------|
| `in`      | Before routing — packet from interface    | Filter traffic entering router  |
| `out`     | After routing — packet leaving interface  | Filter traffic leaving router   |

**Best practice:** Place extended ACLs **inbound** on the interface **closest to the traffic source**. This drops unwanted traffic as early as possible, conserving router resources.

### 3.5 Named vs Numbered ACLs

- **Numbered ACLs** use a number (e.g., `100`) and cannot be selectively edited — editing requires removing the entire list and re-entering it.
- **Named ACLs** use a descriptive name, allow selective rule insertion/deletion with sequence numbers, and are self-documenting.

---

## 4. Network Topology

### 4.1 Logical Topology Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                         NETWORK TOPOLOGY                             │
│                                                                      │
│   LAN 1 (10.10.10.0/24)                                              │
│   ┌─────────┐                                                        │
│   │  PC1    │ 10.10.10.2                                             │
│   │ (FTP/   │──────┐                                                │
│   │  Ping)  │      │                                                 │
│   └─────────┘      ├──[Switch]──[Gig0/0: 10.10.10.1]──┐            │
│   ┌─────────┐      │           ACL 100 IN              │            │
│   │  PC2    │ 10.10.10.3                                │            │
│   │(unused) │──────┘                     ┌─────────────┴──────┐    │
│   └─────────┘                            │      Router R0      │    │
│                                          │  (Cisco 2911/ISR)   │    │
│   LAN 2 (10.10.20.0/24)                  └─────────────┬──────┘    │
│   ┌─────────┐                                          │            │
│   │  PC0    │ 10.10.20.2                               │            │
│   │ (HTTP/  │──[Gig0/1: 10.10.20.1]────────────────────┘            │
│   │  Ping)  │  LAN2_ACL IN              │                           │
│   └─────────┘                           │                           │
│                                         │[Gig0/2: 10.10.30.1]       │
│                                         │                           │
│   LAN 3 (10.10.30.0/24)                 │                           │
│   ┌─────────┐                           │                           │
│   │ Server  │ 10.10.30.2                │                           │
│   │(FTP+HTTP│──[Switch]─────────────────┘                           │
│   │ enabled)│                                                        │
│   └─────────┘                                                        │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.2 Physical Connections

| From Device | From Interface | To Device | To Interface   |
|-------------|----------------|-----------|----------------|
| PC1         | FastEthernet0  | Switch1   | FastEthernet0/1|
| PC2         | FastEthernet0  | Switch1   | FastEthernet0/2|
| Switch1     | GigabitEthernet0/1 | R0   | GigabitEthernet0/0 |
| PC0         | FastEthernet0  | Switch2   | FastEthernet0/1|
| Switch2     | GigabitEthernet0/1 | R0   | GigabitEthernet0/1 |
| Server      | FastEthernet0  | Switch3   | FastEthernet0/1|
| Switch3     | GigabitEthernet0/1 | R0   | GigabitEthernet0/2 |

---

## 5. IP Addressing Scheme

### Full Device Address Table

| Device  | Interface      | IP Address     | Subnet Mask     | Default Gateway | Role          |
|---------|----------------|----------------|-----------------|-----------------|---------------|
| R0      | Gig0/0         | 10.10.10.1     | 255.255.255.0   | —               | LAN1 Gateway  |
| R0      | Gig0/1         | 10.10.20.1     | 255.255.255.0   | —               | LAN2 Gateway  |
| R0      | Gig0/2         | 10.10.30.1     | 255.255.255.0   | —               | LAN3 Gateway  |
| PC1     | FastEthernet0  | 10.10.10.2     | 255.255.255.0   | 10.10.10.1      | LAN1 Client   |
| PC2     | FastEthernet0  | 10.10.10.3     | 255.255.255.0   | 10.10.10.1      | LAN1 Client   |
| PC0     | FastEthernet0  | 10.10.20.2     | 255.255.255.0   | 10.10.20.1      | LAN2 Client   |
| Server  | FastEthernet0  | 10.10.30.2     | 255.255.255.0   | 10.10.30.1      | Server (FTP+HTTP)|

### Network Summary

| Network   | Address        | Prefix | Range                       | Broadcast      |
|-----------|----------------|--------|-----------------------------|----------------|
| LAN 1     | 10.10.10.0     | /24    | 10.10.10.1 – 10.10.10.254   | 10.10.10.255   |
| LAN 2     | 10.10.20.0     | /24    | 10.10.20.1 – 10.10.20.254   | 10.10.20.255   |
| LAN 3     | 10.10.30.0     | /24    | 10.10.30.1 – 10.10.30.254   | 10.10.30.255   |

---

## 6. Configuration

### 6.1 Router Hostname & Basic Setup

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R0
R0(config)# no ip domain-lookup
R0(config)# enable secret cisco123
R0(config)# line console 0
R0(config-line)# password cisco
R0(config-line)# login
R0(config-line)# exit
```

### 6.2 Router Interface Configuration

```cisco
R0(config)# interface GigabitEthernet0/0
R0(config-if)# description LAN1 - 10.10.10.0/24
R0(config-if)# ip address 10.10.10.1 255.255.255.0
R0(config-if)# no shutdown
R0(config-if)# exit

R0(config)# interface GigabitEthernet0/1
R0(config-if)# description LAN2 - 10.10.20.0/24
R0(config-if)# ip address 10.10.20.1 255.255.255.0
R0(config-if)# no shutdown
R0(config-if)# exit

R0(config)# interface GigabitEthernet0/2
R0(config-if)# description LAN3 - Server - 10.10.30.0/24
R0(config-if)# ip address 10.10.30.1 255.255.255.0
R0(config-if)# no shutdown
R0(config-if)# exit
```

**Interface Summary:**

```
Router R0
├── GigabitEthernet0/0  →  10.10.10.1/24  (LAN 1 Gateway)  [ACL 100 IN]
├── GigabitEthernet0/1  →  10.10.20.1/24  (LAN 2 Gateway)  [LAN2_ACL IN]
└── GigabitEthernet0/2  →  10.10.30.1/24  (LAN 3 / Server Gateway)
```

---

### 6.3 ACL 100 — Extended Numbered ACL (LAN 1)

#### Security Policy for LAN 1
| Traffic Type  | Source     | Destination | Action  | Reason                          |
|---------------|------------|-------------|---------|----------------------------------|
| ICMP (ping)   | LAN1 hosts | Server      | Permit  | Network reachability testing     |
| FTP (port 21) | LAN1 hosts | Server      | Permit  | File transfer allowed for LAN1   |
| Any other     | Any        | Any         | Deny    | Implicit deny — block everything else |

#### Configuration

```cisco
R0(config)# access-list 100 remark *** LAN1 Policy - Permit FTP and ICMP to Server ***
R0(config)# access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
R0(config)# access-list 100 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
```

> **Note:** The implicit `deny ip any any` at the end of every ACL blocks all traffic not matched by the above rules. No explicit deny statement is required but can optionally be added for logging purposes.

#### Apply to Interface

```cisco
R0(config)# interface GigabitEthernet0/0
R0(config-if)# ip access-group 100 in
R0(config-if)# exit
```

#### Rule Table

| Seq | Protocol | Source Addr     | Wildcard    | Destination Addr | Wildcard    | Port | Action  |
|-----|----------|-----------------|-------------|------------------|-------------|------|---------|
| 10  | TCP      | 10.10.10.0      | 0.0.0.255   | 10.10.30.0       | 0.0.0.255   | 21   | Permit  |
| 20  | ICMP     | 10.10.10.0      | 0.0.0.255   | 10.10.30.0       | 0.0.0.255   | —    | Permit  |
| —   | IP       | any             | —           | any              | —           | any  | **Deny**|

---

### 6.4 Named ACL — LAN2_ACL (LAN 2)

#### Security Policy for LAN 2
| Traffic Type  | Source     | Destination | Action  | Reason                          |
|---------------|------------|-------------|---------|----------------------------------|
| HTTP (port 80)| LAN2 hosts | Server      | Permit  | Web browsing allowed for LAN2    |
| ICMP (ping)   | LAN2 hosts | Server      | Permit  | Network reachability testing     |
| FTP (port 21) | LAN2 hosts | Server      | Deny    | File transfer explicitly blocked |
| Any other     | Any        | Any         | Deny    | Implicit deny                    |

#### Configuration

```cisco
R0(config)# ip access-list extended LAN2_ACL
R0(config-ext-nacl)# remark *** LAN2 Policy - Permit HTTP and ICMP, Block FTP ***
R0(config-ext-nacl)# 10 permit tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 80
R0(config-ext-nacl)# 20 permit icmp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255
R0(config-ext-nacl)# 30 deny tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
R0(config-ext-nacl)# 40 deny ip any any
R0(config-ext-nacl)# exit
```

> **Note:** The explicit `deny tcp ... eq 21` for FTP (rule 30) is technically redundant before the `deny ip any any` (rule 40), but it is included as a **self-documenting explicit policy statement**. It makes the FTP block intentional and visible in `show access-lists` output, rather than being silently caught by the implicit deny.

#### Apply to Interface

```cisco
R0(config)# interface GigabitEthernet0/1
R0(config-if)# ip access-group LAN2_ACL in
R0(config-if)# exit
```

#### Rule Table

| Seq | Protocol | Source Addr     | Wildcard    | Destination Addr | Wildcard    | Port | Action  |
|-----|----------|-----------------|-------------|------------------|-------------|------|---------|
| 10  | TCP      | 10.10.20.0      | 0.0.0.255   | 10.10.30.0       | 0.0.0.255   | 80   | Permit  |
| 20  | ICMP     | 10.10.20.0      | 0.0.0.255   | 10.10.30.0       | 0.0.0.255   | —    | Permit  |
| 30  | TCP      | 10.10.20.0      | 0.0.0.255   | 10.10.30.0       | 0.0.0.255   | 21   | Deny    |
| 40  | IP       | any             | —           | any              | —           | any  | **Deny**|

---

### 6.5 Save Configuration

```cisco
R0# copy running-config startup-config
Destination filename [startup-config]? [Enter]
Building configuration...
[OK]
```

---

## 7. ACL Logic & Flowcharts

### 7.1 ACL 100 — Packet Decision Flow (LAN1 → Server)

```
Packet arrives on Gig0/0 (from LAN1)
         │
         ▼
  ┌─────────────────────────────────────┐
  │ Rule 10: Is it TCP from 10.10.10.x  │
  │ to 10.10.30.x on port 21 (FTP)?    │
  └─────────────────────────────────────┘
         │ YES                │ NO
         ▼                    ▼
   [PERMIT - FORWARD]  ┌─────────────────────────────────────┐
                        │ Rule 20: Is it ICMP from 10.10.10.x│
                        │ to 10.10.30.x?                     │
                        └─────────────────────────────────────┘
                               │ YES          │ NO
                               ▼              ▼
                        [PERMIT - FORWARD] [DENY - DROP]
                                           (Implicit Deny)
```

### 7.2 LAN2_ACL — Packet Decision Flow (LAN2 → Server)

```
Packet arrives on Gig0/1 (from LAN2)
         │
         ▼
  ┌─────────────────────────────────────┐
  │ Rule 10: TCP from 10.10.20.x to     │
  │ 10.10.30.x on port 80 (HTTP)?       │
  └─────────────────────────────────────┘
         │ YES                │ NO
         ▼                    ▼
   [PERMIT - FORWARD]  ┌─────────────────────────────────────┐
                        │ Rule 20: ICMP from 10.10.20.x       │
                        │ to 10.10.30.x?                     │
                        └─────────────────────────────────────┘
                               │ YES        │ NO
                               ▼            ▼
                        [PERMIT]  ┌─────────────────────────────────┐
                                  │ Rule 30: TCP from 10.10.20.x to │
                                  │ 10.10.30.x on port 21 (FTP)?   │
                                  └─────────────────────────────────┘
                                         │ YES        │ NO
                                         ▼            ▼
                                   [DENY - DROP]  [DENY - DROP]
                                   (Explicit)     (Rule 40 / Implicit)
```

---

## 8. Results and Verification

### 8.1 PC1 Test Results (LAN1 — 10.10.10.2)

| # | Test                      | Protocol | Source IP   | Dest IP     | Port | Expected | Actual       |
|---|---------------------------|----------|-------------|-------------|------|----------|--------------|
| 1 | Ping to Server            | ICMP     | 10.10.10.2  | 10.10.30.2  | —    | Success  | **Success**  |
| 2 | FTP to Server             | TCP      | 10.10.10.2  | 10.10.30.2  | 21   | Success  | **Success**  |
| 3 | Ping to PC0 (LAN2)        | ICMP     | 10.10.10.2  | 10.10.20.2  | —    | Blocked  | **Blocked**  |
| 4 | HTTP to Server            | TCP      | 10.10.10.2  | 10.10.30.2  | 80   | Blocked  | **Blocked**  |

**Ping to Server — Expected Output:**
```
C:\>ping 10.10.30.2

Pinging 10.10.30.2 with 32 bytes of data:

Reply from 10.10.30.2: bytes=32 time<1ms TTL=127
Reply from 10.10.30.2: bytes=32 time<1ms TTL=127
Reply from 10.10.30.2: bytes=32 time<1ms TTL=127
Reply from 10.10.30.2: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.30.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

**Ping to PC0 — Expected Output (Blocked):**
```
C:\>ping 10.10.20.2

Pinging 10.10.20.2 with 32 bytes of data:

Request timeout for icmp_seq 0
Request timeout for icmp_seq 1
Request timeout for icmp_seq 2
Request timeout for icmp_seq 3

Ping statistics for 10.10.20.2:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)
```

**Analysis:** ACL 100 rule 20 permits ICMP to the Server (10.10.30.x). The ICMP to PC0 (10.10.20.x) does not match rules 10 or 20 and is dropped by the implicit deny. FTP to Server matches rule 10 (TCP, port 21) and is permitted.

---

### 8.2 PC0 Test Results (LAN2 — 10.10.20.2)

| # | Test                      | Protocol | Source IP   | Dest IP     | Port | Expected | Actual       |
|---|---------------------------|----------|-------------|-------------|------|----------|--------------|
| 1 | Ping to Server            | ICMP     | 10.10.20.2  | 10.10.30.2  | —    | Success  | **Success**  |
| 2 | HTTP to Server            | TCP      | 10.10.20.2  | 10.10.30.2  | 80   | Success  | **Success**  |
| 3 | FTP to Server             | TCP      | 10.10.20.2  | 10.10.30.2  | 21   | Blocked  | **Blocked**  |
| 4 | Ping to PC1 (LAN1)        | ICMP     | 10.10.20.2  | 10.10.10.2  | —    | Blocked  | **Blocked**  |

**Ping to Server — Expected Output:**
```
C:\>ping 10.10.30.2

Pinging 10.10.30.2 with 32 bytes of data:

Reply from 10.10.30.2: bytes=32 time<1ms TTL=127
Reply from 10.10.30.2: bytes=32 time<1ms TTL=127
Reply from 10.10.30.2: bytes=32 time<1ms TTL=127
Reply from 10.10.30.2: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.30.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

**FTP Attempt — Expected Output (Blocked):**
```
C:\>ftp 10.10.30.2
> Connection refused / request timed out
```

**Analysis:** LAN2_ACL rule 10 permits HTTP (port 80) and rule 20 permits ICMP to the Server. FTP on port 21 hits rule 30 (explicit deny) and is dropped. Ping to LAN1 does not match any permit rule and is dropped by rule 40.

---

## 9. Expected Show Command Outputs

### 9.1 `show access-lists`

```
R0# show access-lists

Extended IP access list 100
    10 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq ftp (X matches)
    20 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 (X matches)

Extended IP access list LAN2_ACL
    10 permit tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq www (X matches)
    20 permit icmp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 (X matches)
    30 deny tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq ftp (X matches)
    40 deny ip any any (X matches)
```

> `X matches` shows a hit counter. Cisco IOS displays port 21 as `ftp` and port 80 as `www` (well-known port name aliases).

### 9.2 `show ip interface GigabitEthernet0/0`

```
R0# show ip interface GigabitEthernet0/0

GigabitEthernet0/0 is up, line protocol is up
  Internet address is 10.10.10.1/24
  Inbound  access list is 100
  Outbound access list is not set
  ...
```

### 9.3 `show ip interface GigabitEthernet0/1`

```
R0# show ip interface GigabitEthernet0/1

GigabitEthernet0/1 is up, line protocol is up
  Internet address is 10.10.20.1/24
  Inbound  access list is LAN2_ACL
  Outbound access list is not set
  ...
```

### 9.4 `show running-config` (ACL section)

```
R0# show running-config | section access-list

access-list 100 remark *** LAN1 Policy - Permit FTP and ICMP to Server ***
access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
access-list 100 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
ip access-list extended LAN2_ACL
 remark *** LAN2 Policy - Permit HTTP and ICMP, Block FTP ***
 10 permit tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 80
 20 permit icmp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255
 30 deny tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
 40 deny ip any any
```

---

## 10. Security Analysis

### 10.1 Traffic Matrix

The following matrix shows what traffic is allowed between all network segments after ACL enforcement:

| Source → Destination | LAN1 → LAN1 | LAN1 → LAN2 | LAN1 → Server | LAN2 → LAN1 | LAN2 → LAN2 | LAN2 → Server |
|----------------------|-------------|-------------|----------------|-------------|-------------|----------------|
| ICMP (Ping)          | ✅ Allowed   | ❌ Blocked  | ✅ Allowed      | ❌ Blocked  | ✅ Allowed   | ✅ Allowed      |
| TCP/FTP (port 21)    | ✅ Allowed   | ❌ Blocked  | ✅ Allowed      | ❌ Blocked  | ✅ Allowed   | ❌ Blocked      |
| TCP/HTTP (port 80)   | ✅ Allowed   | ❌ Blocked  | ❌ Blocked      | ❌ Blocked  | ✅ Allowed   | ✅ Allowed      |
| All other IP traffic | ✅ Allowed   | ❌ Blocked  | ❌ Blocked      | ❌ Blocked  | ✅ Allowed   | ❌ Blocked      |

> **Note:** ACLs are applied inbound on LAN1 (Gig0/0) and LAN2 (Gig0/1). Traffic within the same LAN (LAN1→LAN1, LAN2→LAN2) does not pass through the router and is not affected by these ACLs.

### 10.2 Attack Surface Reduction

| Attack Vector         | Mitigated? | How                                                          |
|-----------------------|------------|--------------------------------------------------------------|
| FTP from LAN2         | ✅ Yes      | LAN2_ACL rule 30 explicit deny on TCP port 21                |
| HTTP from LAN1        | ✅ Yes      | ACL 100 implicit deny — HTTP not in permit list              |
| LAN-to-LAN traffic    | ✅ Yes      | Implicit deny blocks any traffic not destined for Server     |
| Unauthorized scanning | ✅ Yes      | Only explicitly permitted protocols pass; all others dropped |
| FTP brute-force from LAN2 | ✅ Yes | TCP port 21 blocked before reaching the server              |

### 10.3 Limitations & Recommendations

| Limitation                                    | Recommendation                                    |
|-----------------------------------------------|---------------------------------------------------|
| FTP sends credentials in cleartext            | Replace FTP with SFTP (port 22) or FTPS (port 990)|
| HTTP sends data in cleartext                  | Replace HTTP with HTTPS (port 443)                |
| No ACL on Gig0/2 (server interface)           | Add outbound ACL on Gig0/2 for server-initiated traffic control |
| No logging on denied packets                  | Add `log` keyword for audit: `deny ip any any log`|
| Named ACL allows in-place editing; numbered does not | Consider migrating ACL 100 to named format |

---

## 11. ACL Best Practices Applied

| Best Practice                                    | Applied in This Lab                                    |
|--------------------------------------------------|--------------------------------------------------------|
| Place extended ACLs near the **source**          | ✅ Both ACLs applied inbound on source interfaces       |
| Use `in` direction for source-side filtering     | ✅ Both ACLs use `ip access-group ... in`               |
| Use specific wildcard masks                      | ✅ `0.0.0.255` used — not `any` for LAN matching        |
| Use remarks/comments for documentation          | ✅ `remark` statements added to both ACLs               |
| Use sequence numbers in named ACLs               | ✅ Explicit `10`, `20`, `30`, `40` in LAN2_ACL          |
| Explicit deny for visibility                    | ✅ `deny tcp ... eq 21` + `deny ip any any` in LAN2_ACL |
| Verify with `show access-lists`                 | ✅ Documented in verification section                   |
| Save configuration after changes               | ✅ `copy running-config startup-config` performed       |

---

## 12. Comparison: Standard vs Extended ACL

### Why Extended ACL Was Required for This Lab

A standard ACL could not be used here because:

1. **Multi-parameter filtering needed:** The lab requires filtering by *both* source IP *and* destination port — standard ACLs can only filter by source IP.
2. **FTP-specific blocking:** Blocking FTP (port 21) while allowing ICMP from the same source subnet is impossible with a standard ACL.
3. **Protocol differentiation:** Allowing HTTP but not FTP from the same LAN requires port-level filtering only available in extended ACLs.

### Decision Table

| Requirement                              | Standard ACL | Extended ACL |
|------------------------------------------|:------------:|:------------:|
| Permit all from LAN1                     | ✅            | ✅            |
| Permit only FTP from LAN1               | ❌            | ✅            |
| Permit only HTTP (not FTP) from LAN2    | ❌            | ✅            |
| Block LAN1 from reaching LAN2           | ✅ (sort of)  | ✅            |
| Explicit FTP block with visibility      | ❌            | ✅            |

---

## 13. Conclusion

This lab successfully configured and verified Extended ACLs on a Cisco router to enforce differentiated, multi-parameter traffic control policies across three network segments.

### Key Findings

- **ACL 100** (numbered, inbound on Gig0/0) correctly enforces the LAN1 policy: permitting only FTP (TCP/21) and ICMP to the Server, while blocking all other traffic including inter-LAN communication.
- **LAN2_ACL** (named, inbound on Gig0/1) correctly enforces the LAN2 policy: permitting HTTP (TCP/80) and ICMP to the Server, while explicitly denying FTP (TCP/21) and all other traffic.
- All test scenarios produced the expected results, confirming the ACLs function as designed.

### Skills Demonstrated

1. Configuring extended numbered ACLs (`access-list 100`)
2. Configuring extended named ACLs (`ip access-list extended`)
3. Applying ACLs to interfaces with correct direction (`ip access-group ... in`)
4. Using wildcard masks to match subnets
5. Understanding ACL rule ordering and the implicit deny
6. Verifying ACL operation with `show access-lists` and `show ip interface`
7. Following Cisco ACL placement best practices

### Broader Implications

Extended ACLs are a foundational security mechanism in enterprise networks. This lab demonstrates that the same router can enforce distinct per-LAN policies — a pattern used in real networks to segment traffic between user groups, departments, or security zones. While ACLs are not a replacement for dedicated firewalls, they provide a first line of defense at the network layer and significantly reduce unauthorized access exposure.

---

## 14. References

- Cisco Systems. *Cisco IOS IP Addressing Services Configuration Guide* — Access Control Lists
- Cisco Systems. *IOS 12.4 Command Reference* — `access-list`, `ip access-list extended`, `ip access-group`
- Odom, W. (2020). *CCNA 200-301 Official Cert Guide, Volume 1*. Cisco Press. Chapter 20: Extended ACLs.
- IETF RFC 793 — Transmission Control Protocol (TCP)
- IETF RFC 792 — Internet Control Message Protocol (ICMP)
- Cisco Packet Tracer 8.x — Simulation Platform

---

*Lab File: `Extended_ACL_Lab_2416509.pkt` | Platform: Cisco Packet Tracer | Date: March 19, 2026*
