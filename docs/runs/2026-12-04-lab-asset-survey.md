# Lab Asset Survey Run 2026-12-04 — records the night survey behind the lab asset register, as found.

**Status:** Draft · **Version:** 0.1 · **Last updated:** 2026-12-04 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This record covers a read-only survey of the whole lab. Its purpose is to replace assumed facts with facts read at the rack. Results go into the Lab Asset Register. This record holds the method, the evidence rules, the deviations and the findings.

The survey runs in blocks: A physical walk-down, B switches, C router, D servers, E T470s, F close. Version 0.1 covers the first part of Block A: the power walk-down.

## 3. Scope

### In scope

- Everything in the lab, as listed on the card "Lab asset register and evidence baseline".
- In version 0.1: power distribution, power cords, the screen and the wall power strip.

### Out of scope

- Any change to a device or cable. Fixing a finding becomes its own card.

## 4. Dependencies

- **Operational Change Procedure 1.1** — a read-only survey is a record, not a change. Powering a device on or off is not a change.
- **Privileged Access Log 1.0** — every console session in blocks B and C gets a row there.

## 5. Deliverables

- **Evidence rules** — sanitising and raw storage (6.2).
- **As-found results** — written into the Lab Asset Register (6.3 points to them).
- **Deviations** (6.4), **findings** (6.5) and **open items** (6.6).
- **End state** — the condition the lab was left in (6.7).

## 6. Detailed content

### 6.1 Session and method

- **Date:** 2026-12-04, evening.
- **Session open:** 18:52. **Block A start:** 19:38. **Power walk-down end:** about 20:55.
- **Method:** Claude asks one question at a time. The owner observes and answers. Labels are photographed. Nothing is plugged, unplugged or switched.
- **Console sessions:** none in this part. No Privileged Access Log row.

### 6.2 Evidence rules

**Sanitising.** Before any output or config is committed, these values are replaced with `<REMOVED>`, keeping the line itself:

- Password hashes and secrets (`enable secret`, `username … secret`).
- SNMP communities (shared passwords used by monitoring tools).
- Keys.
- The public WAN IP address on itc-uvy-rtr01.
- Serial numbers are shortened to their last four characters.

**Raw evidence.**

- Raw evidence is everything as captured, before sanitising: console output, device exports, photos and handwritten notes.
- It is stored outside the repository, in `C:\IHPC-raw\<date>\` on the T470s, one file per device session or photo.
- Order for console output: device, then raw file, then chat. The chat copy is never the only copy.
- Raw files are never edited. Corrections go into the repository.

### 6.3 Block A, part 1 — power walk-down

**Starting state.** Every device in the rack was off. Both PDUs had their input cords plugged in and their switches off. PDU indicator lights were not observed. The screen was on, powered from a wall power strip outside the rack.

**Results.** Recorded in the Lab Asset Register, sections 6.2 to 6.5.

**Claims checked:**

| Claim | Source | As found | Result |
|---|---|---|---|
| Every supply is on the upper PDU | CR-0002, 6.5 step 4 (6.7: not verified) | Every device cord traces to PDU-01. Three of them run through the Perel strip on PDU-01-BAR2 outlet 3 | Confirmed |
| Each PDU feeds two 8-port strips | CR-0002, 6.3 | Each PDU feeds two 7-outlet bars (owner count) | **Wrong** (outlet count) |
| Both supplies are connected on every dual-supply device | Rack Inventory Verification Run, Finding 4, update 2026-10-08 | Both supply cords connected on esxi01, esxi02, ms01 and core01. Not powered, so not checked further | Cords confirmed |

**Note.** The owner's handwritten map shows the Perel feed at the left end. At the rack the owner stated it enters at the right end. The statement at the rack is used.

### 6.4 Deviations

**Deviation 1 — a power cord was moved during the read-only walk-down.**
At about 20:45 the owner removed the test cable that powered the screen from the wall power strip. He connected the screen to the original cable already in PDU-01-BAR2 outlet 4, whose screen end had been loose. The change was not planned or reviewed. The card does not allow re-plugging.

- **As found:** screen on the wall power strip by a test cable. PDU-01-BAR2 outlet 4 held a cable with a loose far end.
- **As left:** screen on PDU-01-BAR2 outlet 4. Test cable parked as a spare. Wall power strip feeds the keyboard LED bar only.
- **Not reverted.** Reverting would be a second unplanned change.
- **Risk:** low. The screen is not a lab device.
- **What changes:** no hands on cables until Block A is closed.

### 6.5 Findings

None of these is fixed in this record. Each becomes a card on the board.

**Finding 1 — a second strip is daisy-chained, and core01 has no power redundancy.**
The Perel strip (16 A rated) is fed from PDU-01-BAR2 outlet 3, rated 10 A. Both supplies of itc-uvy-core01 and supply 2 of itc-uvy-esxi01 are on it. One outlet, one cord or the Perel itself failing stops core01.
Evidence: register 6.3.

**Finding 2 — the T470s disk is not encrypted.**
BitLocker (Windows full-disk encryption) is off on the system drive. Raw evidence with password hashes is stored on it.
Evidence: owner statement after running `manage-bde -status C:`. The output was not pasted.

**Finding 3 — raw evidence has one copy only.**
The raw folder was not copied to a second medium in this session.
Evidence: owner decision, 2026-12-04.

Already known (CR-0002, 6.3) and confirmed here: every supply shares PDU-01, and PDU-02 carries no load. The single power line stated there is not checked yet.

### 6.6 Open items

The items still to survey are listed in the Lab Asset Register, 6.6.

### 6.7 End state

The rack was left as found, except Deviation 1. No device was powered on. The screen's power state after Deviation 1 was not observed.

## 7. Acceptance criteria

- Every block of the survey has a dated part in this record.
- Every deviation states as found, as left and why.
- Every finding names its evidence.
- No full serial number, password, key, MAC address or public IP address appears.

## 8. References

- **Lab Asset Register** (`docs/asset-register.md`) — the results.
- **CR-0002 Rack power cabling** — claims checked in 6.3.
- **Rack Inventory Verification Run** — Finding 4, checked in 6.3.
- **Operational Change Procedure** — record versus change.
- **Privileged Access Log** — console sessions in blocks B and C.