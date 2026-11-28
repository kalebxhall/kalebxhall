<div align="center">

# Hi, I'm Kaleb 👋

**Tinkering with Linux, homelab gear, networking labs, and AI workflows**  
Jump to [What I'm Doing](#what-im-doing) · [Homelab](#homelab) · [Labs & Notes](#labs--notes) · [Links](#links)

</div>

---

## The Basics

* **Personal Log:** Using GitHub as a working journal to document what I build, break, fix, and learn—not a resume or job pitch.
* **Hands-On Focus:** Repurposed hardware, Ubuntu Server & Docker, Cisco Packet Tracer topologies, Microsoft 365 & Entra ID, and CLI/AI workflows.
* **Homelab: Ubuntu Server ran lab where I'm learning how everything works as I go through from learning Linux through to learning the Terminal
* **Learning Style:** Building things step by step, writing down what went wrong and how it got resolved, and keeping half-baked or private projects off the front page.

---

## Homelab

Running small experiments on repurposed hardware and a private overlay mesh so services stay off the public internet while I learn how systems fit together.

```mermaid
flowchart LR
    MBA["M3 MacBook Air<br/>(Admin & Browser)"] -- "Tailscale Mesh" --> MB["2010 MacBook Pro<br/>(Linux Mint · Wi-Fi to Ethernet Bridge)"]
    MB -- "Ethernet Bridge" --> OPT["Dell OptiPlex 390<br/>(Ubuntu Server · Docker)"]
    OPT --- JEL["Docker: Jellyfin<br/>(Private Mesh Only)"]
```
### Dell OptiPlex 390

* Running Ubuntu Server, Docker Engine + Docker Compose, and a self-hosted **Jellyfin** media server reachable over a private Tailscale mesh with no public inbound ports exposed.

### 2010 MacBook Pro (`mintbook`)

* Configured as a headless, lid-closed Linux Mint Wi-Fi-to-Ethernet bridge with `xrdp` remote access and thermal/power tuning.

### What I Log:
* Real faults and fixes—swapping a bad Ethernet cable causing `Lost carrier` drops, recovering interrupted `dpkg` states, and keeping container config persistent.

---

## Labs & Notes

* **Office Network Topology (Cisco Packet Tracer):** Multi-subnet lab with routers, switches, DHCP, wireless access points, and step-by-step build/troubleshooting notes.
* **Build Logs & Runbooks:** Plain-English notes on what broke, why it happened, and how it was fixed.
* **Study & Experiments:** Working through networking, Microsoft 365 / Entra ID, cloud/identity concepts, and practical CLI/AI workflows as I go.

---

## Links

* **LinkedIn:** [linkedin.com/in/kaleb-hall-54021633b](https://www.linkedin.com/in/kaleb-hall-54021633b/)
