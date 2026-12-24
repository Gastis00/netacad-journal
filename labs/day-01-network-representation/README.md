# Day 1 — 1.5.5 Packet Tracer: Network Representation

## Files

- [`1.5.5-packet-tracer---network-representation.pka`](1.5.5-packet-tracer---network-representation.pka) — Original Cisco NetAcad 1.5.5 activity.
- [`act1.pkt`](act1.pkt) — Custom starter topology: two LANs linked across a WAN cloud using cable modems and coaxial connections.

## Lab Highlights

### Part 1 — Exploring the Original Activity (`1.5.5`)
- Identified the 4 media types used in the topology: **Copper Straight-Through**, **Wireless**, **Coaxial**, and **Serial**.
- Added **`Laptop0` (`Laptop-PT`)** to the `Central` LAN and connected it to switch **`S2` (`2960-24TT`)** with a Copper Straight-Through cable (both link lights green).
- Noted what an end device still needs to communicate: **IPv4 address**, **Subnet Mask**, **Default Gateway**, and (optionally) **DNS Server**, verified with `ipconfig` / `ping` / Simple PDU.
- Evaluated adding a simple intermediary device: **`2960-24TT` switch** works out of the box for basic Layer 2 forwarding (management IP, passwords, and VLANs are added for production/remote management).

### Part 2 — New Network Topology (`act1.pkt`)
- Built a starter topology: `PC0` — `Cable Modem0` — *(Coaxial)* — `Cloud0` — *(Coaxial)* — `Cable Modem1` — `PC1`.
- Identified the coaxial Cloud module: **`PT-CLOUD-NM-1CX`** (power off the Cloud before installing, then power back on).
- Discovered that Packet Tracer's `Cloud-PT` → **Config → Cable** only bridges **Coaxial ↔ Ethernet**, not Coaxial ↔ Coaxial directly.

### Reflection: What Else Is Needed to Make `act1.pkt` Functional?
1. **Static IPv4 addressing** (since DHCP fails without a DHCP server), e.g. `192.168.1.10/24` and `192.168.1.20/24` on the same subnet — or separate subnets (e.g. `192.168.1.0/24` and `192.168.2.0/24`) once routers are added.
2. **Routers & switches** on each LAN to support multiple hosts and route between separate networks.
3. **Proper WAN interconnect** (either bridging `Coaxial` ↔ `Ethernet` in `Cloud-PT` to a router/ISP device, or connecting two routers directly via Serial/Ethernet).
4. **Routing & network services** (static routes or a routing protocol, plus optional DHCP/DNS).

## Related Notes
- **Daily Log:** [2026-12-23 — Day 1](../../daily/2026-12-23.md)
- **Modules:**
  - [1.3 Network Representations and Topologies](../../modules/01-introduction-to-networks/1.3-network-representations-and-topologies.md)
  - [1.4 Common Types of Networks](../../modules/01-introduction-to-networks/1.4-common-types-of-networks.md)
  - [1.5 Internet Connections](../../modules/01-introduction-to-networks/1.5-internet-connections.md)
  - [1.6 Reliable Networks](../../modules/01-introduction-to-networks/1.6-reliable-networks.md) *(next — look at the redundant links in `Central`)*

---
Source copied from `Desktop/packet-tracer/` on 2026-12-23.
