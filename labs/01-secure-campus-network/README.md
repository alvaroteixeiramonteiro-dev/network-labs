# Secure Campus Network: VLANs, Inter-VLAN Routing and Layer 2 Security

A Cisco Packet Tracer lab that builds a small segmented company network and hardens its switching layer. It was built as a practical assessment for the module on security policies in IT systems (CET in Information Systems Technologies and Programming, CINEL), then reviewed and completed against the requirements.

## What this lab demonstrates

- IPv4 design with **VLSM** from a single /16 block
- **VLANs** propagated with **VTP** (v2, server/client)
- **Router-on-a-stick** inter-VLAN routing with a native management VLAN that has no gateway
- Central **DHCP** server reached through `ip helper-address` (DHCP relay)
- **Hardened trunks**: DTP disabled, native VLAN 50, only the required VLANs allowed
- **SSH v2** management restricted to one management host (ACL on the VTY lines), with a full-privilege local user
- **Port Security**, **DHCP Snooping** (rate limit 10) and **Dynamic ARP Inspection**
- Unused switch ports administratively shut down

## Topology

![Topology](docs/01-topology.png)

```
                         [DNS/DHCP server] 172.17.8.106/30
                                  |
                              RCENTRAL (router, Gi0/1 = 172.17.8.105/30)
                                  | Gi0/0 (trunk, sub-interfaces .10 .20 .30 .40 .50)
 [GESTAO laptop]--Fa0/6--  SW-CENTRAL (VTP server)
                          /      |        |        \
                     Fa0/1    Fa0/2     Fa0/3     Fa0/4
                       |        |         |         |
                  SW-RIGHT1  SW-LEFT1  SW-LEFT2  SW-RIGHT2
                  (PCs)      (PCs)     (Wi-Fi AP) (PCs)
```

| Link | Ports |
| --- | --- |
| RCENTRAL Gi0/0 ↔ SW-CENTRAL | Fa0/5 (trunk) |
| SW-CENTRAL ↔ SW-RIGHT1 | Fa0/1 ↔ Fa0/1 |
| SW-CENTRAL ↔ SW-LEFT1 | Fa0/2 ↔ Fa0/2 |
| SW-CENTRAL ↔ SW-LEFT2 | Fa0/3 ↔ Fa0/3 |
| SW-CENTRAL ↔ SW-RIGHT2 | Fa0/4 ↔ Fa0/4 |
| SW-CENTRAL ↔ management laptop | Fa0/6 (VLAN 50) |
| RCENTRAL Gi0/1 ↔ DNS/DHCP server | /30 link |

Access ports: SW-RIGHT1 Fa0/2 (VLAN 10), Fa0/3 (VLAN 20); SW-LEFT1 Fa0/1 (VLAN 10), Fa0/3 (VLAN 20); SW-RIGHT2 Fa0/22 and Fa0/23 (VLAN 30), Fa0/24 (VLAN 20); SW-LEFT2 Fa0/24 (access point, VLAN 40).

## Addressing plan (VLSM from 172.17.0.0/16)

| Network | VLAN | Hosts needed | Network address | Mask | Usable range | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| MARKETING | 10 | 1020 | 172.17.0.0 | /22 (255.255.252.0) | 172.17.0.1 – 172.17.3.254 | 172.17.3.255 |
| CONTABILIDADE | 20 | 515 | 172.17.4.0 | /22 (255.255.252.0) | 172.17.4.1 – 172.17.7.254 | 172.17.7.255 |
| PRODUCAO | 30 | 30 | 172.17.8.64 | /27 (255.255.255.224) | 172.17.8.65 – 172.17.8.94 | 172.17.8.95 |
| GUEST | 40 | 50 | 172.17.8.0 | /26 (255.255.255.192) | 172.17.8.1 – 172.17.8.62 | 172.17.8.63 |
| native-GESTAO | 50 | 6 | 172.17.8.96 | /29 (255.255.255.248) | 172.17.8.97 – 172.17.8.102 | 172.17.8.103 |
| Router–server link | – | 2 | 172.17.8.104 | /30 (255.255.255.252) | 172.17.8.105 – 172.17.8.106 | 172.17.8.107 |

- Gateways (first usable address): .0.1, .4.1, .8.65 and .8.1 on RCENTRAL sub-interfaces `Gi0/0.10`, `.20`, `.30`, `.40`.
- VLAN 50 (management and native) has **no gateway**, so it cannot be routed to the other VLANs.
- Switch management addresses on VLAN 50: SW-CENTRAL .97, SW-LEFT1 .98, SW-LEFT2 .99, SW-RIGHT1 .100, SW-RIGHT2 .101. The management laptop uses .102.

### DHCP pools (server 172.17.8.106)

Each pool skips the first 20 addresses of its network and hands out the DNS server `172.17.8.106`.

| Pool | Default gateway | First leased address | Last leased address |
| --- | --- | --- | --- |
| VLAN10 | 172.17.0.1 | 172.17.0.21 | 172.17.3.254 |
| VLAN20 | 172.17.4.1 | 172.17.4.21 | 172.17.7.254 |
| VLAN30 | 172.17.8.65 | 172.17.8.85 | 172.17.8.94 |
| VLAN40 | 172.17.8.1 | 172.17.8.21 | 172.17.8.62 |

## What is configured where

| Feature | Where | Notes |
| --- | --- | --- |
| VTP v2, domain `cinel.local` | SW-CENTRAL (server), other switches (client) | VLANs created once on SW-CENTRAL |
| Router-on-a-stick | RCENTRAL `Gi0/0.10/.20/.30/.40/.50` | `.50` is the native sub-interface without IP |
| DHCP relay | RCENTRAL sub-interfaces | `ip helper-address` towards the DHCP server |
| Trunk hardening | All inter-switch links | `switchport nonegotiate`, native VLAN 50, allowed VLANs 10,20,30,40,50 |
| SSH v2 only | All switches | Domain `cinel.local`, local user `admin` (privilege 15), 5-minute exec-timeout, VTY ACL permitting only 172.17.8.102 |
| DHCP Snooping | All switches | VLANs 10–50, trust on uplinks, `limit rate 10` on access ports |
| Dynamic ARP Inspection | All switches | VLANs 10–50, trust on uplinks |
| Unused ports | All switches | Administratively shut down |
| Baseline | Router and SW-CENTRAL | Hostnames, `enable secret`, console password, banner, `service password-encryption` |

### Port Security policy

| VLAN | Ports | Maximum MACs | Learning | Violation mode |
| --- | --- | --- | --- | --- |
| 10 (MARKETING) | SW-LEFT1 Fa0/1, SW-RIGHT1 Fa0/2 | 1 | Dynamic | `shutdown` |
| 20 (CONTABILIDADE) | SW-LEFT1 Fa0/3, SW-RIGHT1 Fa0/3, SW-RIGHT2 Fa0/24 | 1 | Dynamic | `protect` |
| 30 (PRODUCAO) | SW-RIGHT2 Fa0/22, Fa0/23 | 1 | Static (configured per port) | `shutdown` |
| 40 (GUEST) | SW-LEFT2 Fa0/24 (access point) | 3 | Dynamic | `protect` |

SW-CENTRAL has no Port Security: its ports are trunks and the management port. Defaults (`maximum 1`, `violation shutdown`) are not printed by `show running-config`.

The sanitised configurations (password hashes removed) are in [`configs/`](configs/). VLANs and VTP are stored in `vlan.dat`, so `show running-config` does not list them; the reference commands are appended as comments at the end of each switch file.

## Verification

Evidence from the lab, in [`docs/`](docs/):

| Test | Result | File |
| --- | --- | --- |
| Inter-VLAN connectivity | A VLAN 10 PC receives `172.17.0.21` by DHCP and reaches hosts in VLANs 20, 30 and 40 | [02](docs/02-inter-vlan-connectivity.png) |
| SSH from a user VLAN | A VLAN 10 PC cannot reach the management VLAN: connection times out | [03](docs/03-ssh-denied-from-vlan10.png) |
| Port Security on SW-RIGHT2 | Fa0/22 and Fa0/23 hold one configured MAC each (shutdown), Fa0/24 one dynamic MAC (protect), zero violations | [04](docs/04-port-security-sw-right2.png) |

Commands used to check each feature:

```
show vtp status                    ! on every switch
show vlan brief
show interfaces trunk
show interfaces status             ! unused ports should be 'disabled'
show ip interface brief            ! on RCENTRAL
show ip dhcp snooping binding
show ip arp inspection vlan 10
show port-security
show port-security address
show running-config | include username
ssh -l admin 172.17.8.97           ! from the management laptop only
```

## Limitations and possible improvements

- The access point in VLAN 40 (GUEST) is open (no WPA2/WPA3), which is acceptable as a lab simplification but not for a real network.
- The management port on SW-CENTRAL (Fa0/6) has no Port Security.
- There are no ACLs between user VLANs and no NAT; the lab focuses on Layer 2 hardening.
- VTP is convenient but a known risk in production (a switch with a higher revision number can overwrite the VLAN database); transparent mode is often preferred.
- The VTP password (`cisco`) and the SSH/enable credentials are lab values. Real passwords must never be committed; the hashes in `configs/` were removed on purpose.

## Lab layout

```
.
├── README.md
├── configs/        sanitised running-configs, one file per device
└── docs/           screenshots and verification evidence
```

The Packet Tracer file (`.pkt`) is not published: it can be added once it is confirmed that publishing it is fine.

## Skills practised

VLSM design, VLAN/VTP, inter-VLAN routing, DHCP relay, SSH hardening, Port Security, DHCP Snooping, Dynamic ARP Inspection, Cisco IOS troubleshooting and documentation.
