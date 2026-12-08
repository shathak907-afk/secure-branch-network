# Verification Test Plan

Run these after building the lab and record the result of each.

## Connectivity & services

| # | Test | Command / action | Expected result |
|---|------|------------------|-----------------|
| 1 | PCs get DHCP addresses | PC → Desktop → IP Configuration → DHCP | Address in the correct VLAN subnet, gateway `.1`, DNS 192.168.60.11 |
| 2 | Inter-VLAN routing | ADMIN PC → `ping 192.168.30.11` (STAFF PC) | Success |
| 3 | Internet access via NAT | STAFF PC → `ping 8.8.8.8` | Success |
| 4 | NAT translations | R1 `show ip nat translations` | Inside 192.168.x.x mapped to 203.0.113.2 |
| 5 | OSPF adjacency | CORE-SW `show ip ospf neighbor` | R1 (1.1.1.1) in FULL state |
| 6 | Default route learned | CORE-SW `show ip route` | `O*E2 0.0.0.0/0 via 10.0.0.1` |
| 7 | DNS works | STAFF PC → browser `http://intranet.branch.local` | Page from 192.168.60.11 |

## Security policy

| # | Test | Command / action | Expected result |
|---|------|------------------|-----------------|
| 8  | Guest blocked from inside | GUEST laptop → `ping 192.168.10.11` | **Fails** |
| 9  | Guest has Internet | GUEST laptop → `ping 8.8.8.8` | Success |
| 10 | Camera can reach NVR | Camera / PC in VLAN 40 → `ping 192.168.60.10` | Success |
| 11 | Camera blocked elsewhere | VLAN 40 device → `ping 8.8.8.8` and `ping 192.168.30.11` | **Fails** |
| 12 | ACL hit counters | CORE-SW `show access-lists` | Match counts increase on deny lines after tests 8 & 11 |
| 13 | SSH allowed from IT | IT PC → `ssh -l netadmin 192.168.99.2` | Login prompt |
| 14 | SSH blocked from STAFF | STAFF PC → `ssh -l netadmin 192.168.99.2` | **Fails** |
| 15 | Telnet disabled | IT PC → `telnet 192.168.99.2` | **Refused** |
| 16 | Port security | Connect a 2nd PC to a camera port (ACC-SW2 Fa0/13) | Port goes err-disabled; `show port-security interface fa0/13` shows violation |
| 17 | BPDU Guard | Plug a switch into ACC-SW1 Fa0/1 | Port err-disabled |
| 18 | Rogue DHCP blocked | Enable DHCP service on a STAFF PC/server port | Clients still receive addresses from CORE-SW only |
| 19 | Trunk hardening | `show interfaces trunk` | Native VLAN 999, only listed VLANs allowed |
| 20 | Unused ports | `show interfaces status` | Unused ports `disabled`, VLAN 999 |
