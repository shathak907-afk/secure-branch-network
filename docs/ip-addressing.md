# IP Addressing & Port Map

## Network devices

| Device  | Model            | Interface   | IP address        | Connected to        |
|---------|------------------|-------------|-------------------|---------------------|
| ISP     | ISR 4331         | G0/0/0      | 203.0.113.1/30    | R1 G0/0/0           |
| ISP     | ISR 4331         | Loopback0   | 8.8.8.8/32        | (simulated Internet)|
| R1      | ISR 4331         | G0/0/0      | 203.0.113.2/30    | ISP G0/0/0          |
| R1      | ISR 4331         | G0/0/1      | 10.0.0.1/30       | CORE-SW G1/0/1      |
| CORE-SW | Catalyst 3650    | G1/0/1      | 10.0.0.2/30 (routed) | R1 G0/0/1        |
| CORE-SW | Catalyst 3650    | G1/0/2      | trunk             | ACC-SW1 G0/1        |
| CORE-SW | Catalyst 3650    | G1/0/3      | trunk             | ACC-SW2 G0/1        |
| CORE-SW | Catalyst 3650    | VLAN 99     | 192.168.99.1/28   | –                   |
| ACC-SW1 | Catalyst 2960    | VLAN 99     | 192.168.99.2/28   | –                   |
| ACC-SW2 | Catalyst 2960    | VLAN 99     | 192.168.99.3/28   | –                   |

## Servers (VLAN 60, static)

| Server        | IP              | Port on CORE-SW | Service                 |
|---------------|-----------------|-----------------|-------------------------|
| NVR           | 192.168.60.10   | G1/0/10         | Camera recording        |
| DNS / Web     | 192.168.60.11   | G1/0/11         | DNS, intranet HTTP      |
| Syslog / NTP  | 192.168.60.12   | G1/0/12         | Central logs, time sync |

Servers use gateway 192.168.60.1 and DNS 192.168.60.11.

## Access port assignment

| Switch  | Ports        | VLAN | Use                    |
|---------|--------------|------|------------------------|
| ACC-SW1 | Fa0/1–10     | 10   | ADMIN PCs              |
| ACC-SW1 | Fa0/11–14    | 20   | IT PCs                 |
| ACC-SW1 | Fa0/15–22    | 30   | STAFF PCs              |
| ACC-SW1 | Fa0/23–24, G0/2 | 999 | Unused (shutdown)    |
| ACC-SW2 | Fa0/1–12     | 30   | STAFF PCs              |
| ACC-SW2 | Fa0/13–20    | 40   | IP cameras             |
| ACC-SW2 | Fa0/21–22    | 50   | Guest access point     |
| ACC-SW2 | Fa0/23–24, G0/2 | 999 | Unused (shutdown)    |

## DHCP pools (served by CORE-SW)

| Pool  | Range handed out            | Reserved        |
|-------|-----------------------------|-----------------|
| ADMIN | 192.168.10.11 – .254        | .1 – .10        |
| IT    | 192.168.20.11 – .62         | .1 – .10        |
| STAFF | 192.168.30.11 – .254        | .1 – .10        |
| CCTV  | 192.168.40.11 – .254        | .1 – .10        |
| GUEST | 192.168.50.11 – .254        | .1 – .10        |
