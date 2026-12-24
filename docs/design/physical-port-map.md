# Physical Port Map — defines every cabled connection in the lab and where it lands.

**Status:** Approved · **Version:** 1.3 · **Last updated:** 2026-12-24 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This document records the physical network connections of the lab: which device interface connects to which patch panel port, and which switch port that patch panel port lands on. It is the authoritative record of what is physically cabled to what. A person holding this document should be able to trace any link end to end without touching the rack.

The three network devices are configured and carry the names used here. The servers are not installed yet, so their names are planned.

**Version 1.3 corrects the map against the rack.** The survey of December 2026 found differences between version 1.2 and the real cabling. The evidence for each connection, and the date it was read, is in the Lab Asset Register.

## 3. Scope

Covers physical layer connectivity only — device interfaces, patch panel mapping, switch ports, and direct runs that bypass the patch panel. Does not cover logical configuration such as VLANs, IP addressing, or routing. Does not cover interface hardware identity such as MAC addresses.

## 4. Dependencies

None. This document records observed physical state and depends on no prior document.

## 5. Deliverables

A patch panel mapping table, a port table for each network device, a record of direct runs bypassing the patch panel, and a statement of unused and reserved capacity.

## 6. Detailed content

### 6.1 Baseline

The devices had earlier operating systems and configurations. None was worth keeping, so no backup was made. For this project, every device counts as new, with no configuration. The rollback target for all Phase 1 work is factory default.

### 6.2 Patch panel mapping (24-port)

Read each row as a single physical run. The device cable plugs into the rear of the panel. A cord from the front of the panel goes to the switch port.

| PP | Device side (rear) | Switch side (front) |
|---|---|---|
| 01 | itc-uvy-esxi01 LOM1 | itc-uvy-core01 Gi1/0/1 |
| 02 | itc-uvy-esxi01 LOM2 | itc-uvy-core01 Gi1/0/2 |
| 03 | itc-uvy-ms01 LOM1 | itc-uvy-core01 Gi1/0/3 |
| 04 | itc-uvy-ms01 LOM2 | itc-uvy-core01 Gi1/0/4 |
| 05 | itc-uvy-esxi02 LOM2 | *nothing connected* |
| 06–09 | *unused* | *unused* |
| 10 | itc-uvy-dc01 LOM1 | itc-uvy-core01 Gi1/0/10 |
| 11–12 | *unused* | *unused* |
| 13 | itc-uvy-esxi01 iDRAC | itc-uvy-oob01 Gi0/1 |
| 14 | itc-uvy-esxi02 LOM1 (see 6.4) | itc-uvy-oob01 Gi0/2 |
| 15 | itc-uvy-ms01 iLO | itc-uvy-oob01 Gi0/3 |
| 16 | *unused* | *unused* |
| 17 | itc-uvy-oob01 Gi0/9 (uplink) | itc-uvy-core01 Gi1/0/48 |
| 18–20 | *unused* | *unused* |
| 21 | itc-uvy-rtr01 Gi7 | itc-uvy-core01 Gi1/0/46 |
| 22 | *unused* | *unused* |
| 23 | *spare — nothing connected* | itc-uvy-core01 Gi1/0/23 |
| 24 | *spare — nothing connected* | itc-uvy-core01 Gi1/0/24 |

Ports 23 and 24 are patched on the switch side only. They are prepared drops awaiting a device.

### 6.3 Core switch — itc-uvy-core01 (Cisco WS-C3850-48P)

The core switch carries all production traffic and is the Layer 3 boundary for the lab. All inter-VLAN routing happens here.

| Port | Connects to |
|---|---|
| Gi1/0/1 | PP01 → itc-uvy-esxi01 LOM1 |
| Gi1/0/2 | PP02 → itc-uvy-esxi01 LOM2 |
| Gi1/0/3 | PP03 → itc-uvy-ms01 LOM1 |
| Gi1/0/4 | PP04 → itc-uvy-ms01 LOM2 |
| Gi1/0/10 | PP10 → itc-uvy-dc01 LOM1 |
| Gi1/0/23 | PP23 — prepared drop, no device |
| Gi1/0/24 | PP24 — prepared drop, no device |
| Gi1/0/40 | Loose cable, no purpose (see 6.6) |
| Gi1/0/46 | PP21 → itc-uvy-rtr01 Gi7 |
| Gi1/0/48 | PP17 → itc-uvy-oob01 Gi0/9 (management uplink) |
| all other Gi1/0/x | *unused* |
| Te1/1/1–Te1/1/4 | *no uplink module fitted* |

The uplink module bay is empty. The switch has no 10G uplink capacity in its current configuration.

### 6.4 Management switch — itc-uvy-oob01 (Cisco WS-C3560CG-8PC)

The out-of-band switch is where the management segment connects. The segment itself extends to the core switch, which routes it. This switch exists so that baseboard management controllers (BMCs) — iDRAC on Dell hardware, iLO on HPE — remain reachable when the production path is unavailable. It also has the port reserved for PAW-01, the privileged access workstation.

| Port | Connects to |
|---|---|
| Gi0/1 | PP13 → itc-uvy-esxi01 iDRAC |
| Gi0/2 | PP14 → itc-uvy-esxi02 LOM1. Differs from the design, see below |
| Gi0/3 | PP15 → itc-uvy-ms01 iLO |
| Gi0/4–Gi0/7 | *unused* |
| Gi0/8 | Reserved for PAW-01, the virtual machine on the Lenovo T470s. Cable plugged in at the switch, other end loose |
| Gi0/9 | PP17 → itc-uvy-core01 Gi1/0/48 (uplink to core) |
| Gi0/10 | *unused* |

**Gi0/2 differs from the design.** The Segmentation Design places the server controllers on this switch. The itc-uvy-esxi02 iDRAC has no cable, and a normal server port (LOM1) is connected in its place. The port is held shut, so nothing is exposed. This is corrected before Gi0/2 is ever opened (board card "Correct itc-uvy-esxi02 cabling and remove the port 40 cable"). The LOM1 cable stays in patch panel port 14, and its front cord moves to a port on itc-uvy-core01. The iDRAC gets its own cable, through a free patch panel port, to Gi0/2.

**Gi0/8 is reserved for PAW-01,** the lab's only privileged access workstation. It is a virtual machine on the Lenovo T470s, and it is not hardened yet. The cable is connected to the T470s only for a session recorded in the Privileged Access Log. The network devices themselves are administered by console cable.

### 6.5 Edge router — itc-uvy-rtr01 (Cisco 891F)

The 891F has one dedicated WAN interface (Gi8) and eight switched LAN interfaces (Gi0–Gi7) sharing a single Layer 2 domain.

| Interface | Connects to |
|---|---|
| Gi0–Gi6 | *unused* |
| Gi7 | PP21 → itc-uvy-core01 Gi1/0/46 |
| Gi8 (WAN) | ISP, via the WAN switch — direct run. Not connected (see 6.6) |

The WAN switch is a D-Link DGS-1100-08V2, a managed switch (it has a settings page) that still has its factory settings. It is outside the rack, on the untrusted side of the edge router. Anything connected to it shares a Layer 2 broadcast domain with the WAN interface and is outside the lab's segmentation.

### 6.6 Direct runs (bypassing the patch panel)

| Run | Purpose | Status |
|---|---|---|
| itc-uvy-rtr01 Gi8 → WAN switch | WAN uplink | Not connected at either end. Connected only when a task needs the internet. |
| PAW-01 (T470s) → itc-uvy-oob01 Gi0/8 | Privileged access workstation, management segment | Plugged in at the switch only. Connected to the T470s only for a logged session. |
| itc-uvy-core01 Gi1/0/40 → loose end | None. Left from earlier use, with a Lenovo network adapter on the loose end | Temporary. The port is held shut. Removed under the board card named in 6.4. |

A further direct run, core01 Gi1/0/26 → itc-uvy-ms01 LOM4, existed as a troubleshooting leftover from a previous lab iteration. It has been disconnected and is not part of this map.

### 6.7 Unused and reserved capacity

| Device | Interfaces | Cabled | Free |
|---|---|---|---|
| itc-uvy-dc01 (T330) | 2 | LOM1 (patched) | 1 |
| itc-uvy-esxi01 (R620) | 8 — 4 onboard + 4 PCIe | LOM1, LOM2 | 6 |
| itc-uvy-esxi02 (R620) | 4 | LOM1 (patched to itc-uvy-oob01), LOM2 (patched to the panel only) | 2 |
| itc-uvy-ms01 (DL360) | 4 | LOM1, LOM2 | 2 |

itc-uvy-esxi02 carries four onboard interfaces only, with no PCIe card fitted. Its iDRAC is not cabled. Its role remains undecided and will be recorded in an Architectural Decision Record when Phase 3 begins.

Patch panel ports 06–09, 11, 12, 16, 18–20 and 22 are unused on both sides.

## 7. Acceptance criteria

- Every cabled link is recorded consistently wherever it appears: in the patch panel table if patched, in the direct runs table if it bypasses the panel, and in the port table of each device it terminates on.
- Every link is traceable end to end from this document alone, without access to the rack.
- Every direct run is recorded with a purpose, and every temporary run with a removal condition.
- The baseline is stated.
- Unused capacity is stated per device.

## 8. References

- Lab Asset Register — the evidence and date for each connection
- Segmentation Design — where the server controllers belong
- Privileged Access Log — where each PAW-01 connection is recorded
- Master Document — where this document sits in the repository map