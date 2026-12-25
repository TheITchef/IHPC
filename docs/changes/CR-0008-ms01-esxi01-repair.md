# CR-0008 ms01 and esxi01 repair — plans and records two new system batteries and the removal of a failed memory module.

**Status:** Approved · **Version:** 1.0 · **Last updated:** 2026-12-25 · **Owner:** Ioannis Mintzivyris

## 2. Overview

itc-uvy-ms01 loses its clock and settings when the power is off, and one memory module has failed. itc-uvy-esxi01 shows a low battery warning.

This change replaces the system battery (a coin cell on the main board that keeps the clock and settings) in both servers. It also removes the failed module from itc-uvy-ms01.

## 3. Scope

### In scope

- itc-uvy-esxi01: new system battery.
- itc-uvy-ms01: new system battery, and the failed memory module (Processor 1, DIMM 12) removed.

### Out of scope

- A replacement memory module. The server has enough memory without it.
- BIOS, iDRAC and iLO settings. They follow in CR-0010 and CR-0011.
- The disks.

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.2) — the process this change follows.
- **Lab Asset Register** (Approved 1.2), 6.5 and 6.16 — power cords and server faults.
- **CR-0007** (Approved 1.1), Part C — the date and memory layout read from itc-uvy-ms01.
- Two new CR2032 batteries, in hand before the work starts.

## 5. Deliverables

- Two servers that keep their clock without power.
- itc-uvy-ms01 without memory errors.
- The register updated.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0008 |
| Type | Normal |
| Priority | P4. Impact low: neither server has a role. Urgency low: nothing gets worse while waiting. |
| Devices affected | itc-uvy-ms01, itc-uvy-esxi01 |
| Date raised | 2026-12-25 |
| Planned date | The first rack session after CR-0007, when the batteries are in hand. |
| Privileged Access Log entry | None. PAW-01 is not connected, so no session starts under the log's rule 6.1. |

### 6.2 Reason

- itc-uvy-ms01: Phase 1 Validation Run 2026-12-23, Findings 1 and 3, and Phase 1 Internet Tests Run 2026-12-23, Finding 1.
- itc-uvy-esxi01: low battery warning on its front panel, night of 2026-12-24 (owner statement).
- itc-uvy-ms01 will host the second domain controller. Nothing is installed on it before it is repaired.
- Board card: "ms01 hardware health".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| Static electricity damages a part | Medium | Touch bare metal of the rack before touching any part. Wear a wrist strap if you have one. Hold modules by the edges. |
| The rack tips when a server is pulled out | Low | One server out at a time. |
| A server is dropped | Low | It stays on its rails. Lifting it out takes two people (HPE user guide). |
| A cable is pulled loose or put back wrong | Medium | The cables are too short for a server that is pulled out fully. They are tagged, photographed and unplugged first, one server at a time. Check 6 compares them at the end. |
| The battery is not the cause | Low | The next normal start shows it. The board itself is then the suspect, and that is a new card. |
| The slot is bad, not the module | Low | This change cannot show it: slot 12 stays empty. It is tested if a new module is ever fitted. |
| The battery is fitted the wrong way round | Low | It can be dangerous. The + side is compared with the old battery before it is pressed in. |

No service stops working.

### 6.4 Before state

- Photos of the back of each server, and of the inside before anything is removed.
- The memory layout of itc-uvy-ms01: from CR-0007, step C3.
- BIOS settings are not saved. The itc-uvy-esxi01 settings are from before this project and are reset in CR-0010. The itc-uvy-ms01 settings are already lost at every power-off.

### 6.5 Steps

**STOP means:** change nothing more, note what you see, and go to 6.6.

#### Part A — Preparation

| # | Do | Expect | If not |
|---|---|---|---|
| A1 | Lay out two CR2032 batteries, a small plastic tool, and tape and a pen for tags. | CR2032 is printed on both. | STOP |
| A2 | Check that PDU-01, the upper power unit on the left side of the rack, is switched off. Time: ________ | No server, switch or router has a light on. PDU-01 can keep its own light. | Switch the servers off first, then PDU-01 |

#### Part B — itc-uvy-esxi01 (U14), battery

| # | Do | Expect | If not |
|---|---|---|---|
| B1 | Tag every cable at the server end with its port: PSU1, PSU2, LOM1, LOM2, iDRAC (iLO on itc-uvy-ms01), VGA, USB. Photograph the back of the server. Then unplug all of them **at the server**, both power cords first. | Seven tagged cables hang free. No cable is left in the server. | A cable you cannot name: STOP |
| B2 | Slide the server out on its rails until it stops. Do not lift it out. Open the cover. | It slides freely and opens without force. | Stuck, or it pulls on something behind: STOP |
| B3 | Lift the battery cover, next to the network card. Read the type on the old battery. | CR2032 | Another type: STOP |
| B4 | Take a photo of the old battery. Support the holder with a finger. Press down on the + side of the holder and lift the battery out at the other side. Slide the new one under the tabs on the + side, with + facing up, and press it down. Put the battery cover back. | The + faces the same way as before. It clicks into place. | STOP |
| B5 | Close the cover. Slide the server back. Put every cable back by its tag, both power cords last. | It matches the photo. | STOP |

#### Part C — itc-uvy-ms01 (U12), battery and memory

| # | Do | Expect | If not |
|---|---|---|---|
| C1 | Check that itc-uvy-esxi01 is fully back in the rack. Then do B1 and B2 on itc-uvy-ms01. | The server is open. | STOP |
| C2 | Find the system battery with the drawing inside the cover. Read its type. **Not** the larger battery pack with a cable: that one belongs to the disk controller. | CR2032 | Another type: STOP |
| C3 | Take a photo of the old battery, with the + side visible. Take it out. Put the new one in the same way round. | It sits firmly. | A metal frame (riser cage) covers the battery, or it does not come out easily: STOP and send a photo |
| C4 | Find Processor 1, slot 12, with the drawing inside the cover. Photograph the memory slots. Open the clips and lift the module out. Label it "FAILED ms01 P1-12". | The right slot, by the drawing. | Any doubt about the slot: STOP |
| C5 | Look at slots 11 and 10 of Processor 1. | Both are empty, as read in CR-0007. No other module moves. | A module in 11 or 10: STOP and send a photo |
| C6 | Close the cover. Slide the server back. Put every cable back by its tag, both power cords last. | It matches the photo. | STOP |

#### Part D — Start and set

| # | Do | Expect | If not |
|---|---|---|---|
| D1 | Switch on PDU-01. itc-uvy-ms01 starts by itself: leave it running. KVM port PC3. Start itc-uvy-esxi01, press F2, and set the date and Swedish time. Save. | No battery warning on the front panel. | Note it |
| D2 | KVM port PC2. Restart itc-uvy-ms01, press F9, and set the date and Swedish time. Save. | System Utilities opens. | It did not start by itself: press the power button. The new battery can reset that setting |
| D3 | Restart itc-uvy-ms01 and watch the start-up messages. Write the memory size: ____________ | No memory error (207 or 295). The size is 224 GB. | Another memory error: note the slot, and STOP |
| D4 | Switch off all servers, then PDU-01. Time: ________ Wait one minute. Switch PDU-01 on. itc-uvy-ms01 starts by itself. Start itc-uvy-esxi01 by hand. Do the checks in 6.7. | All pass. | Note it |

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5.

| Situation | Backout |
|---|---|
| A new battery gives a new fault | Put the old battery back. |
| The server does not start | Check that every module and cable sits firmly. Then switch it off and leave it off. |

There is no point of no return. The failed module is not put back.

### 6.7 Verification

| # | Check | Expected |
|---|---|---|
| 1 | itc-uvy-ms01 date and time, after the short power-off in D4 | Correct within a few minutes |
| 2 | The same start: the "default configured" message | Not shown |
| 3 | itc-uvy-esxi01 date and time, after the same power-off | Correct within a few minutes |
| 4 | itc-uvy-esxi01 front panel | No battery warning |
| 5 | itc-uvy-ms01 start-up | No memory error |
| 6 | The cables at the back of both servers | Same ports as in the first photos |

A short power-off does not prove that the battery is good for days. The first normal start afterwards shows whether the clock holds. No waiting test is done. A wrong clock then becomes a new card.

### 6.8 Outcome

*Added after the work.*

### 6.9 Post-implementation review

*Added after the work.*

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every check in 6.7 has a result.
- The Outcome names every departure from the steps.
- The register shows the new memory size.
- Old batteries are recycled.

## 8. References

- **Lab Asset Register** — 6.5 power cords, 6.7 KVM ports, 6.10 network ports, 6.16 server faults.
- **Dell PowerEdge R620 Owner's Manual** — replacing the system battery.
- **HPE ProLiant DL360 Gen9 User Guide** — memory slots and system battery.
