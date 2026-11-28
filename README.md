<div align="center">

# Hi, I'm Kaleb 👋

**ICT Support & Homelab Builder | Canberra, ACT**  
[Jump to At a Glance](#at-a-glance) · [Homelab](#homelab--infrastructure) · [Labs & Docs](#labs--documentation) · [Connect](#connect)

</div>

---

## At a Glance

* **Goal:** Building a career in ICT Service Desk, Systems / Application Support, and Managed Services across Canberra (MSP & APS).
* **Hands-On Lab:** Repurposed hardware homelab + Cisco Packet Tracer network topologies + documented troubleshooting logs.
* **Core Focus:** Frontline technical support, Microsoft 365 & Entra ID, basic networking & routing, Docker containers, and clear documentation.
* **Work Eligibility:** Australian citizen based in Canberra, ACT · Full driver's licence · Security clearance eligible.

---

## Homelab & Infrastructure

I use repurposed hardware and overlay networking to practice real-world systems administration, container deployment, and fault isolation without exposing services to the public internet.

```mermaid
flowchart LR
    MBA["M3 MacBook Air<br/>(Admin & Browser)"] -- "Tailscale Mesh" --> MB["2010 MintBook Pro<br/>(Wi-Fi to Ethernet Bridge)"]
    MB -- "10.42.0.x LAN" --> OPT["Dell OptiPlex 390<br/>(optiplex-lab1 · Ubuntu Server)"]
    OPT --- JEL["Docker: Jellyfin<br/>(100.115.17.59:8096)"]
```

* **`optiplex-lab1` (Dell OptiPlex 390):** Running Ubuntu Server, Docker Engine + Docker Compose, and a containerized **Jellyfin** media server reachable privately over **Tailscale** (`100.115.17.59:8096`).
* **`mintbook` (2010 MacBook Pro):** Configured as a headless, lid-closed Linux Mint Wi-Fi-to-Ethernet bridge with remote access (`xrdp`) and power/thermal tuning.
* **What I Document:** Real issues and fixes—such as diagnosing physical Ethernet link drops (`Lost carrier`) via cable swap, recovering interrupted `dpkg` states, and keeping container config persistent.

---

## Labs & Documentation

* **Enterprise Office Network (Cisco Packet Tracer):** Multi-subnet network design with routing, DHCP relay (`ip helper-address`), and wireless access points, complete with `README.md`, `BUILD_LOG.md`, and topology/verification screenshots.
* **Troubleshooting & Runbooks:** Plain-English notes covering how I isolate hardware, connectivity, and configuration problems and verify fixes step by step.
* **Credentials & Training:** Microsoft Applied Skills (Microsoft Entra identities & access, AI research agents), Cisco Networking Academy (Packet Tracer & networking fundamentals), and ongoing Microsoft 365 / cloud study.

---

## Connect

* **LinkedIn:** [linkedin.com/in/kaleb-hall-54021633b](https://www.linkedin.com/in/kaleb-hall-54021633b/)
* **Location:** Canberra, ACT, Australia
