# IP Addressing Table — Extended ACL Lab 2416509

---

## Router R0 — Interface Addresses

| Interface          | Description                  | IP Address   | Subnet Mask     | CIDR | ACL Applied     |
|--------------------|------------------------------|--------------|-----------------|------|-----------------|
| GigabitEthernet0/0 | LAN1 Gateway (PC1, PC2)      | 10.10.10.1   | 255.255.255.0   | /24  | ACL 100 (in)    |
| GigabitEthernet0/1 | LAN2 Gateway (PC0)           | 10.10.20.1   | 255.255.255.0   | /24  | LAN2_ACL (in)   |
| GigabitEthernet0/2 | LAN3 Gateway (Server)        | 10.10.30.1   | 255.255.255.0   | /24  | None            |

---

## End Device Addresses

| Device  | Interface     | IP Address  | Subnet Mask   | Default Gateway | LAN   | Services        |
|---------|---------------|-------------|---------------|-----------------|-------|-----------------|
| PC1     | FastEthernet0 | 10.10.10.2  | 255.255.255.0 | 10.10.10.1      | LAN 1 | FTP client, Ping|
| PC2     | FastEthernet0 | 10.10.10.3  | 255.255.255.0 | 10.10.10.1      | LAN 1 | (spare)         |
| PC0     | FastEthernet0 | 10.10.20.2  | 255.255.255.0 | 10.10.20.1      | LAN 2 | HTTP client, Ping|
| Server  | FastEthernet0 | 10.10.30.2  | 255.255.255.0 | 10.10.30.1      | LAN 3 | FTP server, HTTP server |

---

## Network Summary

| Network Name | Network Address | Subnet Mask   | CIDR | Usable Range                  | Broadcast      | Gateway     |
|--------------|-----------------|---------------|------|-------------------------------|----------------|-------------|
| LAN 1        | 10.10.10.0      | 255.255.255.0 | /24  | 10.10.10.1 – 10.10.10.254     | 10.10.10.255   | 10.10.10.1  |
| LAN 2        | 10.10.20.0      | 255.255.255.0 | /24  | 10.10.20.1 – 10.10.20.254     | 10.10.20.255   | 10.10.20.1  |
| LAN 3        | 10.10.30.0      | 255.255.255.0 | /24  | 10.10.30.1 – 10.10.30.254     | 10.10.30.255   | 10.10.30.1  |

---

## Wildcard Masks Used in ACLs

| Network        | Subnet Mask     | Wildcard Mask | Used In     |
|----------------|-----------------|---------------|-------------|
| 10.10.10.0/24  | 255.255.255.0   | 0.0.0.255     | ACL 100     |
| 10.10.20.0/24  | 255.255.255.0   | 0.0.0.255     | LAN2_ACL    |
| 10.10.30.0/24  | 255.255.255.0   | 0.0.0.255     | ACL 100, LAN2_ACL |

---

## Port Numbers Referenced

| Service | Protocol | Port | Used In          |
|---------|----------|------|------------------|
| FTP     | TCP      | 21   | ACL 100 (permit), LAN2_ACL (deny) |
| HTTP    | TCP      | 80   | LAN2_ACL (permit) |
| ICMP    | ICMP     | N/A  | ACL 100 (permit), LAN2_ACL (permit) |

---

*Lab: Extended ACL Configuration Lab 2416509 | Date: March 19, 2026*
