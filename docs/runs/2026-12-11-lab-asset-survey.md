# Lab Asset Survey Run 2026-12-11 — records the second survey session behind the lab asset register, as found.

**Status:** Draft · **Version:** 0.2 · **Last updated:** 2026-12-18 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This record covers the second read-only survey session of the lab, on 2026-12-11. It continues Block A (physical walk-down) from the Lab Asset Survey Run 2026-12-04. Results go into the Lab Asset Register, version 0.2. This record holds the method, the claims checked, the deviations and the findings.

## 3. Scope

### In scope

- Block A, part 2: the rack, the wall sockets, the lower PDU's bars, the peripherals and the KVM switch, the patch panel and the data cables that pass through it, the rack elevation.

### Out of scope

- Any change to a device or cable. Fixing a finding becomes its own card.
- The rest of Block A: UPS, spares, console cables and USB hub, the T470s, the unmanaged WAN switch. They follow in the next session.

## 4. Dependencies

- **Operational Change Procedure 1.1** — a read-only survey is a record, not a change.
- **Lab Asset Survey Run 2026-12-04** — method, evidence rules and Block A part 1.

## 5. Deliverables

- **As-found results** — written into the Lab Asset Register v0.2 (6.2 points to them).
- **Claims checked** (6.3), **deviations** (6.4), **changes before this session** (6.5), **findings** (6.6) and **open items** (6.7).
- **End state** (6.8).

## 6. Detailed content

### 6.1 Session and method

- **Date:** 2026-12-11, afternoon.
- **Session open:** 15:28. **Block A part 2 start:** 15:44. **End:** about 18:00.
- **Method:** as in the 2026-12-04 run, 6.1 and 6.2. Claude asks one question at a time and the owner observes and answers. Labels and the rack were photographed. Three lists were written by hand at the rack (patch panel rear, patch panel front, rack elevation) and photographed.
- **Raw evidence:** `C:\IHPC-raw\2026-12-11\`. Phone photo file names carry UTC time, one hour behind local time.
- **Console sessions:** none. No Privileged Access Log row.
- **Evidence codes:** from version 0.2 the register uses codes without dates (R, L, N, S) and a "Verified" date on every row. See the register, 6.1.

### 6.2 Results

Recorded in the Lab Asset Register v0.2, sections 6.2 to 6.9.

### 6.3 Claims checked

| Claim | Source | As found 2026-12-11 | Result |
|---|---|---|---|
| PDU-02 input plugged in | Register v0.1, 6.2 (2026-12-04) | No input cord attached to PDU-02 | **Different.** Cause unknown: a change since 2026-12-04, a misread on 2026-12-04, or the rack move (Deviation 1). Not resolved |
| PDU-02 bars: 7-outlet strips, make and model unknown | Register v0.1, 6.2 | HP HSTNR-PS03, P/N 411273-002, same as the PDU-01 bars | Updated |
| PDU-01 fed from a wall socket, which socket unknown | Register v0.1, 6.2 | Upper socket of the double wall socket behind the rack | Updated |
| Patch panel: device on the front, switch on the rear | Physical Port Map 1.2, 6.2 | Devices on the rear, switches on the front | **Wrong** (orientation) |
| PP05: unused | Physical Port Map 1.2, 6.2 | Rear: itc-uvy-esxi02 LOM2. Front: nothing | **Wrong** |
| PP14: itc-uvy-esxi02 iDRAC to itc-uvy-oob01 Gi0/2 | Physical Port Map 1.2, 6.2 | Rear: itc-uvy-esxi02 **LOM1**. Front: itc-uvy-oob01 port 2. The esxi02 iDRAC has no cable | **Wrong** |
| PP18: itc-uvy-oob01 Gi0/9 to itc-uvy-core01 Gi1/0/48 | Physical Port Map 1.2, 6.2 | PP18 empty. The same path runs through **PP17** | **Wrong** (port number) |
| PP01–04, 10, 13, 15, 21, 23, 24 | Physical Port Map 1.2, 6.2 | Match, on the tags and the front cords | Confirmed (far ends at the servers: per tag) |

An early answer at 15:56 placed PDU-01's cord in the lower wall socket. A photo at 16:24 shows it in the upper socket. The photo is used.

### 6.4 Deviations

**Deviation 1 — the rack was moved during the read-only walk-down.**
Between about 15:59 and 16:11 the owner moved the rack forward from the wall to see the cabling behind it. All cords and cables were connected. The move was not planned or reviewed. The do-not-touch rule (2026-12-04) and the instruction at 15:46 ("don't move the rack") did not allow it.

- **As found:** rack in its normal place by the wall.
- **As left:** rack moved forward, in an easier place for inspection.
- **Not reverted.** Moving it back is a physical action and needs its own decision.
- **Risk:** a cord or cable may have been pulled during the move. It cannot be ruled out that the move caused the PDU-02 finding in 6.3.

**What changes:** when something cannot be seen, the answer is "unknown". The setup is not changed to get a better view.

### 6.5 Changes before this session

From owner statements on 2026-12-11. None of these is in the repository.

- The PDU input cords were replaced, from IEC 60309 (blue, industrial) plugs to Schuko plugs, a few days after the rack was bought. This was before IHPC. It is recorded in the earlier home lab project.
- The lower socket of the double wall socket behind the rack fed a floor lamp until about two weeks before this session. The lamp is not a lab device.
- The wall power strip was unplugged between 2026-12-04 and 2026-12-11. When, and by whom: not in the repository.

### 6.6 Findings

None of these is fixed in this record. Each becomes a card on the board, or joins an existing one.

**Finding 4 — the lab has one power feed, and PDU-02 has no input.**
Only PDU-01 is connected, to one socket of a double wall socket. PDU-02 has no input cord. Which fuse feeds the socket is unknown. Relates to Finding 1 (2026-12-04 run).
Evidence: register 6.4 and 6.5.

**Finding 5 — itc-uvy-esxi02 network cabling differs from the design.**
LOM2 ends at PP05 with nothing on the front. LOM1 goes to itc-uvy-oob01, the management switch, where the design has the iDRAC. The iDRAC has no cable.
Evidence: register 6.9, claims checked 6.3.

**Finding 6 — two front cords lead nowhere.**
PP23 and PP24 have front cords to itc-uvy-core01 ports 23 and 24, and nothing on the rear. The design calls them prepared drops.
Evidence: register 6.9.

**Finding 7 — cable tags follow two conventions, and front cords have no tags.**
Most rear tags name the device at the rear far end. The PP21 tag ("3850 PORT 46") names the front destination. Front cords carry no tags.
Evidence: register 6.9.

**Finding 8 — the Physical Port Map does not match the patch panel.**
Orientation, PP05, PP14 and PP18 differ (see 6.3). Belongs to the card "Phase 1 Document Corrections".

### 6.7 Open items

- The items still to survey are listed in the Lab Asset Register, 6.11.
- Where the PDU-02 input cord is, if it exists.
- Whether the rack goes back to its place by the wall (Deviation 1).
- Far ends marked "per tag" in the register, 6.9: checked when each device is read.

### 6.8 End state

The rack was left as found, except Deviation 1. No device was powered on. Nothing was plugged or unplugged.

### 6.9 Owner answers, evening of 2026-12-11

Added 2026-12-18. After the session, in the evening of 2026-12-11, the owner answered the open questions of Block A part 3 and photographed labels. Photos: `C:\IHPC-raw\2026-12-11\`. The results are in the Lab Asset Register v0.3: the U30 shelf (6.3), the spare disks SD-01 to SD-04 (6.14), the WAN switch and the backup disk (6.12). There is no UPS (6.4).

**Changes before this session**, from owner statements:

- The PDU-02 input cord was removed some months ago, possibly during the CR-0002/CR-0003 work (2026-10-06/07) (uncertain). Where the cord is: unknown. The 2026-12-04 reading "both PDUs had input cords plugged in" was most likely a misread. This closes the PDU-02 claim in 6.3: the rack move did not cause it.
- The itc-uvy-rtr01 WAN cable was unplugged at both ends. itc-uvy-rtr01 port 8 has no cable. Date unknown, possibly 2026-12-03 (uncertain). Privileged Access Log entry 3 does not record it.

**Changes during the evening:** the spare disks SD-01 to SD-04 were taken from the U30 shelf to the desk for the label photos, and put back on the U30 shelf right after.

**Finding 9 — the WAN switch is a managed switch, not unmanaged.**
It is a D-Link DGS-1100-08V2 smart managed switch with a web management interface. Its settings and password are unknown. Its factory default management address, 10.90.90.90/8, overlaps the lab's 10.x addressing. It sits in the internet path of both the lab and the home network. The repository is wrong wherever it says "unmanaged switch".
Evidence: register 6.12.

## 7. Acceptance criteria

- Every part of the session has a time.
- Every deviation states as found, as left and why.
- Every finding names its evidence.
- No full serial number, password, key, MAC address or public IP address appears.

## 8. References

- **Lab Asset Register** (`docs/asset-register.md`) — the results, version 0.2.
- **Lab Asset Survey Run 2026-12-04** (`docs/runs/2026-12-04-lab-asset-survey.md`) — Block A part 1, evidence rules, Findings 1 to 3.
- **Physical Port Map** (`docs/design/physical-port-map.md`) — claims checked in 6.3.
- **Operational Change Procedure** — record versus change.
