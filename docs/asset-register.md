# Lab Asset Register — lists every item in the lab, where it is, how it is connected, and the evidence for each fact.

**Status:** Draft · **Version:** 0.1 · **Last updated:** 2026-12-04 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This register is the single list of what the lab holds. Each row is one item or one connection. Each fact carries a date and an evidence pointer, or says "unknown".

Version 0.1 covers the power distribution only. It was read at the rack on 2026-12-04, in the first part of the lab asset survey. The other items are listed in 6.6 and are added as the survey goes on.

## 3. Scope

### In scope

- Every item in the lab: rack, devices, power distribution, cabling, patch panel, spares, console cables, the T470s and the unmanaged WAN switch.
- Every data cable and every power cord, both ends.

### Out of scope

- Device configuration. Running configs live in `configs/network/`.
- How the survey was done, deviations and findings. Those live in the run record (see 8).
- The target design. This register states what is there, not what should be there.

## 4. Dependencies

None.

## 5. Deliverables

- A table of power distribution items (6.2).
- A table of power connections, outlet by outlet (6.3).
- A table of peripherals (6.4) and spares (6.5).
- A list of items not yet surveyed (6.6).

## 6. Detailed content

### 6.1 How to read this register

- **Serial numbers** show the last four characters only. Full values are held with the raw evidence, outside the repository.
- **Evidence codes:**
  - **R** — owner reading at the rack, 2026-12-04.
  - **L** — label photo, 2026-12-04, held with the raw evidence.
  - **N** — owner's handwritten power map, photographed 2026-12-04, held with the raw evidence.
- **PDU** — power distribution unit: the rack unit that takes wall power and feeds the devices.
- **Extension bar** — a strip of sockets fed from a PDU output. Device cords plug into the bars, not into the PDU.
- Outlets on the HP extension bars are counted 1 to 7 from the top.
- Device names in 6.3 are as identified by the owner. Each device's identity is confirmed when it is read (survey blocks B to D).

### 6.2 Power distribution items

| Item | Make and model | Part number | Serial | Location | Fed from | State as found | Evidence |
|---|---|---|---|---|---|---|---|
| PDU-01 | HP Modular PDU Control Unit, series EO4504. 16 A, 200–240 VAC, single phase | 228481-006 (spares 417583-001) | ending 0863 | Rack, left side, vertical, upper | Wall socket. Which socket: unknown | Input plugged in. Switch off | R, L |
| PDU-02 | Same as PDU-01 | 228481-006 (spares 417583-001) | ending 0867 | Rack, left side, vertical, lower | Wall socket. Which socket: unknown | Input plugged in. Switch off | R, L |
| PDU-01-BAR1 | HP Modular PDU Extension Bar, series HSTNR-PS03. 7 outlets, 10 A per outlet, 16 A total | 411273-002 (spares 417585-001) | None on label | Rack, left side, lower of the two PDU-01 bars | PDU-01 output 1 | 6 of 7 outlets used | R, L |
| PDU-01-BAR2 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, upper of the two PDU-01 bars | PDU-01 output 2 | 4 of 7 outlets used | R, L |
| PDU-02 bars (2) | 7-outlet strips. Make and model: unknown | Unknown | Unknown | Unknown | PDU-02 outputs 1 and 2 | No devices connected | R |
| Perel strip | Perel EBP08PDU rack strip. 8 Schuko sockets. 16 A, 230 V, 3680 W max. Sticker "PO.1336294" | Unknown | Unknown | U38, rear, facing into the rack | PDU-01-BAR2 outlet 3 | 3 sockets used | R, L |
| Wall power strip | Make and model: unknown | Unknown | Unknown | Outside the rack | Wall socket | Feeds the keyboard LED bar | R |

### 6.3 Power connections

| Source | Outlet | Device | Supply | Evidence |
|---|---|---|---|---|
| PDU-01-BAR1 | 1 | itc-uvy-esxi02 | PSU 2 | R, N |
| PDU-01-BAR1 | 2 | itc-uvy-ms01 | PSU 2 | R, N |
| PDU-01-BAR1 | 3 | itc-uvy-ms01 | PSU 1 | R, N |
| PDU-01-BAR1 | 4 | itc-uvy-esxi02 | PSU 1 | R, N |
| PDU-01-BAR1 | 5 | itc-uvy-esxi01 | PSU 1 | R, N |
| PDU-01-BAR1 | 6 | itc-uvy-dc01 | Single supply | R, N |
| PDU-01-BAR1 | 7 | Empty | — | R, N |
| PDU-01-BAR2 | 1 | itc-uvy-rtr01 (C891F) | Single supply | R, N |
| PDU-01-BAR2 | 2 | itc-uvy-oob01 (3560CG) | Single supply | R, N |
| PDU-01-BAR2 | 3 | Perel strip | — | R, N |
| PDU-01-BAR2 | 4 | Acer CB242Y screen (since about 20:45, see run record Deviation 1) | — | R |
| PDU-01-BAR2 | 5–7 | Empty | — | R, N |
| Perel strip | 1st from left | itc-uvy-core01 (3850) | PSU 1 | R |
| Perel strip | 2nd from left | itc-uvy-core01 (3850) | PSU 2 | R |
| Perel strip | 3rd from left | itc-uvy-esxi01 | PSU 2 | R |
| Wall power strip | — | Keyboard LED bar | — | R |

Perel socket order is seen with the feed cable entering at the right end. Exact socket numbers: unknown.

Cords were traced with the rack powered off. Whether each supply powers up is not checked here.

### 6.4 Peripherals

| Item | Make and model | Part number | Serial | Location | Power | Evidence |
|---|---|---|---|---|---|---|
| Screen | Acer CB242Y, version CB242Y smiprx, 24 inch. 100–240 V, 1.0 A. Made March 2023 | UM.QB2EE.007 | ending 8539 | At the rack | PDU-01-BAR2 outlet 4 | R, L |
| Keyboard LED bar | Light for the keyboard. Make and model: unknown | Unknown | Unknown | At the rack | Wall power strip | R |

### 6.5 Spares

| Item | Description | Location | Evidence |
|---|---|---|---|
| Power cable | The test cable that powered the screen until about 20:45 on 2026-12-04 | Parked. Exact place: unknown | R |

### 6.6 Not yet surveyed

- The wall sockets feeding PDU-01, PDU-02 and the wall power strip.
- The rack itself: make, model, height.
- The PDU-02 extension bars: model and position.
- The keyboard and any other peripherals.
- Every data cable, both ends and labels. A cable tag reading "PLUG" was seen near PDU-01-BAR2.
- The patch panel.
- The UPS named in the Rack Inventory Verification Run, 6.2.
- Spare disks, spare cables, console cables, the USB console hub.
- The network devices: itc-uvy-core01, itc-uvy-oob01, itc-uvy-rtr01.
- The servers: itc-uvy-dc01, itc-uvy-esxi01, itc-uvy-esxi02, itc-uvy-ms01.
- The T470s.
- The unmanaged WAN switch.

## 7. Acceptance criteria

- Every item and every cable in the lab has a row.
- Every fact has a date and an evidence pointer, or says unknown.
- No fact rests only on chat, memory or a laptop log.
- No full serial number, password, key, MAC address or public IP address appears.
- Section 6.6 is empty.

## 8. References

- **Lab Asset Survey Run 2026-12-04** (`docs/runs/2026-12-04-lab-asset-survey.md`) — method, deviations and findings behind this register.
- **Rack Inventory Verification Run** — the server survey of 2026-10-02.
- **CR-0002 Rack power cabling** — the power rework of 2026-10-06/07.
- **Documentation Standard** — type Register.