# Troubleshooting Guide — Extended ACL Lab 2416509

**Lab:** Extended ACL Configuration Lab 2416509  
**Date:** March 19, 2026

---

## Quick Diagnostic Commands

Run these first when something is not working:

```cisco
R0# show ip interface brief
R0# show access-lists
R0# show ip interface GigabitEthernet0/0
R0# show ip interface GigabitEthernet0/1
R0# show running-config | section access
```

---

## Problem 1 — Ping Fails Everywhere (No Connectivity at All)

**Symptom:** All pings fail, including pings to the default gateway.

**Possible Causes & Fixes:**

| Cause | How to Check | Fix |
|-------|-------------|-----|
| Interface is `administratively down` | `show ip interface brief` — look for `admin down` | `R0(config-if)# no shutdown` on the affected interface |
| Wrong IP address on router interface | `show ip interface brief` — compare to addressing table | Reconfigure: `R0(config-if)# ip address 10.10.x.1 255.255.255.0` |
| Wrong IP address on PC | Check PC Desktop → IP Configuration | Set correct IP, mask, and gateway |
| Wrong default gateway on PC | Check PC Desktop → IP Configuration | Set gateway to router interface IP |
| Cable not connected in Packet Tracer | Check topology — look for red or orange links | Click and drag cable to reconnect |

**Step-by-step:**
```
1. PC1 > Command Prompt > ping 10.10.10.1   (ping own gateway)
   - If this fails: check PC IP config and cable to switch
   - If this succeeds: gateway is reachable, problem is elsewhere

2. R0# show ip interface brief
   - All LAN interfaces should show: up / up
   - If "down/down" → cable issue
   - If "up/down" → cable OK but no shutdown may be missing
```

---

## Problem 2 — Traffic That Should Be PERMITTED Is Being BLOCKED

**Symptom:** e.g., PC1 FTP to Server fails, or PC0 ping to Server fails.

**Possible Causes & Fixes:**

| Cause | How to Check | Fix |
|-------|-------------|-----|
| ACL applied in wrong direction (`out` instead of `in`) | `show ip interface Gig0/0` — check `Inbound` vs `Outbound` | Remove and re-apply: `ip access-group 100 in` |
| ACL applied to wrong interface | `show ip interface Gig0/0` and `Gig0/1` | Remove from wrong interface, apply to correct one |
| Missing permit rule in ACL | `show access-lists` — check if rule exists | Add the missing permit statement |
| Rules in wrong order (deny before permit) | `show access-lists` — check sequence numbers | Edit named ACL with correct sequence, or delete/recreate numbered ACL |
| Typo in source/destination network | `show running-config | section access` | Delete and re-enter ACL statement |
| Wrong wildcard mask | `show running-config | section access` | Correct: `/24` subnet = `0.0.0.255` wildcard |

**Diagnosing rule order issue:**

The router matches rules **top to bottom** — the first match wins. If a deny rule appears before a permit:

```
! WRONG ORDER - FTP will be denied before it can be permitted
access-list 100 deny ip any any
access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21  ← NEVER REACHED

! CORRECT ORDER
access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
access-list 100 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
! (implicit deny-all at end)
```

**Fix for numbered ACL (ACL 100) — must delete and recreate:**

```cisco
R0(config)# no access-list 100
R0(config)# access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
R0(config)# access-list 100 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
```

**Fix for named ACL (LAN2_ACL) — can edit individual rules:**

```cisco
! Remove a specific rule by its sequence number:
R0(config)# ip access-list extended LAN2_ACL
R0(config-ext-nacl)# no 30    ! removes rule 30

! Insert a new rule at a specific position (between 20 and 30):
R0(config-ext-nacl)# 25 permit tcp 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 443
```

---

## Problem 3 — Traffic That Should Be DENIED Is Getting Through

**Symptom:** e.g., PC0 FTP to Server succeeds when it should be blocked.

**Possible Causes & Fixes:**

| Cause | How to Check | Fix |
|-------|-------------|-----|
| ACL not applied to interface | `show ip interface Gig0/1` — check for `Inbound access list is not set` | Apply: `R0(config-if)# ip access-group LAN2_ACL in` |
| ACL applied outbound instead of inbound | Same as above — look for `Outbound access list is LAN2_ACL` | Remove and reapply with `in` direction |
| Missing deny rule (relying on implicit deny that may not fire) | `show access-lists` | Add explicit deny if needed |
| ACL assigned to wrong interface | `show ip interface` on all interfaces | Detach from wrong interface, attach to correct one |

**How to remove and reapply an ACL:**

```cisco
! Remove ACL from interface:
R0(config)# interface GigabitEthernet0/1
R0(config-if)# no ip access-group LAN2_ACL in

! Verify it's removed:
R0# show ip interface GigabitEthernet0/1
! Should now show: Inbound access list is not set

! Reapply correctly:
R0(config)# interface GigabitEthernet0/1
R0(config-if)# ip access-group LAN2_ACL in
```

---

## Problem 4 — Can't Edit ACL 100 (Numbered ACL)

**Symptom:** Trying to remove a specific line from ACL 100 removes the entire list.

**Explanation:**
Numbered ACLs (e.g., ACL 100) cannot be edited line-by-line in older IOS. Every `no access-list 100 ...` command removes the *entire* list. To change a rule, you must:

1. Note the existing config (`show running-config | section access-list`)
2. Delete the entire ACL (`no access-list 100`)
3. Re-enter all rules in the correct order

```cisco
! Step 1: View current ACL
R0# show running-config | section access-list
  access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
  access-list 100 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255

! Step 2: Delete entire ACL
R0(config)# no access-list 100

! Step 3: Re-enter with corrections
R0(config)# access-list 100 permit tcp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255 eq 21
R0(config)# access-list 100 permit icmp 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255

! Note: Deleting ACL 100 while it's applied to an interface will
! cause ALL traffic to be permitted (no ACL = permit all).
! Reapply immediately after recreating.
```

> **Tip:** Named ACLs (like LAN2_ACL) allow per-rule editing using sequence numbers — preferred approach for maintainable ACLs.

---

## Problem 5 — ACL Hits Not Incrementing

**Symptom:** `show access-lists` shows `(0 matches)` even after testing.

**Possible Causes:**

| Cause | Fix |
|-------|-----|
| Traffic is not actually reaching the router | Confirm PC is pinging across subnets (not same subnet) |
| ACL is on the wrong interface direction | Only traffic entering the interface triggers `in` ACL |
| Packet Tracer simulation delay | Use Realtime mode, not Simulation mode for basic tests |
| Testing from router itself (`ping` on R0) | Router-generated traffic bypasses inbound interface ACLs |

**Reset hit counters (optional, for clean testing):**

```cisco
R0# clear ip access-list counters 100
R0# clear ip access-list counters LAN2_ACL
```

---

## Problem 6 — Forgot to Save Config (Changes Lost After Reload)

**Symptom:** After a Packet Tracer file reload, all ACL config is gone.

**Fix:**

```cisco
R0# copy running-config startup-config
Destination filename [startup-config]? [Enter]
Building configuration...
[OK]
```

Or use the shortcut:

```cisco
R0# wr
Building configuration...
[OK]
```

---

## Full Reset Procedure (Start Over)

If configuration is badly broken and you want to reset the ACL configuration completely:

```cisco
! Remove ACL applications from interfaces:
R0(config)# interface GigabitEthernet0/0
R0(config-if)# no ip access-group 100 in
R0(config-if)# exit

R0(config)# interface GigabitEthernet0/1
R0(config-if)# no ip access-group LAN2_ACL in
R0(config-if)# exit

! Delete both ACLs:
R0(config)# no access-list 100
R0(config)# no ip access-list extended LAN2_ACL

! Verify all ACLs are gone:
R0# show access-lists
! (should return nothing)

! Verify no ACLs on interfaces:
R0# show ip interface GigabitEthernet0/0
R0# show ip interface GigabitEthernet0/1
! Both should show: Inbound access list is not set

! Now re-enter configuration from scratch using R0_Startup_Config.txt
```

---

## Common Mistakes Summary

| Mistake | Symptom | Correct Approach |
|---------|---------|-----------------|
| Applying ACL in wrong direction | Traffic not filtered as expected | Always use `in` on the source-side interface |
| Wrong interface for ACL | Different LAN's traffic is filtered | Verify with `show ip interface brief` and reapply |
| Wildcard `255.255.255.255` instead of `0.0.0.255` | ACL matches no traffic OR too much traffic | Wildcard is inverse of subnet mask |
| Permit after implicit deny | Dead rules — traffic always denied | Put all permits before any denies |
| Forgetting to save | Config lost on reload | Always `copy run start` after changes |
| Using `host` keyword incorrectly | Matches only one IP instead of subnet | Use network address with correct wildcard |
| Applying same ACL to multiple interfaces | May cause unexpected filtering | Create separate ACLs for each interface |

---

*Lab: Extended ACL Configuration Lab 2416509 | Date: March 19, 2026*
