# Sophos XGS Firewall Guide

**How to set up and run a Sophos XGS firewall for an office network**, from the first login to VPN, high availability and troubleshooting.

### [Open the full guide](sophos-xgs-sfos-documentation.md)

## The design

```mermaid
flowchart TD
  I[Internet] --> W[WAN zone]
  W --> F{{Sophos XGS firewall}}
  F --> L[LAN<br/>staff devices]
  F --> S[Servers]
  F --> G[Guest Wi-Fi]
  F <-- encrypted --> V[Remote users and branch offices]
  F --> C[Logs and Sophos Central]
```

Every path between zones passes through the firewall, so each one needs a rule that allows it.

## How traffic is checked

```mermaid
flowchart TD
  P[Packet] --> R{Firewall rule} --> N[NAT] --> T[TLS inspection] --> X[IPS and threat protection] --> A[Web and app control] --> Q[Traffic shaping] --> O[Allowed]
  R -- no match --> D[Dropped and logged]
```

This is a simplified view for reading the chapters, not the exact internal order of every module.

## What the guide covers

| Stage | Chapters |
|---|---|
| **Set up** | Licensing, interfaces and zones, DHCP and DNS |
| **Control** | Firewall rules, NAT, web and application control |
| **Protect** | IPS, advanced threat protection, TLS inspection |
| **Connect** | Site-to-site VPN, remote access, AD, RADIUS and STAS sign-in |
| **Keep it running** | High availability, traffic shaping, logs and SIEM, backups and firmware, Sophos Central, CLI diagnostics |

Most chapters follow the same shape: overview, prerequisites, steps, verification and best practices.

## Before you change a live firewall

1. Export a backup.
2. Change one thing at a time.
3. Keep a second way in, such as a console cable.
4. Test, then write down what changed.

Replace every example address, name and password with your own. This is independent documentation, not an official Sophos publication.

## Contact

Made by **Tasnim Rahman Tanim** · [GitHub](https://github.com/TanimSec) · [LinkedIn](https://www.linkedin.com/in/contacttasnimrahmantanim)
