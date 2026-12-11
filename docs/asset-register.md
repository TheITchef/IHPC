# Lab Asset Register — lists every item in the lab, where it is, how it is connected, and the evidence for each fact.

**Status:** Draft · **Version:** 0.2 · **Last updated:** 2026-12-11 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This register is the single list of what the lab holds. Each row is one item or one connection. Each fact carries an evidence code and the date it was verified, or says "unknown".

Version 0.1 covered the power distribution, read on 2026-12-04. Version 0.2 adds the rack, the rack elevation, the wall sockets, the lower PDU's bars, the peripherals, the KVM switch, the patch panel and the data cables that pass through it. These were read on 2026-12-11. The items still to survey are listed in 6.11.

## 3. Scope

### In scope

- Every item in the lab: rack, devices, power distribution, cabling, patch panel, spares, console cables, the T470s and the unmanaged WAN switch.
- Every data cable and every power cord, both ends.

### Out of scope

- Device configuration. Running configs live in `configs/network/`.
- How the survey was done, deviations and findings. Those live in the run records (see 8).
- The target design. This register states what is there, not what should be there.

## 4. Dependencies

None.

## 5. Deliverables

- The rack (6.2) and the rack elevation (6.3).
- Power distribution items (6.4) and power connections (6.5).
- Peripherals (6.6) and KVM connections (6.7).
- The patch panel (6.8) and the data paths through it (6.9).
- Spares (6.10).
- Not yet surveyed (6.11).

## 6. Detailed content

### 6.1 How to read this register

- **Serial numbers** show the last four characters only. Full values are held with the raw evidence, outside the repository. Dell PPIDs follow the same rule.
- **Evidence codes** say how a fact was read:
  - **R** — owner reading at the rack.
  - **L** — label photo, held with the raw evidence.
  - **N** — owner's handwritten note, photographed, held with the raw evidence.
  - **S** — owner statement, not yet checked against the device.
- **Verified** says when the fact was last read. When a fact is read again, only the date changes.
- **U** — rack unit, 44.5 mm of rack height. Positions are read from the numbers printed on the rails.
- **PDU** — power distribution unit: the rack unit that takes wall power and feeds the devices.
- **Extension bar** — a strip of sockets fed from a PDU output. Device cords plug into the bars, not into the PDU. Each bar has 7 C13 outlets (the standard computer-style power socket, 10 A). On the bars of the upper PDU, outlets are counted 1 to 7 from the top.
- **LOM** — a network port built into the server board.
- **KVM switch** — keyboard-video-mouse switch: one keyboard, screen and mouse shared by several servers.
- **PP** — the patch panel. "Rear" is the side facing the back of the rack.
- Device names are as identified by the owner. Each device's identity is confirmed when it is read (survey blocks B to D).

### 6.2 Rack

| Item | Make and model | Part number | Serial | Height | Location | Evidence | Verified |
|---|---|---|---|---|---|---|---|
| Rack | HP 10642 G2. Label: "ASSY, RACK 10642G2", Rev C. Made 2006-09-22 | 383573-001 | ending 01D7 | 42U | Moved forward from the wall on 2026-12-11 (Lab Asset Survey Run 2026-12-11, Deviation 1) | L, R | 2026-12-11 |

The rack was bought used. Height is read from the rail numbers.

### 6.3 Rack elevation

| U | Item | Evidence | Verified |
|---|---|---|---|
| U38 | itc-uvy-rtr01 (Cisco 891F), on a shelf | N | 2026-12-11 |
| U38, rear | Perel strip, facing into the rack | R | 2026-12-04 |
| U36 | itc-uvy-oob01 (Cisco Catalyst 3560-CG PoE), on a shelf | N | 2026-12-11 |
| U34 | Patch panel (Digitus, 24 ports) | R | 2026-12-11 |
| U33 | itc-uvy-core01 (Cisco Catalyst 3850 48 PoE). Network module slot holds a blank: no uplink module | N, L | 2026-12-11 |
| U32 | Shelf, supporting itc-uvy-core01 | N | 2026-12-11 |
| U30 | Shelf. Holds a "RACK STUDS Series II DUO" box and two items with barcode labels, not yet identified | N, L | 2026-12-11 |
| U16–U17 | Retractable tray. Holds all peripherals (6.6) | N, R | 2026-12-11 |
| U14 | itc-uvy-esxi01 (Dell PowerEdge R620) | N | 2026-12-11 |
| U13 | itc-uvy-esxi02 (Dell PowerEdge R620) | N | 2026-12-11 |
| U12 | itc-uvy-ms01 (HPE ProLiant DL360 Gen9) | N | 2026-12-11 |
| U2–U11 | itc-uvy-dc01 (Dell PowerEdge T330, tower), standing on the rack floor | N | 2026-12-11 |

U units not listed are empty. Where the screen arm is mounted: unknown.

### 6.4 Power distribution items

| Item | Make and model | Part number | Serial | Location | Fed from | State as found | Evidence | Verified |
|---|---|---|---|---|---|---|---|---|
| PDU-01 (upper PDU) | HP Modular PDU Control Unit, series EO4504. 16 A, 200–240 VAC, single phase | 228481-006 (spares 417583-001) | ending 0863 | Rack, left side, vertical, upper | Upper socket of the double wall socket behind the rack. Schuko input cord | Input cord connected. Switch off (2026-12-04) | R, L | 2026-12-11 |
| PDU-02 (lower PDU) | Same as PDU-01 | 228481-006 (spares 417583-001) | ending 0867 | Rack, left side, vertical, lower | Nothing | **No input cord attached.** Switch off (2026-12-04) | R, L | 2026-12-11 |
| PDU-01-BAR1 | HP Modular PDU Extension Bar, series HSTNR-PS03. 7 outlets, 10 A per outlet, 16 A total | 411273-002 (spares 417585-001) | None on label | Rack, left side, lower of the two PDU-01 bars | PDU-01 output 1 | 6 of 7 outlets used | R, L | 2026-12-04 |
| PDU-01-BAR2 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, upper of the two PDU-01 bars | PDU-01 output 2 | 4 of 7 outlets used | R, L | 2026-12-04 |
| PDU-02-BAR1 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, lower of the two PDU-02 bars | PDU-02. Which output: unknown | All 7 outlets empty | R, L | 2026-12-11 |
| PDU-02-BAR2 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, upper of the two PDU-02 bars, at about U19 | PDU-02. Which output: unknown | All 7 outlets empty | R, L | 2026-12-11 |
| Perel strip | Perel EBP08PDU rack strip. 8 Schuko sockets. 16 A, 230 V, 3680 W max. Sticker "PO.1336294" | Unknown | Unknown | U38, rear, facing into the rack | PDU-01-BAR2 outlet 3 | 3 sockets used | R, L | 2026-12-04 |
| Double wall socket behind the rack | White, surface-mounted, two sockets one above the other, low on the wall. Fed by a surface conduit from below | — | — | Wall behind the rack | Building wiring. Which fuse: unknown | Upper: PDU-01. Lower: empty | R, L | 2026-12-11 |
| Wall power strip | Make and model: unknown | Unknown | Unknown | Outside the rack | Another wall socket near the rack. Which fuse: unknown | Unplugged from the wall | R | 2026-12-11 |

The PDU input cords were IEC 60309 (blue, industrial) plugs when the rack was bought. They were replaced with Schuko plugs before IHPC existed (S).

### 6.5 Power connections

| Source | Outlet | Device | Supply | Evidence | Verified |
|---|---|---|---|---|---|
| Double wall socket behind the rack | Upper | PDU-01 input | — | R, L | 2026-12-11 |
| Double wall socket behind the rack | Lower | Empty | — | R, L | 2026-12-11 |
| PDU-01-BAR1 | 1 | itc-uvy-esxi02 | PSU 2 | R, N | 2026-12-04 |
| PDU-01-BAR1 | 2 | itc-uvy-ms01 | PSU 2 | R, N | 2026-12-04 |
| PDU-01-BAR1 | 3 | itc-uvy-ms01 | PSU 1 | R, N | 2026-12-04 |
| PDU-01-BAR1 | 4 | itc-uvy-esxi02 | PSU 1 | R, N | 2026-12-04 |
| PDU-01-BAR1 | 5 | itc-uvy-esxi01 | PSU 1 | R, N | 2026-12-04 |
| PDU-01-BAR1 | 6 | itc-uvy-dc01 | Single supply | R, N | 2026-12-04 |
| PDU-01-BAR1 | 7 | Empty | — | R, N | 2026-12-04 |
| PDU-01-BAR2 | 1 | itc-uvy-rtr01 (C891F) | Single supply | R, N | 2026-12-04 |
| PDU-01-BAR2 | 2 | itc-uvy-oob01 (3560CG) | Single supply | R, N | 2026-12-04 |
| PDU-01-BAR2 | 3 | Perel strip | — | R, N | 2026-12-04 |
| PDU-01-BAR2 | 4 | Acer CB242Y screen (since about 20:45 on 2026-12-04, see Lab Asset Survey Run 2026-12-04, Deviation 1) | — | R | 2026-12-04 |
| PDU-01-BAR2 | 5–7 | Empty | — | R, N | 2026-12-04 |
| Perel strip | 1st from left | itc-uvy-core01 (3850) | PSU 1 | R | 2026-12-04 |
| Perel strip | 2nd from left | itc-uvy-core01 (3850) | PSU 2 | R | 2026-12-04 |
| Perel strip | 3rd from left | itc-uvy-esxi01 | PSU 2 | R | 2026-12-04 |
| Wall power strip | — | Keyboard LED bar | — | R | 2026-12-04 |

Perel socket order is seen with the feed cable entering at the right end. Exact socket numbers: unknown.

Both power supplies of itc-uvy-core01 are PWR-C1-715WAC, each with a cord connected (L, 2026-12-11).

Cords were traced with the rack powered off. Whether each supply powers up is not checked here.

### 6.6 Peripherals

All peripherals sit on the retractable tray at U16–U17.

| Item | Make and model | Part number | Serial | Connected to | Power | Evidence | Verified |
|---|---|---|---|---|---|---|---|
| Screen | Acer CB242Y, version CB242Y smiprx, 24 inch. 100–240 V, 1.0 A. Made March 2023 | UM.QB2EE.007 | ending 8539 | KVM VGA OUT | PDU-01-BAR2 outlet 4 | R, L | 2026-12-04 |
| Keyboard | Deltaco TB-53, wired. 5 V DC | Unknown | None on label | KVM, USB | From the KVM | R, L | 2026-12-11 |
| Mouse | Dell, wired. Model on the label: MS111-P (as far as legible) | 011D3V | PPID ending 01RT | KVM, USB | From the KVM | R, L | 2026-12-11 |
| KVM switch | Yinker 4 Port USB KVM Switch, VGA | Unknown | Unknown | See 6.7 | Unknown | R, L | 2026-12-11 |
| Keyboard LED bar | Light for the keyboard. Make and model: unknown | Unknown | Unknown | — | Wall power strip (unplugged) | R | 2026-12-11 |

### 6.7 KVM connections

| KVM port | Connected to | Evidence | Verified |
|---|---|---|---|
| PC1 | itc-uvy-dc01 | R | 2026-12-11 |
| PC2 | itc-uvy-ms01 | R | 2026-12-11 |
| PC3 | itc-uvy-esxi01 | R | 2026-12-11 |
| PC4 | itc-uvy-esxi02 | R | 2026-12-11 |
| VGA OUT | Screen | R | 2026-12-11 |
| USB (two ports) | Keyboard and mouse. Which plug is in which port: unknown | R | 2026-12-11 |

### 6.8 Patch panel

| Item | Make and model | Part number | Ports | Location | Evidence | Verified |
|---|---|---|---|---|---|---|
| Patch panel | Digitus, 24 ports. Cat6 pass-through keystones: RJ45 sockets on the front and the rear | None visible | 24 | U34 | R | 2026-12-11 |

### 6.9 Data paths through the patch panel

Read each row as one path: the rear cable, the patch panel port, then the front cord. Rear cables carry tags. Front cords carry no tags and were followed by eye.

"Per tag" means the far end was not checked at the device. It is checked when the device is read (survey blocks B to D). Switch port numbers are the numbers printed on the front of the switch. The interface names are confirmed in blocks B and C.

| PP port | Rear tag | Rear far end | Front cord to | Evidence | Verified |
|---|---|---|---|---|---|
| 1 | ESXI-01 LOM1 | itc-uvy-esxi01 LOM1 (per tag) | itc-uvy-core01 port 1 | N | 2026-12-11 |
| 2 | ESXI-01 LOM2 | itc-uvy-esxi01 LOM2 (per tag) | itc-uvy-core01 port 2 | N | 2026-12-11 |
| 3 | MS-01 LOM1 | itc-uvy-ms01 LOM1 (per tag) | itc-uvy-core01 port 3 | N | 2026-12-11 |
| 4 | MS-01 LOM2 | itc-uvy-ms01 LOM2 (per tag) | itc-uvy-core01 port 4 | N | 2026-12-11 |
| 5 | ESXI02-LOM2 | itc-uvy-esxi02 LOM2 (traced) | Nothing | N, R | 2026-12-11 |
| 10 | DC-01 LOM1 | itc-uvy-dc01 LOM1 (per tag) | itc-uvy-core01 port 10 | N | 2026-12-11 |
| 13 | ESXI01-IDRAC | itc-uvy-esxi01 iDRAC (per tag) | itc-uvy-oob01 port 1 | N | 2026-12-11 |
| 14 | ESXI02-LOM1 | itc-uvy-esxi02 LOM1 (traced) | itc-uvy-oob01 port 2 | N, R | 2026-12-11 |
| 15 | MS-01-iLO | itc-uvy-ms01 iLO (per tag) | itc-uvy-oob01 port 3 | N | 2026-12-11 |
| 17 | 3560 PORT 9 | itc-uvy-oob01 port 9 (per tag) | itc-uvy-core01 port 48 | N | 2026-12-11 |
| 21 | 3850 PORT 46 | itc-uvy-rtr01 port 7, green cable (traced) | itc-uvy-core01 port 46 | N, R | 2026-12-11 |
| 23 | Nothing | Nothing | itc-uvy-core01 port 23 | N, R | 2026-12-11 |
| 24 | Nothing | Nothing | itc-uvy-core01 port 24 | N, R | 2026-12-11 |
| 6–9, 11, 12, 16, 18–20, 22 | Nothing | Nothing | Nothing | N | 2026-12-11 |

Other server management ports:

- itc-uvy-esxi02 iDRAC: no cable connected (R, 2026-12-11).
- itc-uvy-dc01: iDRAC Express. No dedicated iDRAC port and no remote console. Two LAN ports (S, 2026-12-11).

### 6.10 Spares

| Item | Description | Location | Evidence | Verified |
|---|---|---|---|---|
| Power cable | The test cable that powered the screen until about 20:45 on 2026-12-04 | Parked. Exact place: unknown | R | 2026-12-04 |

### 6.11 Not yet surveyed

- The two items with barcode labels and the RACK STUDS box on the U30 shelf.
- The UPS named in the Rack Inventory Verification Run, 6.2.
- Spare disks, spare cables, console cables, the USB console hub.
- Data cables that do not pass through the patch panel, including a loose grey cable with a USB end seen on the floor in front of the rack.
- The T470s.
- The unmanaged WAN switch.
- Which fuse feeds the double wall socket behind the rack, and which feeds the other wall socket.
- Where the screen arm is mounted.
- The network devices: itc-uvy-core01, itc-uvy-oob01, itc-uvy-rtr01.
- The servers: itc-uvy-dc01, itc-uvy-esxi01, itc-uvy-esxi02, itc-uvy-ms01. Includes the far ends marked "per tag" in 6.9.

## 7. Acceptance criteria

- Every item and every cable in the lab has a row.
- Every fact has an evidence code and a verified date, or says unknown.
- No fact rests only on chat, memory or a laptop log.
- No full serial number, password, key, MAC address or public IP address appears.
- Section 6.11 is empty.

## 8. References

- **Lab Asset Survey Run 2026-12-04** (`docs/runs/2026-12-04-lab-asset-survey.md`) — Block A part 1: method, evidence rules, deviations and findings.
- **Lab Asset Survey Run 2026-12-11** (`docs/runs/2026-12-11-lab-asset-survey.md`) — Block A part 2: deviations and findings.
- **Physical Port Map** (`docs/design/physical-port-map.md`) — the design the data paths in 6.9 are checked against.
- **Rack Inventory Verification Run** — the server survey of 2026-10-02.
- **CR-0002 Rack power cabling** — the power rework of 2026-10-06/07.
- **Documentation Standard** — type Register.
