# Build Guide (Cisco Packet Tracer 8.x)

## 1. Place the devices

| Device | Packet Tracer model |
|--------|---------------------|
| ISP, R1 | Router → **ISR4331** |
| CORE-SW | Switch → **3650-24PS** (drag the power supply module into the empty slot in the Physical tab, then power on) |
| ACC-SW1, ACC-SW2 | Switch → **2960-24TT** |
| NVR, DNS/Web, Syslog/NTP | End Devices → **Server** ×3 |
| PCs | End Devices → **PC** (at least one per VLAN) |
| Cameras | End Devices → **IP Cam** (or a PC placed in VLAN 40) |
| Guest AP | Network Devices → Wireless → **AccessPoint-PT** + a laptop with a wireless card |

## 2. Cable them (copper straight-through)

| From | To |
|------|----|
| ISP G0/0/0 | R1 G0/0/0 |
| R1 G0/0/1 | CORE-SW G1/0/1 |
| CORE-SW G1/0/2 | ACC-SW1 G0/1 |
| CORE-SW G1/0/3 | ACC-SW2 G0/1 |
| CORE-SW G1/0/10, 11, 12 | NVR, DNS/Web, Syslog/NTP |
| ACC-SW1 Fa0/1, Fa0/11, Fa0/15 | ADMIN PC, IT PC, STAFF PC |
| ACC-SW2 Fa0/1, Fa0/13, Fa0/21 | STAFF PC, Camera, Guest AP |

## 3. Load the configurations

Open each device → **CLI** tab → paste the matching file from `configs/` in this order: ISP, R1, CORE-SW, ACC-SW1, ACC-SW2. Wait for each `write memory` to finish.

## 4. Configure the servers (static IP)

| Server | IP / Mask | Gateway | DNS | Service to turn on |
|--------|-----------|---------|-----|--------------------|
| NVR | 192.168.60.10 /28 | 192.168.60.1 | 192.168.60.11 | – |
| DNS / Web | 192.168.60.11 /28 | 192.168.60.1 | 192.168.60.11 | DNS (A record `intranet.branch.local → 192.168.60.11`), HTTP |
| Syslog / NTP | 192.168.60.12 /28 | 192.168.60.1 | 192.168.60.11 | SYSLOG, NTP |

Turn **off** the DHCP service on every server (the core switch is the DHCP server).

## 5. Bring up the clients

Set every PC, camera and laptop to **DHCP**. Switch to Simulation mode if you want to watch DHCP and ACL decisions packet by packet.

## 6. Verify

Run the 20 checks in [`verification.md`](verification.md) and take a screenshot of each result.

## Troubleshooting tips

- Port not forwarding after cabling a PC? Port security may have learned a different MAC – `clear port-security sticky interface fa0/x` then `shutdown` / `no shutdown`.
- Clients not getting DHCP: check `show ip dhcp snooping` (uplink must be trusted) and `show ip dhcp binding` on the core.
- No Internet: check `show ip route` on the core for the default route and `show ip nat translations` on R1.
