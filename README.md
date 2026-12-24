<img src="assets/icon.svg" width="64" height="64" alt="">

# netacad-journal

Daily networking study log, Cisco Networking Academy (NetAcad) topic notes, Packet Tracer labs, and practice polls — interconnected so every concept links to the day it was studied and the lab where it was practiced.

## How This Repo Is Organized

```mermaid
flowchart LR
    D["daily/<br/>Chronological study logs"] --> M["modules/<br/>NetAcad concepts by topic"]
    D --> L["labs/<br/>Packet Tracer files & walkthroughs"]
    M <--> L
    M <--> P["polls/<br/>Self-checks & quizzes"]
```

- [`modules/`](modules/README.md) — **Concept knowledge base** organized by NetAcad module & section (best for reviewing a topic like *Reliable Networks* or *Internet Connections*).
- [`daily/`](daily/README.md) — **Daily study logs** (`YYYY-MM-DD.md`) capturing progress, Q&A, mistakes fixed, and reflections.
- [`labs/`](labs/README.md) — **Packet Tracer labs** (`.pka` / `.pkt`), topologies, addressing tables, and troubleshooting notes.
- [`polls/`](polls/README.md) — **Quick review polls**, flashcards, and self-checks.

## Current Progress (Module 1)

| Section | Status | Notes | Linked Lab |
| --- | --- | --- | --- |
| 1.3 Network Representations and Topologies | ✅ 3 / 3 | [Notes](modules/01-introduction-to-networks/1.3-network-representations-and-topologies.md) | [1.5.5 Lab](labs/day-01-network-representation/README.md) |
| 1.4 Common Types of Networks | ✅ 5 / 5 | [Notes](modules/01-introduction-to-networks/1.4-common-types-of-networks.md) | [1.5.5 Lab](labs/day-01-network-representation/README.md) |
| 1.5 Internet Connections | ✅ 5 / 5 | [Notes](modules/01-introduction-to-networks/1.5-internet-connections.md) | [1.5.5 Lab](labs/day-01-network-representation/README.md) |
| 1.6 Reliable Networks | ⏳ 0 / 6 | [Starter Notes](modules/01-introduction-to-networks/1.6-reliable-networks.md) | — |

## Latest Log

- [2026-12-23 — Day 1: Network Representations, LAN/WAN, Internet Connections & Packet Tracer 1.5.5](daily/2026-12-23.md)
