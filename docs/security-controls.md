# Security Design

The goal is **least privilege at the network layer**: every group can reach only what its job needs.

## Traffic policy (who can reach what)

| From ↓ / To → | ADMIN | IT | STAFF | CCTV | SERVERS | MGMT | Internet |
|---------------|:-----:|:--:|:-----:|:----:|:-------:|:----:|:--------:|
| ADMIN         | ✔ | ✔ | ✔ | ✖¹ | ✔ | ✖ | ✔ |
| IT            | ✔ | ✔ | ✔ | ✖¹ | ✔ | ✔ | ✔ |
| STAFF         | ✔ | ✔ | ✔ | ✖¹ | ✔ | ✖ | ✔ |
| CCTV          | ✖ | ✖ | ✖ | –  | NVR only | ✖ | ✖ |
| GUEST         | ✖ | ✖ | ✖ | ✖  | DNS only | ✖ | ✔ |

¹ Requests can leave toward a camera, but the camera's reply is dropped by `CCTV-IN`, so no session is possible. Footage is viewed through the NVR.

## ACLs and placement

| ACL | Type | Applied | Logic |
|-----|------|---------|-------|
| `GUEST-IN` | Extended | CORE-SW `int vlan 50` **in** | Allow DHCP + DNS to 192.168.60.11, deny all RFC1918 internal ranges, allow the rest (Internet) |
| `CCTV-IN`  | Extended | CORE-SW `int vlan 40` **in** | Allow DHCP, allow only to NVR 192.168.60.10, deny everything else (including Internet) |
| `MGMT-OUT` | Extended | CORE-SW `int vlan 99` **out** | Only IT, MGMT and server subnets may send traffic into the management VLAN |
| `VTY-ACCESS` | Standard | `line vty` on every device | SSH sessions accepted only from IT and MGMT subnets |
| `NAT-INSIDE` | Standard | R1 NAT | Defines which internal ranges get translated |

Extended ACLs are placed **inbound, as close to the source as possible** (on the source VLAN's gateway) so unwanted traffic is dropped before it is routed.

## Layer 2 protections

- **Port security** – sticky MAC learning, max 2 MACs on user ports (PC + IP phone), max 1 on camera ports with `violation shutdown` so swapping a camera for a laptop disables the port.
- **PortFast + BPDU Guard** on all edge ports – a rogue switch plugged into a wall port is err-disabled immediately.
- **DHCP snooping** – only the uplink trunk is trusted; a rogue DHCP server on a user port is ignored. Rate-limited to stop DHCP starvation.
- **VLAN-hopping mitigation** – native VLAN moved to unused VLAN 999, DTP disabled with `switchport nonegotiate`, allowed VLANs pruned per trunk, unused ports shut down in VLAN 999, VLAN 1 SVI disabled.

## Device hardening

SSH version 2 with 2048-bit RSA keys, Telnet disabled, local user accounts, `enable secret`, `service password-encryption`, HTTP/HTTPS servers disabled, login banner, 10-minute exec timeout, CDP disabled toward the ISP, centralized Syslog and NTP with millisecond timestamps.

## Possible next steps

- Dynamic ARP Inspection and IP Source Guard (limited support in Packet Tracer)
- 802.1X port authentication with a RADIUS server
- A dedicated firewall (ASA) at the edge instead of router ACLs
- Redundant core switch with HSRP
