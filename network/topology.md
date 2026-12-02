<div align="center">

# Network Topology

**Last updated:** 2026-12-02

Below are the two diagrams with the first shows what is built today and the second shows the planned design for the attacker and target networks. Both use placeholders and lab ranges only.

</div>

<br>
<div align="center">

## D1. As Built

**Status:** Configured, untested.

All three VMs share the libvirt `default` network. The host firewall protects the host and the Wazuh ports, and it cannot filter traffic between VMs on the same virtual switch.

</div>

```mermaid
flowchart LR
  Net(["☁️ Internet"])

  subgraph LAN["🏠 Home LAN (shared with other tenants)"]
    Router{{"Landlord router"}}
    GIG["💻 Gigabyte G6 KF<br/>Windows 11<br/>Wireshark, SSH, Tailscale"]
  end

  subgraph HP["🖥️ HP host: Ubuntu 24.04"]
    FW{{"🛡️ iptables<br/>INPUT and FORWARD default-deny<br/>DOCKER-USER allowlist"}}
    WZ["🐳 Wazuh 4.14.5<br/>indexer, manager, dashboard"]
    subgraph DEF["libvirt default: 192.168.122.0/24 (NAT)"]
      Kali["🐉 Kali VM<br/>3 GB RAM"]
      Ubu["💻 Ubuntu 24.04 VM<br/>4 GB RAM"]
      Win["💻 Windows 11 VM<br/>4 GB RAM"]
    end
    Flat["⚠️ Flat network: the host firewall cannot filter VM to VM traffic"]
  end

  Net --- Router
  Router ---|"Wi-Fi"| FW
  Router --- GIG
  GIG -->|"SSH TCP 22, dashboard HTTPS"| FW
  GIG -.->|"Tailscale, TCP 22 only"| FW
  FW --> WZ
  Ubu -->|"agent 1514, 1515"| WZ
  Win -->|"agent 1514, 1515"| WZ
  DEF -->|"NAT to Wi-Fi"| Router
  Flat -.- DEF
```

<br>
<div align="center">

# D2. Planned

**Status:** In progress.

Perform network segmentation for the VMs with Kali sits on `attacker-net` and the two targets sit on `target-net`. The HP routes between them, and the lab rules decide what crosses. Dashed boxes are networks not yet built.

</div>

```mermaid
flowchart LR
  Net(["☁️ Internet"])
  LAN["🏠 Home LAN<br/>(other tenants)"]
  GIG["💻 Gigabyte G6 KF<br/>Windows 11<br/>Wireshark, SSH, Tailscale"]

  subgraph HP["🖥️ HP host: Ubuntu 24.04 (router and firewall)"]
    FW{{"🛡️ iptables lab rules<br/>FORWARD default-deny<br/>DOCKER-USER policy"}}
    WZ["🐳 Wazuh 4.14.5<br/>reached at 192.168.200.1"]
    CAP["📡 tcpdump on both lab bridges"]
    DEF["default: 192.168.122.0/24<br/>NAT, management only"]
    subgraph ATK["attacker-net: 192.168.100.0/24"]
      Kali["🐉 Kali VM<br/>192.168.100.10"]
    end
    subgraph TGT["target-net: 192.168.200.0/24"]
      Ubu["💻 Ubuntu 24.04 VM<br/>192.168.200.10"]
      Win["💻 Windows 11 VM<br/>192.168.200.20"]
    end
  end

  DEF -->|"NAT"| Net
  GIG -.->|"SSH TCP 22, LAN or Tailscale"| FW
  Kali ==>|"attack traffic"| FW
  FW ==>|"ICMP allowed"| Ubu
  FW -.->|"blocked"| Win
  ATK -.->|"dropped"| LAN
  Kali -.-|"management NIC: updates, SSH from HP"| DEF
  Ubu -.-|"management NIC"| DEF
  Win -.-|"management NIC"| DEF
  Ubu -->|"agent 1514, 1515"| WZ
  Win -->|"agent 1514, 1515"| WZ
  CAP -.- ATK
  CAP -.- TGT

  style ATK stroke-dasharray: 5 5
  style TGT stroke-dasharray: 5 5
  style FW stroke-dasharray: 5 5
```

<br>
<div align="center">

# Legend

</div>

| Symbol | Meaning |
|---|---|
| Solid arrow | Traffic path that exists today, or the planned agent path |
| Dashed arrow or line | Restricted, blocked, or management-only path |
| Thick arrow | Scenario 1 attack path |
| Dashed box | Network or rule set not yet built |
| 🛡️ hexagon | Firewall enforcement point |

<br>
<div align="center">

# Notes

</div>

- During scenario runs, the management NICs (Network Interface Cards) on Kali and the targets stay link-down, so traffic cannot bypass the lab path.
- The attacker network has no route to the home LAN. The planned rules drop that traffic, which protects other devices on the shared network.
- Capture runs on both lab bridges, so a packet seen on one and missing on the other shows a block.

<br>
<div align="center">

# Related Pages

</div>

- [Addressing plan](addressing-plan.md)
- [Host hardening](../docs/host-hardening.md)
- [Design decisions](../docs/decisions.md)

<br>
<div align="center">

# References

</div>

- [libvirt network XML format](https://libvirt.org/formatnetwork.html)
- [Mermaid flowchart syntax](https://mermaid.js.org/syntax/flowchart.html)
- [GitHub Docs: Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)