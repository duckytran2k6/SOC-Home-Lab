<div align="center">

# SOC Home Lab

A personal home lab project to simulates the Security Operation Center (SOC) using my old laptop.

**Status:** In progress. See the [status table](#status) for what is built, tested, and planned.

![HomeLab Image](assets/homelab.png)

</div>

<br>
<div align="center">

# Overview

</div>

- **Problem statement:** Learning Cybersecurity as a beginner can be challenging with applying the fundamentals into real world applications. Especially with Blue Team when you have to understand the tech stacks, different tools' applications, and their behaviors across the vast network traffics before you can secure and protect the systems you are working with. Hence, this SOC home lab project serves a purpose for beginners like me to learn through realistic practical labs.
- **Goal:** To first understand my system through setting up an isolated lab environment using the limited resources. Then, perform tests against the setup to apply approppriate mitigations and perform different kinds of labs from basic to advance attack scenarios.
- **What it demonstrates:**
  - SIEM (Security Information and Event Management) deployment and agent management with Wazuh
  - Host firewall hardening with iptables
  - Network segmentation of attacker and target VMs with libvirt
  - Repeatable attack scenarios with detection evidence
- **Author:** Vuong Duc Tran | [GitHub](https://github.com/duckytran2k6) | [LinkedIn](https://www.linkedin.com/in/vuong-tran-61a86a330/)

<br>
<div align="center">

# Table of Content

</div>

<div align="center">

| ID | Title             |
|------|------------------------|
| 1    | [Lab Network](network/README.md)     |
| 2    | [Build and Network tests](tests/README.md)    |
| 3   | [Lab Mitigations](mitigations/README.md)  |
| 4 | [Extra Documentation](docs/README.md) |
| 5    | [SIEM Tool's configurations](siem-configurations/README.md) |

</div>

<br>
<div align="center">

# Status

</div>

Status labels: **Planned** (designed, not built), **Configured, untested** (built, quick-checked), **Verified** (the matching build test passed).

| Component | Status | Evidence |
|---|---|---|
| Host firewall (iptables, ip6tables) | Configured, untested | [docs/host-hardening.md](docs/host-hardening.md) |
| Wazuh SIEM (3 containers) | Configured, untested | [siem/wazuh/](siem/wazuh/) |
| Kali attacker VM | Configured, untested | - |
| Remote access (Tailscale) | Configured, untested | - |
| Offline VM backups | Configured, untested | - |
| Attacker and target networks | Planned | [network/topology.md](network/topology.md) |
| Lab firewall rules between networks | Planned | - |
| Rollback script | Planned | - |



<br>
<div align="center">

# Architecture

</div>

- **Topology diagrams (as built and planned):** [network/topology.md](network/topology.md)
- **Addressing plan:** [network/addressing-plan.md](network/addressing-plan.md)

### 1. Hardware

| Role | Device | CPU / RAM / Storage | OS |
|---|---|---|---|
| Lab host | HP Pavilion | <FILL> / 20 GB / 512 GB | Ubuntu 24.04 LTS |
| Main device | Gigabyte G6 KF | <FILL> / 16 GB / 1 TB | Windows 11 |

### 2. Virtual Machines

| VM | OS | RAM | Role | Networks |
|---|---|---|---|---|
| Kali | Kali Linux | 3 GB | Attacker | <FILL> |
| Ubuntu target | Ubuntu 24.04 | 4 GB | Target | <FILL> |
| Windows target | Windows 11 | 4 GB | Target | <FILL> |

### 3. Tool Stack

| Layer | Tool | Version | Purpose |
|---|---|---|---|
| Virtualization | libvirt | 10.0.0 | VM and virtual network management |
| Containers | Docker, Compose | 29.10.0, v5.8.0 | Runs the Wazuh stack |
| SIEM | Wazuh | 4.14.5 | Log collection, correlation, alerting |
| Firewall | iptables (nf_tables) | 1.8.10 | Host and lab policy |
| Remote access | Tailscale | <FILL> | Private access to the host |
| Capture | tcpdump, Wireshark | <FILL> | Packet evidence |
| Automation | Bash menu (`scripts/menu.sh`) | n/a | Starts and stops lab components |

<br>
<div align="center">

# Security Notes

</div>

- No credentials, keys, certificates, packet captures, or disk images are in this repository.
- Addresses outside the lab ranges are replaced with placeholders such as `<HP_LAN_IP>`.
- The home network is shared, so the lab is built to keep attacker traffic off it.

<br>
<div align="center">

# References

</div>

- [libvirt network XML format](https://libvirt.org/formatnetwork.html)
- [Wazuh documentation](https://documentation.wazuh.com/current/index.html)
- [Wazuh Docker deployment](https://documentation.wazuh.com/current/deployment-options/docker/index.html)
- [Tailscale access control](https://tailscale.com/docs/features/access-control/acls)
- [CISA: Layering Network Security Through Segmentation](https://cybersecurity.gov/sites/default/files/2023-01/layering-network-security-segmentation_infographic_508_0.pdf)
- [MITRE ATT&CK](https://attack.mitre.org/)

<br>
<div align="center">

# License

MIT. See [LICENSE](LICENSE).

</div>