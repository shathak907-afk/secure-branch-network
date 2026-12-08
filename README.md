# Secure Branch Office Network – Cisco Packet Tracer Lab

A segmented, security-hardened network design for a ~60-user branch office, built with Cisco IOS on Layer 3 core / Layer 2 access architecture. The design separates users, IP cameras, guests, servers and device management into isolated VLANs and enforces who-can-talk-to-whom with ACLs at the core.

**Author:** Shatha Almufarji – Computer Networks & Security graduate · [LinkedIn](https://www.linkedin.com/in/shatha-almufarji-225093265)

---

## Topology

```mermaid
flowchart TB
    NET(("Internet<br/>8.8.8.8"))
    ISP["ISP router<br/>203.0.113.1"]
    R1["R1 – Edge router (ISR 4331)<br/>NAT/PAT · OSPF default route"]
    CORE["CORE-SW – L3 switch (3650)<br/>Inter-VLAN routing · DHCP · ACLs"]
    SRV["Server farm – VLAN 60<br/>NVR · DNS/Web · Syslog/NTP"]
    A1["ACC-SW1 (2960) – Floor 1<br/>ADMIN · IT · STAFF"]
    A2["ACC-SW2 (2960) – Floor 2<br/>STAFF · CCTV · GUEST"]
    U1["PCs – VLAN 10/20/30"]
    CAM["IP cameras – VLAN 40"]
    AP["Guest AP – VLAN 50"]

    NET --- ISP
    ISP ---|"203.0.113.0/30"| R1
    R1 ---|"10.0.0.0/30 (routed)"| CORE
    CORE --- SRV
    CORE ===|"802.1Q trunk"| A1
    CORE ===|"802.1Q trunk"| A2
    A1 --- U1
    A2 --- CAM
    A2 --- AP
```

---

## VLAN & IP addressing plan

| VLAN | Name      | Subnet            | Gateway        | Purpose                          |
|-----:|-----------|-------------------|----------------|----------------------------------|
| 10   | ADMIN     | 192.168.10.0/24   | 192.168.10.1   | Management & finance staff       |
| 20   | IT        | 192.168.20.0/26   | 192.168.20.1   | IT team (only VLAN allowed to manage devices) |
| 30   | STAFF     | 192.168.30.0/24   | 192.168.30.1   | General employees (both floors)  |
| 40   | CCTV      | 192.168.40.0/24   | 192.168.40.1   | IP cameras – isolated            |
| 50   | GUEST     | 192.168.50.0/24   | 192.168.50.1   | Visitors – Internet only         |
| 60   | SERVERS   | 192.168.60.0/28   | 192.168.60.1   | NVR, DNS/Web, Syslog/NTP         |
| 99   | MGMT      | 192.168.99.0/28   | 192.168.99.1   | Switch management interfaces     |
| 999  | BLACKHOLE | –                 | –              | Native VLAN + unused ports       |

Point-to-point links: R1 ↔ CORE `10.0.0.0/30`, R1 ↔ ISP `203.0.113.0/30`.
Full device/port table: [`docs/ip-addressing.md`](docs/ip-addressing.md).

---

## Security controls

| Layer | Control | What it prevents |
|-------|---------|------------------|
| Segmentation | 7 VLANs, trunks carry only required VLANs | Lateral movement between departments |
| Guest isolation | `GUEST-IN` ACL – Internet + DNS only | Visitors reaching internal hosts |
| CCTV isolation | `CCTV-IN` ACL – cameras talk to NVR only | Compromised camera used as pivot / data exfiltration |
| Management plane | `MGMT-OUT` ACL + `VTY-ACCESS` – SSH only from IT/MGMT | Users logging into network devices |
| Device hardening | SSHv2, local users, `enable secret`, password encryption, HTTP server off, login banner, exec timeout | Credential sniffing (Telnet), unauthorized access |
| Access ports | Port security (sticky MAC, max 2 / max 1 for cameras), PortFast + BPDU Guard | Rogue devices, unauthorized switches, STP attacks |
| DHCP | DHCP snooping, trusted uplinks only, rate limiting | Rogue DHCP server / DHCP starvation |
| Trunks | Native VLAN 999, DTP disabled (`nonegotiate`), pruned allowed list | VLAN hopping |
| Unused ports | Shut down and placed in VLAN 999 | Plug-and-connect access |
| Visibility | Central Syslog + NTP on 192.168.60.12, timestamps | Untraceable events |

Details and rationale: [`docs/security-controls.md`](docs/security-controls.md).

---

## Routing & services

- **Inter-VLAN routing** on the core switch (SVIs), core is STP root for all VLANs (Rapid PVST+).
- **OSPF area 0** between core and edge router; R1 injects the default route with `default-information originate`.
- **NAT overload (PAT)** on R1 for Internet access.
- **DHCP** served by the core switch, with the first 10 addresses of every pool reserved.

---

## Repository structure

```
configs/        Full IOS configuration for every device (paste-ready)
docs/           IP plan, security design, verification test plan, build guide
```

## How to reproduce

Follow [`docs/build-guide.md`](docs/build-guide.md): place the devices, cable them as listed, paste each file from `configs/`, then run the checks in [`docs/verification.md`](docs/verification.md).

> All passwords in this repository are lab-only examples. Never reuse them on real equipment.

## Skills demonstrated

VLAN design · 802.1Q trunking · Inter-VLAN routing · OSPF · NAT/PAT · DHCP · Extended & standard ACLs · Port security · DHCP snooping · STP hardening · SSH hardening · Network documentation
