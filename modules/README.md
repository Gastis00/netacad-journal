# Modules (Concept Notes)

Structured by Cisco NetAcad module and section so you can jump straight to any topic and see how concepts connect across notes, daily logs, and Packet Tracer labs.

## Module 1 — Networking Today / Introduction to Networks

```mermaid
flowchart LR
    S13["1.3 Representations & Topologies"] --> S14["1.4 Common Types of Networks"]
    S14 --> S15["1.5 Internet Connections"]
    S15 --> S16["1.6 Reliable Networks"]
    S13 --> Lab["Lab 1.5.5 / act1.pkt"]
    S14 --> Lab
    S15 --> Lab
    S16 -. "next topic" .-> Lab
```

| Section | Progress | Topic File | Practiced In |
| --- | --- | --- | --- |
| 1.3 Network Representations and Topologies | ✅ 3 / 3 | [1.3-network-representations-and-topologies.md](01-introduction-to-networks/1.3-network-representations-and-topologies.md) | [Day 1 Log](../daily/2026-12-23.md) · [Lab 1.5.5](../labs/day-01-network-representation/README.md) |
| 1.4 Common Types of Networks | ✅ 5 / 5 | [1.4-common-types-of-networks.md](01-introduction-to-networks/1.4-common-types-of-networks.md) | [Day 1 Log](../daily/2026-12-23.md) · [Lab 1.5.5](../labs/day-01-network-representation/README.md) |
| 1.5 Internet Connections | ✅ 5 / 5 | [1.5-internet-connections.md](01-introduction-to-networks/1.5-internet-connections.md) | [Day 1 Log](../daily/2026-12-23.md) · [Lab 1.5.5](../labs/day-01-network-representation/README.md) |
| 1.6 Reliable Networks | ⏳ 0 / 6 | [1.6-reliable-networks.md](01-introduction-to-networks/1.6-reliable-networks.md) | Upcoming |

## Convention for New Sections

- Add each section as `modules/<XX-module-slug>/<X.Y-section-slug>.md`.
- Include a **Connections** footer linking to: previous/next sections, the relevant `daily/YYYY-MM-DD.md` entry, and any matching lab in `labs/`.
