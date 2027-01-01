# Lab Asset Register — lists every item in the lab, where it is, how it is connected, and the evidence for each fact.

**Status:** Approved · **Version:** 1.8 · **Last updated:** 2027-01-01 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This register is the single list of what the lab holds. Each row is one item or one connection. Each fact carries an evidence code and the date it was verified, or says "unknown".

Version 0.1 covered the power distribution, read on 2026-12-04. Version 0.2 added the rack, the rack elevation, the wall sockets, the lower PDU's bars, the peripherals, the KVM switch, the patch panel and the data cables that pass through it, read on 2026-12-11. Version 0.3 adds the U30 shelf contents, the spare disks, the WAN switch and the backup disk (owner answers and label photos, 2026-12-11 evening). It also adds the server network ports, the cables outside the patch panel, the console equipment and the lower PDU's outputs, read on 2026-12-18. Version 0.4 adds the three network devices, read by console later the same day (6.15). Version 0.5 adds the servers, read by screen and KVM that evening (6.16). Version 0.6 adds the T470s (6.12) and the spare cable bags (6.14). The items left as unknown, by owner decision, are listed in 6.17. Version 0.7 adds the PAW-01 virtual machine and the Ubuntu USB stick, updates the T470s, and stops tracking the rack's position in the room (6.2), and corrects the console cable colours (6.13). Version 0.8 adds what the Phase 1 tests of 2026-12-23 showed: the itc-uvy-ms01 LOM1 path (6.9, 6.10), the rtr01 WAN cable (6.11), the PAW-01 virtual machine and the WAN switch (6.12), and the itc-uvy-ms01 hardware (6.16). Version 1.0 is the first approved version. Version 1.1 records the reset of itc-uvy-dc01 and the memory layout of itc-uvy-ms01 (6.16). Version 1.2 records the corrected cabling of itc-uvy-esxi02 (CR-0009): 6.9, 6.10, 6.11, 6.14 and 6.16. Version 1.3 records the repair of itc-uvy-ms01 and itc-uvy-esxi01 (CR-0008): 6.5, 6.10 and 6.16. Version 1.4 records the baseline of itc-uvy-esxi02 and itc-uvy-esxi01 (CR-0010): 6.7 and 6.16. Version 1.5 records the baseline of itc-uvy-ms01 (CR-0011): 6.16. Version 1.6 records that the removed memory module was sent for recycling: 6.16. Version 1.7 records the new state of the WAN switch, the last use of the WAN cable, and the numbers of the USB-C network adapter (CR-0013): 6.11, 6.12 and 6.14. Version 1.8 records the hardened laptop with its new name, the encrypted USB stick, and that the ST750 is no longer used by the lab (CR-0014): 6.12. It also corrects where the console cables are: 6.13.

## 3. Scope

### In scope

- Every item in the lab: rack, devices, power distribution, cabling, patch panel, spares, console cables, the T470s and the WAN switch.
- Every data cable and every power cord, both ends.

### Out of scope

- Device configuration. Running configs live in `configs/network/`.
- How the survey was done, deviations and findings. Those live in the run records (see 8).
- The target design. This register states what is there, not what should be there.
- The home electrical installation, including the fuses behind the wall sockets (owner decision, 2026-12-11).

## 4. Dependencies

None.

## 5. Deliverables

- The rack (6.2) and the rack elevation (6.3).
- Power distribution items (6.4) and power connections (6.5).
- Peripherals (6.6) and KVM connections (6.7).
- The patch panel (6.8) and the data paths through it (6.9).
- Server network ports (6.10) and data cables outside the patch panel (6.11).
- Items outside the rack (6.12) and console equipment (6.13).
- Spares (6.14).
- Network devices (6.15).
- Servers (6.16).
- Left as unknown (6.17).

## 6. Detailed content

### 6.1 How to read this register

- **Serial numbers** show the last four characters only. Full values are held with the raw evidence, outside the repository. Dell PPIDs follow the same rule.
- **Asset IDs** (for example SD-01) are given where two items cannot be told apart by the last four serial characters.
- **Evidence codes** say how a fact was read:
  - **R** — owner reading at the rack.
  - **L** — label photo, held with the raw evidence.
  - **N** — owner's handwritten note, photographed, held with the raw evidence.
  - **S** — owner statement, not yet checked against the device.
  - **C** — command output from the device (console, or PowerShell on the T470s), sanitised copy in `docs/runs/evidence/`.
- **Verified** says when the fact was last read. When a fact is read again, only the date changes.
- **U** — rack unit, 44.5 mm of rack height. Positions are read from the numbers printed on the rails.
- **PDU** — power distribution unit: the rack unit that takes wall power and feeds the devices.
- **Extension bar** — a strip of sockets fed from a PDU output. Device cords plug into the bars, not into the PDU. Each bar has 7 C13 outlets (the standard computer-style power socket, 10 A). On the bars of the upper PDU, outlets are counted 1 to 7 from the top.
- **LOM** — a network port built into the server board.
- **KVM switch** — keyboard-video-mouse switch: one keyboard, screen and mouse shared by several servers.
- **PP** — the patch panel. "Rear" is the side facing the back of the rack.
- Device names are as identified by the owner. Each device's identity is confirmed when it is read by console or screen.

### 6.2 Rack

| Item | Make and model | Part number | Serial | Height | Location | Evidence | Verified |
|---|---|---|---|---|---|---|---|
| Rack | HP 10642 G2. Label: "ASSY, RACK 10642G2", Rev C. Made 2006-09-22 | 383573-001 | ending 01D7 | 42U | In the owner's home. Its exact position is not tracked: moving it unpowered, with nothing unplugged, is not a change (owner decision, 2026-12-18) | L, S | 2026-12-23 |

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
| U30 | Shelf. Holds a "RACK STUDS Series II DUO" box, spare disks SD-01 to SD-04 and one spare VGA cable (6.14). Nothing else | N, L, S | 2026-12-11 |
| U16–U17 | Retractable tray. Holds all peripherals (6.6). The screen stands on the tray floor; it is not mounted to the rack | N, R | 2026-12-18 |
| U14 | itc-uvy-esxi01 (Dell PowerEdge R620) | N | 2026-12-11 |
| U13 | itc-uvy-esxi02 (Dell PowerEdge R620) | N | 2026-12-11 |
| U12 | itc-uvy-ms01 (HPE ProLiant DL360 Gen9) | N | 2026-12-11 |
| U2–U11 | itc-uvy-dc01 (Dell PowerEdge T330, tower), standing on the rack floor | N | 2026-12-11 |

U units not listed are empty.

### 6.4 Power distribution items

| Item | Make and model | Part number | Serial | Location | Fed from | State as found | Evidence | Verified |
|---|---|---|---|---|---|---|---|---|
| PDU-01 (upper PDU) | HP Modular PDU Control Unit, series EO4504. 16 A, 200–240 VAC, single phase | 228481-006 (spares 417583-001) | ending 0863 | Rack, left side, vertical, upper | Upper socket of the double wall socket behind the rack. Schuko input cord | Input cord connected. Switch off (2026-12-04) | R, L | 2026-12-11 |
| PDU-02 (lower PDU) | Same as PDU-01 | 228481-006 (spares 417583-001) | ending 0867 | Rack, left side, vertical, lower | Nothing | **No input cord attached.** Switch off (2026-12-04). The cord was removed some months ago, possibly during the CR-0002/CR-0003 work (2026-10-06/07) (S, uncertain). Where the cord is: unknown | R, L, S | 2026-12-18 |
| PDU-01-BAR1 | HP Modular PDU Extension Bar, series HSTNR-PS03. 7 outlets, 10 A per outlet, 16 A total | 411273-002 (spares 417585-001) | None on label | Rack, left side, lower of the two PDU-01 bars | PDU-01 output 1 | 6 of 7 outlets used | R, L | 2026-12-04 |
| PDU-01-BAR2 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, upper of the two PDU-01 bars | PDU-01 output 2 | 4 of 7 outlets used | R, L | 2026-12-04 |
| PDU-02-BAR1 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, lower of the two PDU-02 bars | PDU-02, right output seen from the rear of the PDU. Output number: not read | All 7 outlets empty | R, L | 2026-12-18 |
| PDU-02-BAR2 | Same as PDU-01-BAR1 | 411273-002 (spares 417585-001) | None on label | Rack, left side, upper of the two PDU-02 bars, at about U19 | PDU-02, left output seen from the rear of the PDU. Output number: not read | All 7 outlets empty | R, L | 2026-12-18 |
| Perel strip | Perel EBP08PDU rack strip. 8 Schuko sockets, no socket numbers printed. 16 A, 230 V, 3680 W max. Sticker "PO.1336294" | Unknown | Unknown | U38, rear, facing into the rack | PDU-01-BAR2 outlet 3 | 3 sockets used | R, L | 2026-12-18 |
| Double wall socket behind the rack | White, surface-mounted, two sockets one above the other, low on the wall. Fed by a surface conduit from below | — | — | Wall behind the rack | Building wiring (out of scope, see 3) | Upper: PDU-01. Lower: empty | R, L | 2026-12-11 |
| Wall power strip | Make and model: unknown | Unknown | Unknown | Outside the rack | Another wall socket near the rack (out of scope, see 3) | Unplugged from the wall | R | 2026-12-11 |

The PDU input cords were IEC 60309 (blue, industrial) plugs when the rack was bought. They were replaced with Schuko plugs before IHPC existed (S).

There is no UPS in the lab, and none is planned (S, 2026-12-11). The UPS named in the Rack Inventory Verification Run, 6.2, is stale.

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

Perel sockets carry no numbers (R, 2026-12-18). Their order is seen with the feed cable entering at the right end.

Both power supplies of itc-uvy-core01 are PWR-C1-715WAC, each with a cord connected (L, 2026-12-11).

Cords were traced with the rack powered off. Whether each server supply powers up: see 6.16. On 2026-12-18, after the rack move, no cord was taut or partly out of its socket (R, look only).

Position of the supplies, seen from the back of the server (2026-12-25, CR-0008):

- itc-uvy-esxi01: PSU 1 is on the left, PSU 2 on the right. The numbers are stamped in the cover (R, L).
- itc-uvy-ms01: PSU 2 is on the left, PSU 1 on the right. There is no number on the server. This follows the order in the HPE user guide. The two itc-uvy-ms01 rows above are from 2026-12-04. Whether they used the same numbering: not checked.

### 6.6 Peripherals

All peripherals sit on the retractable tray at U16–U17.

| Item | Make and model | Part number | Serial | Connected to | Power | Evidence | Verified |
|---|---|---|---|---|---|---|---|
| Screen | Acer CB242Y, version CB242Y smiprx, 24 inch. 100–240 V, 1.0 A. Made March 2023. Stands on the tray floor. Stayed dark when PDU-01 was switched on on 2026-12-18: its power cord was not in the screen (Lab Asset Survey Run 2026-12-18, Finding 17). Cord put back the same evening (Planned change 1) | UM.QB2EE.007 | ending 8539 | KVM VGA OUT | PDU-01-BAR2 outlet 4, cord labelled "Screen" | R, L | 2026-12-18 |
| Keyboard | Deltaco TB-53, wired. 5 V DC | Unknown | None on label | KVM, USB | From the KVM | R, L | 2026-12-11 |
| Mouse | Dell, wired. Model on the label: MS111-P (as far as legible) | 011D3V | PPID ending 01RT | KVM, USB | From the KVM | R, L | 2026-12-11 |
| KVM switch | Yinker 4 Port USB KVM Switch, VGA | Unknown | Unknown | See 6.7 | No adapter. Powered over USB from the connected servers | R, L, S | 2026-12-18 |
| Keyboard LED bar | Light for the keyboard. Make and model: unknown | Unknown | Unknown | — | Wall power strip (unplugged) | R | 2026-12-11 |

### 6.7 KVM connections

| KVM port | Connected to | Evidence | Verified |
|---|---|---|---|
| PC1 | itc-uvy-dc01 | R | 2026-12-11 |
| PC2 | itc-uvy-ms01 | R | 2026-12-11 |
| PC3 | itc-uvy-esxi01 | R | 2026-12-11 |
| PC4 | itc-uvy-esxi02 | R | 2026-12-11 |
| VGA OUT | Screen | R | 2026-12-11 |
| USB (two ports) | Keyboard and mouse. Which plug is in which port: unknown. The two plugs were swapped on 2026-12-26 (CR-0010) | R, S | 2026-12-26 |

### 6.8 Patch panel

| Item | Make and model | Part number | Ports | Location | Evidence | Verified |
|---|---|---|---|---|---|---|
| Patch panel | Digitus, 24 ports. Cat6 pass-through keystones: RJ45 sockets on the front and the rear | None visible | 24 | U34 | R | 2026-12-11 |

### 6.9 Data paths through the patch panel

Read each row as one path: the rear cable, the patch panel port, then the front cord. Rear cables carry tags. Front cords carry no tags and were followed by eye.

"Per tag" means the far end was not followed to the device. Rear cables run through hooks and are held with velcro, so they cannot be followed by eye (R, 2026-12-18). Each "per tag" end is confirmed by link state when the device is powered and read. Switch port numbers are the numbers printed on the front of the switch. The interface names are confirmed when the switches are read.

| PP port | Rear tag | Rear far end | Front cord to | Evidence | Verified |
|---|---|---|---|---|---|
| 1 | ESXI-01 LOM1 | itc-uvy-esxi01 LOM1 (per tag) | itc-uvy-core01 port 1 | N | 2026-12-11 |
| 2 | ESXI-01 LOM2 | itc-uvy-esxi01 LOM2 (per tag) | itc-uvy-core01 port 2 | N | 2026-12-11 |
| 3 | MS-01 LOM1 | itc-uvy-ms01 LOM1 (confirmed by link state) | itc-uvy-core01 Gi1/0/3 (confirmed by link state) | N, C | 2026-12-23 |
| 4 | MS-01 LOM2 | itc-uvy-ms01 LOM2 (per tag) | itc-uvy-core01 port 4 | N | 2026-12-11 |
| 5 | ESXI02-LOM2 | itc-uvy-esxi02 LOM2 (traced) | Nothing | N, R | 2026-12-11 |
| 10 | DC-01 LOM1 | itc-uvy-dc01 LOM1 (per tag) | itc-uvy-core01 port 10 | N | 2026-12-11 |
| 13 | ESXI01-IDRAC | itc-uvy-esxi01 iDRAC (per tag) | itc-uvy-oob01 port 1 | N | 2026-12-11 |
| 14 | ESXI02-LOM1 | itc-uvy-esxi02 LOM1 (traced 2026-12-11) | itc-uvy-core01 port 34 (traced) | N, R | 2026-12-25 |
| 15 | MS-01-iLO | itc-uvy-ms01 iLO (per tag) | itc-uvy-oob01 port 3 | N | 2026-12-11 |
| 16 | ESXI02-IDRAC | itc-uvy-esxi02 iDRAC (traced) | itc-uvy-oob01 port 2 (traced) | R | 2026-12-25 |
| 17 | 3560 PORT 9 | itc-uvy-oob01 Gi0/9 (confirmed by CDP, 6.15) | itc-uvy-core01 Gi1/0/48 (confirmed by CDP) | N, C | 2026-12-18 |
| 21 | 3850 PORT 46 | itc-uvy-rtr01 port 7, green cable (traced) | itc-uvy-core01 port 46 | N, R | 2026-12-11 |
| 23 | Nothing | Nothing | itc-uvy-core01 port 23 | N, R | 2026-12-11 |
| 24 | Nothing | Nothing | itc-uvy-core01 port 24 | N, R | 2026-12-11 |
| 6–9, 11, 12, 18–20, 22 | Nothing | Nothing | Nothing | N | 2026-12-11 |

### 6.10 Server network ports

Read at the back of each server, look only. The far end is the patch panel port from 6.9.

| Server | Port | Cable | Far end | Evidence | Verified |
|---|---|---|---|---|---|
| itc-uvy-esxi01 | LOM1 | Yes | PP01 (per tag) | R | 2026-12-18 |
| itc-uvy-esxi01 | LOM2 | Yes | PP02 (per tag) | R | 2026-12-18 |
| itc-uvy-esxi01 | LOM3, LOM4 | No | — | R | 2026-12-18 |
| itc-uvy-esxi01 | Add-in network card, ports 1–4 | No | — | R | 2026-12-18 |
| itc-uvy-esxi01 | iDRAC | Yes | PP13 (per tag) | R | 2026-12-18 |
| itc-uvy-esxi02 | LOM1 | Yes | PP14 (traced) | R | 2026-12-18 |
| itc-uvy-esxi02 | LOM2 | Yes | PP05 (traced) | R | 2026-12-18 |
| itc-uvy-esxi02 | LOM3, LOM4 | No | — | R | 2026-12-18 |
| itc-uvy-esxi02 | iDRAC | Yes, 2 m | PP16 (traced) | R, S | 2026-12-25 |
| itc-uvy-ms01 | LOM1 | Yes | PP03 (confirmed by link state) | R, C | 2026-12-23 |
| itc-uvy-ms01 | LOM2 | Yes | PP04 (per tag) | R | 2026-12-18 |
| itc-uvy-ms01 | LOM3, LOM4 | No | — | R | 2026-12-18 |
| itc-uvy-ms01 | iLO | Yes | PP15 (per tag) | R | 2026-12-18 |
| itc-uvy-dc01 | LAN port 1 | Yes | PP10 (per tag) | R | 2026-12-18 |
| itc-uvy-dc01 | LAN port 2 | No | — | R | 2026-12-18 |

- itc-uvy-ms01 has no add-in network card; embedded ports only (R, 2026-12-18).
- itc-uvy-dc01: iDRAC Express. No dedicated iDRAC port and no remote console (S, 2026-12-11).
- Count check: the servers hold 10 network cables, and the patch panel rear holds 10 server tags. No server cable bypasses the patch panel, by count (R, 2026-12-18, plus the cable added on 2026-12-25).
- **Tags at the server end:** all seven cables of itc-uvy-esxi01 and all seven of itc-uvy-ms01 (two power, two LOM, iDRAC or iLO, VGA, USB) carry a tag with server and port, for example ESXI01-LOM1 (R, L, 2026-12-25, CR-0008). The itc-uvy-esxi02 iDRAC cable is tagged at both ends (S, 2026-12-25). The other cables of itc-uvy-esxi02 and itc-uvy-dc01 have no tag at the server end (R, 2026-12-18).
- itc-uvy-ms01 network ports, seen from the back, from left to right: iLO, LOM1, LOM2, LOM3, LOM4 (order in the HPE user guide, and the ports in use, 2026-12-25).
- The "per tag" ends were not traced by hand (hooks and velcro), and the switch ports facing the servers are shut down by configuration (6.15). itc-uvy-ms01 LOM1 was confirmed on 2026-12-23, when its switch port was opened (Phase 1 Validation Run 2026-12-23, 6.4). Each of the others is confirmed when its switch port is first opened.
- Power-on behaviour: see 6.16.

### 6.11 Data cables outside the patch panel

| Cable | End A | End B | Tag | Evidence | Verified |
|---|---|---|---|---|---|
| oob01 port 8 cable | itc-uvy-oob01 port 8, plugged in | Loose in the rack. The PAW-01 connection point | Not read | R | 2026-12-18 |
| rtr01 WAN cable (white, Cat6) | Not connected. itc-uvy-rtr01 port 8 has no cable | Not connected | "WAN" | S | 2026-12-26 |

The rtr01 WAN cable lies on the owner's computer desk (S, 2026-12-26). It is connected only when a task needs it, to port 3 of the WAN switch. It was last connected on 2026-12-26 from 22:17 to 22:35, for the test of the router's firewall rule (CR-0013).

### 6.12 Items outside the rack

| Item | Make and model | Part number | Serial | Location | Connections | Evidence | Verified |
|---|---|---|---|---|---|---|---|
| WAN switch | D-Link DGS-1100-08V2, smart managed switch, 8 ports. H/W A1, F/W 1.00.015 (1.00.003 on the label). Own 5 V DC 1 A adapter | EGS110008V2E.A1E | ending 2914 | Owner's computer desk | Port 1: WAN from the provider. Port 2: home router. Port 3: empty, for the rtr01 WAN cable. Ports 4–7: empty, turned off. Port 8: empty, used to reach the settings page. Which wall socket its adapter uses: unknown | L, S | 2026-12-26 |
| ST750 | Seagate FreeAgent GoFlex, 750 GB, USB external hard disk. **Not used by the lab** since 2027-01-01 (CR-0014): it holds the only copy of private files. It is never formatted, encrypted or used for lab backups | 9ZF2NA-500 | ending 1P4G | Owner's computer desk | None | C, L, S | 2027-01-01 |
| USB hub | Deltaco, 4 ports, USB 2.0. Model: not read | Unknown | Unknown | Owner's computer desk. Connected only for console sessions | None | S | 2026-12-18 |
| itc-uvy-ws01 (T470s) | Lenovo ThinkPad T470s. Intel Core i5-6300U, 2 cores. 12 GB memory (4 + 8). Samsung MZVLW256HEHP disk, 256 GB, encrypted. TPM 2.0 (STMicroelectronics, 71.12). BIOS N1WET76W (1.55). Windows 11 Pro 26H2, build 26300.10253 (read 2026-12-18). Docker Desktop with WSL 2, for a course. Computer name itc-uvy-ws01 since 2027-01-01, before that T470S | 20JTS0NT09 (machine type and model) | ending BZH4 | Owner's computer desk | Wi-Fi (Intel AC 8260): home network or phone hotspot. Ethernet port (Intel I219-LM): no cable. Reserved for the PAW-01 VM; Windows has no address on it. Console cable 2 on COM3 for console sessions (6.13) | C, S | 2027-01-01 |
| PAW-01 | Virtual machine (VM) on the T470s, Hyper-V. Generation 2, 2 processors, 4 GB memory, 40 GB virtual disk. Ubuntu Desktop 26.04.1 LTS. Computer name paw-01. Test stand-in for the validation re-run, not a hardened workstation | — | — | On the T470s. Off unless a task needs it | Virtual switch vSwitch-VLAN10, tied to the T470s Ethernet port. Address set to 10.10.0.10/24, gateway 10.10.0.1, no DNS. Tested with a cable on itc-uvy-oob01 Gi0/8 on 2026-12-23 and 2026-12-24 (CR-0005, CR-0006) | C | 2026-12-24 |
| Ubuntu USB stick | SanDisk, 28.7 GB. Holds Ubuntu Desktop 26.04.1 LTS live, for itc-uvy-ms01 | Not read | Not read | Owner's computer desk | None | S | 2026-12-23 |
| Evidence USB stick | 7.6 GB, make not read. Encrypted with BitLocker To Go. Holds the second copy of the raw evidence (`C:\IHPC-raw`, 47 files) | Not read | Not read | Not published: it holds sensitive data | None | C, S | 2027-01-01 |

The WAN switch has a web management interface (Lab Asset Survey Run 2026-12-11, Finding 9). It was at factory default until 2026-12-26. Since then (CR-0013) it has new firmware and a new password, and D-Link Discovery Protocol and ports 4 to 7 are off. SNMP (remote monitoring) was already off. Its address is static, 10.90.90.90. The page is reached from port 8, with the switch isolated.

The security state of itc-uvy-ws01 (encryption, accounts, network) is in CR-0014. Command output: `docs/runs/evidence/2027-01-01/`. The state before that is in Lab Asset Survey Run 2026-12-18, Finding 19.

The build of PAW-01 is in `docs/runs/evidence/2026-12-22/t470s-paw-01-build.txt`.

### 6.13 Console equipment

| Item | Make and model | Location | State as found | Evidence | Verified |
|---|---|---|---|---|---|
| Console cable, USB to mini-USB (light blue) | Not read | Owner's computer desk | Both ends free. Until at least 2026-12-18 it was in itc-uvy-oob01's mini-USB console port. Date unplugged: not recorded | R | 2027-01-01 |
| Console cable, USB to RJ45 (black) | Not read | In the rack | Both ends free | R | 2027-01-01 |

- Cable colours corrected in version 0.7: earlier versions gave light blue for the USB-to-RJ45 cable (S, 2026-12-22, CR-0004).
- itc-uvy-oob01 has two console ports: mini-USB and RJ45 (S, 2026-12-18).
- No console cable is attached to any device (R, 2027-01-01).
- The Privileged Access Log calls the mini-USB cable "cable 1". "Cable 2" is the cable used for the RJ45 console sessions in its entries 3 and 4: the USB-to-RJ45 cable.
- Cable 2 worked on the RJ45 console port of all three network devices, directly in the T470s, as COM3 at 9600 baud (C, 2026-12-18). Cable 1 is untested.

### 6.14 Spares

| Item | Description | Part number | Serial | Location | Evidence | Verified |
|---|---|---|---|---|---|---|
| SD-01 | Dell AL13SEB300 (Toshiba), 300 GB SAS 6 Gb/s, 10K, 2.5 inch. DP/N 0MTV7G. F/W DE08. Made 2013-10-12 | HDEBC03DAA51 | ending FRD6 | U30 shelf | L | 2026-12-11 |
| SD-02 | Dell MBF2300RC (Toshiba), 300 GB SAS 6 Gb/s, 10K, 2.5 inch. DP/N 0740Y7. F/W DA06. Made 2011-06-27 | CA07173-B20300DE | ending 92G0 | U30 shelf | L | 2026-12-11 |
| SD-03 | Same as SD-01. Full serial differs from SD-01 | HDEBC03DAA51 | ending FRD6 | U30 shelf | L | 2026-12-11 |
| SD-04 | Kingston A400, 480 GB SATA SSD, 2.5 inch. Removed from itc-uvy-dc01 under CR-0001 | SA400S37/480G | ending 0A01 (as far as legible) | U30 shelf | L, S | 2026-12-11 |
| VGA cable | One spare VGA cable | — | — | U30 shelf | S | 2026-12-11 |
| RACK STUDS box | "RACK STUDS Series II DUO" box | — | — | U30 shelf | L, S | 2026-12-11 |
| Power cable | Schuko cord taken out of the screen on 2026-12-18 (Lab Asset Survey Run 2026-12-18, Planned change 1). Probably the test cable that powered the screen until about 20:45 on 2026-12-04 | — | — | In a spare cable bag | R, S | 2026-12-18 |
| Network adapter | Lenovo RJ45-to-USB-C. It was on the loose end of the cable in itc-uvy-core01 port 40, removed on 2026-12-25 (CR-0009). Used on 2026-12-26 to reach the WAN switch (CR-0013) | FRU 03X7456 | ending 5CRS | In a spare cable bag, with network cables | L, S | 2026-12-26 |
| Spare cable bags | Bags of spare network cables, power cables and similar. Consumables: contents are not itemised (owner decision, 2026-12-18). Hold the Schuko cord (Power cable row) | — | — | A closet in the owner's home, outside the lab | S | 2026-12-18 |

### 6.15 Network devices

Read by console on 2026-12-18, read-only. Running configs: `configs/network/`. Command output: `docs/runs/evidence/2026-12-18/`.

| Device | Model (PID, VID) | Serial | Software | Licence | Power supplies | Console ports | Evidence | Verified |
|---|---|---|---|---|---|---|---|---|
| itc-uvy-core01 | WS-C3850-48P-E, V07, revision AC0 | ending X0P1 | IOS XE 16.12.14, bundle mode | ipservicesk9, evaluation (unregistered) | 2 × PWR-C1-715WAC, serials ending 0Q1V and G10Y | RJ45 (used) | C | 2026-12-18 |
| itc-uvy-oob01 | WS-C3560CG-8PC-S, V03, revision E0 | ending Y6HW | IOS 12.2(55)EX2 | ipbase, permanent | 1 internal | RJ45 (used) and mini-USB | C | 2026-12-18 |
| itc-uvy-rtr01 | C891F-K9, V03, revision 1.0 | ending E0EW (board ending 4RWB) | IOS 15.4(3)M3 | advipservices, permanent | 1 external adapter | RJ45 (used) | C | 2026-12-18 |

Links found up on 2026-12-18:

| Link | State | How confirmed | Evidence |
|---|---|---|---|
| itc-uvy-core01 Gi1/0/48 ↔ itc-uvy-oob01 Gi0/9 (through PP17) | Up, 1000 full, trunk | CDP on oob01 names core01 Gi1/0/48 | C |
| itc-uvy-core01 Gi1/0/46 ↔ itc-uvy-rtr01 Gi7 (through PP21) | Up, 1000 full, VLAN 30 | Both ends up. CDP is off on rtr01, so the device does not name its neighbour | C |
| itc-uvy-rtr01 Gi8 (WAN) | Down | No cable (6.11) | C |

All other switch ports are shut down by configuration.

### 6.16 Servers

Hardware (CPU, memory, disk controllers, disks, BIOS and BMC firmware, operating system) is in the Rack Inventory Verification Run, 6.2, read on 2026-10-02. The owner states it is unchanged (S, 2026-12-11), except itc-uvy-ms01, see the note below the table. Network ports: 6.10. Power cords: 6.5.

Read on 2026-12-18 by screen and KVM, look only. Nothing was saved. Lab Asset Survey Run 2026-12-18, Session 2. The itc-uvy-dc01 row was read again on 2026-12-25, after its reset (CR-0007). The itc-uvy-esxi01 and itc-uvy-esxi02 rows were read again on 2026-12-26, after their reset (CR-0010), except the power supplies. The itc-uvy-ms01 row was read again on 2026-12-26, after its reset (CR-0011), except the power supplies.

| Server | Power-recovery setting | Power supplies | BMC network | Evidence | Verified |
|---|---|---|---|---|---|
| itc-uvy-dc01 | Last (AC Power Recovery), read before the BIOS reset of 2026-12-25 and not read again | One supply, slot 2 empty (2026-10-02) | iDRAC8 Express, shares LOM1. **NIC disabled.** Factory defaults since 2026-12-25 (CR-0007): IPv4 static 192.168.0.120/24, gateway 192.168.0.1, DHCP off, no VLAN. Name `idrac-` and the service tag, ending MYQ2. DNS registration off. New password for `root` | R | 2026-12-25 |
| itc-uvy-esxi01 | Last (AC Power Recovery) | Two. Both lights green with PDU-01 on (2026-12-18) | iDRAC7 Enterprise, dedicated port. **NIC disabled** since 2026-12-26 (CR-0010). New password for `root`. Name `idrac-` and the service tag, ending L5Y1. Leftover from before IHPC, without effect while the NIC is disabled: DHCP on, unused static fields 10.0.10.3/24, gateway 10.0.10.1. IPv6, IPMI over LAN and VLAN off. DNS registration off | R | 2026-12-26 |
| itc-uvy-esxi02 | Last (AC Power Recovery) | Two. Both lights green with PDU-01 on (2026-12-18) | iDRAC7 Enterprise, dedicated port, cabled since 2026-12-25 (6.10). **NIC disabled** since 2026-12-26 (CR-0010). New password for `root`. Name `itc-uvy-esxi02-idrac`. Leftover from before IHPC, without effect while the NIC is disabled: DHCP on, unused static fields 10.0.10.4/24, gateway 10.0.10.1, auto config domain name on. IPv6, IPMI over LAN and VLAN off. DNS registration off | R, S | 2026-12-26 |
| itc-uvy-ms01 | Restore Last Power State (Automatic Power-On) | Two. Both lights green with PDU-01 on (2026-12-18) | iLO 4 Advanced, dedicated port. **Network adapter OFF** since 2026-12-26 (CR-0011). One user, `Administrator`, with a new password. Name set to `itc-uvy-ms01-ilo`, not verified: the page hides it while the adapter is OFF. The old name was `itc-uvy-ms-01` | R, S | 2026-12-26 |

- **Last** means the server returns to the state it was in when power was cut: on if it was running, off if it was off.
- **itc-uvy-ms01 was repaired on 2026-12-25 (CR-0008).** It has a new system battery, and the failed module in Processor 1, slot 12 is removed. It kept its clock and settings through about 6 minutes without power. The faults before the repair are in Phase 1 Validation Run 2026-12-23, Findings 1 and 3, and Phase 1 Internet Tests Run 2026-12-23, Finding 1.
- itc-uvy-ms01 showed error 312 once, at the first start after the repair: no contact with the Smart Storage Battery, the battery pack of the disk controller. It did not return at the two starts after that, nor at the three starts of 2026-12-26. Cause: unknown (R, S, 2026-12-26).
- itc-uvy-ms01 BIOS: manufacturing defaults since 2026-12-26 (CR-0011). Boot Mode is UEFI. The clock is set to Swedish time, with Time Format on Local Time. Secure Boot was disabled before the reset and was not read again. **The server has no TPM** (R, 2026-12-26).
- The permissions of the iLO user `Administrator` on itc-uvy-ms01, and its new password: not checked. Both are checked, and the iLO name is read, before itc-uvy-oob01 Gi0/3 is opened (CR-0011).
- itc-uvy-esxi01 has a new system battery since 2026-12-25 (CR-0008). No battery warning. The clock is set to Swedish time. The label on its front says `itc-uvy-esxi-01`. The name of the server is itc-uvy-esxi01 (R, L).
- itc-uvy-esxi01 and itc-uvy-esxi02 BIOS: factory defaults since 2026-12-26 (CR-0010). Boot Mode is BIOS on both. It was UEFI on itc-uvy-esxi02 before the reset. Both clocks are set to Swedish time (R, S).
- iDRAC user accounts other than `root` on itc-uvy-esxi01 and itc-uvy-esxi02: not read. The setup screen shows one user only. The list is read before itc-uvy-oob01 Gi0/1 or Gi0/2 is opened (CR-0010).
- When PDU-01 was switched on at 23:42 on 2026-12-25, no server started by itself (S). At 01:40 on 2026-12-26, itc-uvy-esxi01 and itc-uvy-esxi02 did (S). Both had been switched off before the power was cut at 01:10, and both are set to Last. Cause: unknown.
- itc-uvy-esxi02 has an old label "PI-ESXI-50" on its back. It is not the name of this server (R, 2026-12-25).
- itc-uvy-dc01 BIOS: factory defaults since 2026-12-25 (CR-0007). Boot Mode is BIOS. The clock is set to Swedish time.
- itc-uvy-ms01 memory: **224 GB**, seven 32 GB modules, HP 752372-081, LRDIMM, 2133 MHz. Processor 1: slots 1, 4 and 9. Processor 2: slots 1, 4, 9 and 12. All other slots are empty. No memory error at start (R, L, 2026-12-25). The removed module was sent for recycling (S, 2026-12-26).
- itc-uvy-ms01 disk, read in Smart Storage Administrator: model string "ATA Samsung SSD 870", 1 TB SATA SSD, Port 1I : Box 1 : Bay 2. Status OK. Firmware SVT03B6Q. Serial ending 014K. The screen does not say EVO or QVO; the firmware prefix SVT points to the 870 EVO (R, 2026-12-18).
- When PDU-01 was switched on at 18:43 on 2026-12-18, most servers started by themselves. Which ones: not noted (S, uncertain). They had been switched off with a long press before PDU-01 was last switched off (17:42 and 17:44).

### 6.17 Left as unknown

These were not surveyed, by owner decision on 2026-12-18: low value, and no effect on Phase 1. Each is marked unknown in its own row.

- Where the PDU-02 input cord is, and the PDU-02 output numbers (6.4). PDU-02 is not in use.
- Which wall socket powers the WAN switch (6.12).
- The makes of the two console cables (6.13).

## 7. Acceptance criteria

- Every item and every cable in the lab has a row.
- Every fact has an evidence code and a verified date, or says unknown.
- No fact rests only on chat, memory or a laptop log.
- No full serial number, password, key, MAC address or public IP address appears.
- Every item has been surveyed or is listed in 6.17 as unknown with a reason.

## 8. References

- **Lab Asset Survey Run 2026-12-04** (`docs/runs/2026-12-04-lab-asset-survey.md`) — Block A part 1: method, evidence rules, deviations and findings.
- **Lab Asset Survey Run 2026-12-11** (`docs/runs/2026-12-11-lab-asset-survey.md`) — Block A part 2, and the owner answers of that evening: deviations and findings.
- **Lab Asset Survey Run 2026-12-18** (`docs/runs/2026-12-18-lab-asset-survey.md`) — the look-only check of the rack and the network device reads.
- **Running configs** (`configs/network/`) and **console evidence** (`docs/runs/evidence/2026-12-18/`) — sanitised.
- **PAW-01 build evidence** (`docs/runs/evidence/2026-12-22/t470s-paw-01-build.txt`) — the VM, its settings and what is not proven yet.
- **Phase 1 Validation Run 2026-12-23** (`docs/runs/2026-12-23-phase1-validation-run.md`) and **Phase 1 Internet Tests Run 2026-12-23** (`docs/runs/2026-12-23-phase1-internet-tests-run.md`) — the itc-uvy-ms01 cable path and hardware faults, and the PAW-01 tests.
- **Physical Port Map** (`docs/design/physical-port-map.md`) — the design the data paths in 6.9 are checked against.
- **Privileged Access Log** (`docs/runs/privileged-access-log.md`) — console cable names, 6.13.
- **Rack Inventory Verification Run** — the server survey of 2026-10-02.
- **CR-0002 Rack power cabling** — the power rework of 2026-10-06/07.
- **CR-0007 dc01 baseline** (`docs/changes/CR-0007-dc01-baseline.md`) — the reset of itc-uvy-dc01, and the memory layout and error codes of itc-uvy-ms01.
- **CR-0008 ms01 and esxi01 repair** (`docs/changes/CR-0008-ms01-esxi01-repair.md`) — the new batteries, the removed memory module and the cable tags.
- **CR-0009 esxi02 cabling** (`docs/changes/CR-0009-esxi02-cabling.md`) — the two corrected data paths and the removed cable.
- **CR-0010 esxi02 and esxi01 baseline** (`docs/changes/CR-0010-esxi-hosts-baseline.md`) — the BIOS reset and the iDRAC settings of both servers.
- **CR-0011 ms01 baseline** (`docs/changes/CR-0011-ms01-baseline.md`) — the BIOS reset and the iLO settings of itc-uvy-ms01.
- **Documentation Standard** — type Register.
