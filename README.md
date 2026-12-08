# network-labs

Hands-on networking and systems labs built and documented as a portfolio: Cisco Packet Tracer, VirtualBox and Linux/Windows Server. Each lab has its own folder with an explanation, sanitised configurations and verification evidence.

## Labs

| # | Lab | Tools | Topics | Status |
| --- | --- | --- | --- | --- |
| 01 | [Secure Campus Network](labs/01-secure-campus-network/) | Cisco Packet Tracer | VLSM, VLANs and VTP, router-on-a-stick, DHCP relay, SSH v2, Port Security, DHCP Snooping, Dynamic ARP Inspection | Published |

### Planned

- Windows Server in VirtualBox: Active Directory, DNS, DHCP and Group Policy.
- Firewall and segmentation with pfSense or OPNsense.
- Network storage with TrueNAS and a 3-2-1 backup plan.

## Conventions

- Every lab folder contains a `README.md` (design, addressing, what is configured where, how it was verified), `configs/` and `docs/`.
- Configurations are sanitised: password hashes and other secrets are removed before publishing.
- Packet Tracer project files and course handouts are not published.
- Commits follow Conventional Commits, with the lab as scope (for example `docs(lab01): add README`).

## About

Built by Álvaro Monteiro as part of the CET in Information Systems Technologies and Programming (CINEL). Some labs start from course exercises and are corrected, completed and documented by me; the others are built from scratch.
