<div align="center">

# Network

**Last updated:** 2026-12-02

This folder documents the lab network: how the VMs (Virtual Machines) are addressed and which traffic is allowed between them. The lab sits on a shared home network, so one goal is to keep attacker traffic off it.

**Status:** The `default` network and the host firewall are built. The attacker and target networks are planned. See the [status labels](../README.md#status).

</div>

<br>
<div align="center">

# Contents

| File | Purpose | Status |
|---|---|---|
| [topology.md](topology.md) | As-built and planned diagrams | Written |
| [addressing-plan.md](addressing-plan.md) | Subnets, gateways, DHCP (Dynamic Host Configuration Protocol) pools, fixed leases | Not written yet |
| [firewall-rules.md](firewall-rules.md) | Sanitized rule set and rule order | Not written yet |

</div>

<br>
<div align="center">

# Design Goals

</div>

- Keep the attacker VM and the target VMs on separate networks, with the host as the only path between them.
- Allow only the traffic each scenario needs, and deny everything else.
- Keep lab traffic off the shared home LAN (Local Area Network).
- Keep the Wazuh dashboard and agent ports reachable only by the main device and the agents.
- Reach the host remotely through Tailscale, limited to SSH (Secure Shell).

<br>
<div align="center">

# Networks

</div>

| Network | Range | Type | Members | Status |
|---|---|---|---|---|
| `default` | 192.168.122.0/24 | libvirt NAT (Network Address Translation) | Management, with all three VMs on it today | Configured, untested |
| `attacker-net` | 192.168.100.0/24 | Isolated  | Kali | Planned |
| `target-net` | 192.168.200.0/24 | Isolated  | Ubuntu and Windows targets | Planned |

_Planned addresses: the host is `.1` on each lab network, Kali is `192.168.100.10`, Ubuntu is `192.168.200.10`, Windows is `192.168.200.20`, and DHCP hands out `.100` to `.199`._

<br>
<div align="center">

# Traffic Policy (Planned)

The policy is default deny. These are the only allowed paths:

</div>

| From | To | Allowed | Purpose |
|---|---|---|---|
| Kali | Ubuntu target | ICMP (Internet Control Message Protocol) echo request only | Scenario 1 allowed path |
| Kali | Windows target | Nothing | Scenario 1 blocked path |
| Kali, through the lab NIC | Home LAN and internet | Nothing | Protects other devices on the shared network |
| Targets | Attacker network | Nothing | Targets cannot start connections to the attacker |
| Targets | Wazuh manager | TCP 1514 and 1515 | Agent traffic |
| Main device | Host | SSH on TCP 22 (LAN or Tailscale), dashboard over HTTPS | Administration |

_Each scenario adds the extra rules it needs, and the scenario report lists them._

## Management NICs

Kali and the targets keep a NIC (Network Interface Card) on `default` for updates. Traffic inside one bridge never reaches the host's FORWARD rules, so with those NICs up, Kali can reach the targets directly. During scenario runs the management links stay down.

## Conventions

- Addresses outside the lab ranges are placeholders such as `<HP_LAN_IP>`.
- The lab ranges are documented on purpose, and they are not tied to a real network.
- Captures, raw `iptables-save` dumps, and VM definitions are not committed.

<br>
<div align="center">

# Related Pages

</div>

- [Host hardening](../docs/host-hardening.md)
- [Design decisions](../docs/decisions.md)
- [Issues and mitigations](../mitigations/README.md)
- [Tests](../tests/)
- [Scenarios](../scenarios/)

<br>
<div align="center">

# References

</div>

- [libvirt network XML format](https://libvirt.org/formatnetwork.html)
- [libvirt firewall behavior](https://libvirt.org/firewall.html)
- [Docker and iptables](https://docs.docker.com/engine/network/firewall-iptables/)
- [CISA: Layering Network Security Through Segmentation](https://cybersecurity.gov/sites/default/files/2023-01/layering-network-security-segmentation_infographic_508_0.pdf)
- [Tailscale access control](https://tailscale.com/docs/features/access-control/acls)