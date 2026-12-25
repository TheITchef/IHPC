# CR-0009 esxi02 cabling — plans and records two corrected data paths and the removal of a leftover cable.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2026-12-25 · **Owner:** Ioannis Mintzivyris

## 2. Overview

The first network port of itc-uvy-esxi02 (LOM1) is cabled to the management switch. Its iDRAC (Dell's management chip) has no cable at all. The design wants the opposite.

This change moves one cord, adds one new path, and removes a loose cable from itc-uvy-core01. The rack is off for the whole change. No switch setting is changed.

## 3. Scope

### In scope

- LOM1: the front cord of patch panel port 14 moves from itc-uvy-oob01 port 2 to itc-uvy-core01 port 33.
- iDRAC: a new path through patch panel port 16 to itc-uvy-oob01 port 2.
- The loose cable in itc-uvy-core01 port 40, with its Lenovo adapter, is removed.

### Out of scope

- LOM2 (patch panel port 5). It stays as it is.
- Opening any switch port, or changing its settings.
- iDRAC settings. They follow in CR-0010.

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.2) — the process this change follows.
- **Physical Port Map** (Approved 1.3), 6.4 and 6.6 — the difference this change corrects.
- **Lab Asset Register** (Approved 1.1), 6.9 to 6.11 — the cables as found.
- **Segmentation Design** (Approved 1.1) — controllers belong on the management switch.
- Two network cables from the spare bags: one of 2 or 3 m (server to panel), one of 0.25 m (panel to switch).

## 5. Deliverables

- The two paths match the design.
- The Physical Port Map and the register updated on the same branch.
- Device Configuration (the Gi0/2 paragraph) and Validation and Handover, 6.8 (the open item) corrected on the same branch. Both describe the old cabling.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0009 |
| Type | Normal |
| Priority | P3. Impact high: a normal server port sits on the management switch. Urgency low: the switch port is shut. |
| Devices affected | itc-uvy-esxi02, itc-uvy-core01, itc-uvy-oob01 (cables only) |
| Date raised | 2026-12-25 |
| Planned date | A rack session after CR-0007. |
| Privileged Access Log entry | None. PAW-01 is not connected, so no session starts under the log's rule 6.1. |

### 6.2 Reason

- Physical Port Map, 6.4: itc-uvy-oob01 Gi0/2 differs from the design.
- It is corrected before Gi0/2 is ever opened.
- Port 33 is used on itc-uvy-core01 because the front cord is 0.25 m long and must reach. Port 34 is the second choice.
- Port 16 is used on the panel because it is free, next to the other controllers (13 to 15), and a short cord reaches itc-uvy-oob01 (owner, 2026-12-25).
- Board card: "Correct itc-uvy-esxi02 cabling and remove the port 40 cable".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| The wrong cord is moved | Medium | Each cord is followed by eye to both ends before it is unplugged. |
| A neighbour cable is pulled loose | Low | A photo before and after, and a look at every neighbour. |
| A spare cable is faulty | Medium | It cannot be tested now, because the switch ports are shut. It shows when Gi0/2 is first opened. |
| The wrong port on the server is used | Low | The iDRAC port is separate from the four numbered network ports. |

No service stops working.

### 6.4 Before state

- Physical Port Map, 6.2 to 6.6, and register rows 6.9 to 6.11.
- Photos of the patch panel front and rear, both switches, and the back of itc-uvy-esxi02.

### 6.5 Steps

**Rule: no direct runs between devices in the rack. Every run goes through the patch panel.**

| Run | Segment | Before | After | Cable | Label |
|---|---|---|---|---|---|
| A. LOM1 | Rear | itc-uvy-esxi02 LOM1 → panel port 14 | Not touched | Existing | ESXI02-LOM1, panel end |
| | Front | Panel port 14 → itc-uvy-oob01 port 2 | Panel port 14 → itc-uvy-core01 port 33 | Same cord, 0.25 m | None |
| B. iDRAC | Rear | Nothing | itc-uvy-esxi02 iDRAC → panel port 16 | New, 2 or 3 m | ESXI02-IDRAC, both ends |
| | Front | Nothing | Panel port 16 → itc-uvy-oob01 port 2 | New, 0.25 m | None |
| C. LOM2 | Rear | itc-uvy-esxi02 LOM2 → panel port 5 | Not touched | Existing | ESXI02-LOM2, panel end |
| | Front | Nothing | Nothing | — | — |
| D. Port 40 | Direct | itc-uvy-core01 port 40 → loose end with a Lenovo adapter | Removed | To the spare cable bags | — |

**STOP means:** change nothing more, note what you see, and go to 6.6.

| # | Do | Expect | If not |
|---|---|---|---|
| 1 | Check that PDU-01, the upper power unit on the left side of the rack, is switched off. Time: ________ | All lights are off. | Switch the servers off first, then PDU-01 |
| 2 | Take the photos named in 6.4. | Port numbers can be read. | — |
| 3 | Follow the cord from the **front** of patch panel port 14. | It ends in port 2 of itc-uvy-oob01, the small management switch. | STOP |
| 4 | Unplug it from itc-uvy-oob01 port 2. Plug it into itc-uvy-core01 port 33, the large 48-port switch (run A). | It clicks. It is not taut. | Not a good fit: use port 34, and note it |
| 5 | Take the cable labelled "ESXI02-IDRAC" on both ends (run B). Plug one end into the iDRAC port at the back of itc-uvy-esxi02 (U13). | It clicks. It is not one of the four numbered ports. | Not sure which port: STOP and send a photo |
| 6 | Lead the cable up the right side of the rack, from U13 to U34, away from the power cords. Plug it into the **rear** of patch panel port 16. | It clicks. It is not taut. | Too short: use another cable |
| 7 | Connect the 0.25 m cord from the **front** of patch panel port 16 to itc-uvy-oob01 port 2 (run B, front). | It clicks. | STOP |
| 8 | Run D: follow the loose cable from itc-uvy-core01 port 40 to its free end. Unplug it. Put cable and adapter in the spare cable bags. | The free end has the Lenovo adapter. | Another end: STOP |
| 9 | Do the checks in 6.7. Take the same photos again. Time: ________ | All pass. | STOP |

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5, or a cable that does not fit.

1. Remove the new iDRAC cable and its front cord. This frees itc-uvy-oob01 port 2.
2. Move the port 14 cord back to itc-uvy-oob01 port 2.
3. Compare with the first photos.

Run D is not backed out. The port 40 cable has no purpose.

Every step can be undone. There is no point of no return.

### 6.7 Verification

| # | Check, by following each cable | Expected |
|---|---|---|
| 1 | Front of patch panel port 14 | itc-uvy-core01 port 33 (or 34, if noted) |
| 2 | itc-uvy-esxi02 iDRAC port | Rear of patch panel port 16 |
| 3 | Front of patch panel port 16 | itc-uvy-oob01 port 2 |
| 4 | itc-uvy-core01 port 40 | Empty |
| 5 | All other cords on the panel and both switches | Same as the first photos |

**Not tested:** the links themselves. The switch ports stay shut. Each link is confirmed when its port is first opened.

**Known difference after this change:** the description of itc-uvy-core01 Gi1/0/33 still says "UNUSED held shut". The port also has no VLAN set. Both are corrected when the port is opened. The board card "Network device hardening - console auth, exec-timeout, PoE, Null0" gets a line about it when this change closes.

### 6.8 Outcome

Added 2026-12-25.

**Result: completed.** LOM1 of itc-uvy-esxi02 now goes to itc-uvy-core01. Its iDRAC goes to itc-uvy-oob01. The loose cable in itc-uvy-core01 port 40 is gone. No switch port was opened and no setting was changed.

| Item | Time |
|---|---|
| PDU-01 off | 17:02, at the end of CR-0007 |
| Plan approved (comment on PR #47, commit e814a52) | 17:29 |
| Rack checked as off (step 1) | 17:31 |
| Photos before (step 2) | 17:33 to 17:36 |
| Port 14 cord followed, then moved (steps 3 and 4) | 17:38 to 17:39 |
| iDRAC cable in the server (step 5) | 17:44 |
| iDRAC cable in panel port 16, rear (step 6) | 17:46 |
| Front cord, port 16 to itc-uvy-oob01 port 2 (step 7) | 17:48 |
| Port 40 cable removed (step 8) | 17:51 |
| Photos after (step 9) | 17:52 to 17:55 |

**Verification results**

| # | Result |
|---|---|
| 1 | PASS. itc-uvy-core01 port **34**, see departure 1. |
| 2 | PASS. The cable was followed by hand to the rear of patch panel port 16. |
| 3 | PASS. itc-uvy-oob01 port 2. |
| 4 | PASS. Empty. |
| 5 | PASS. Compared with the first photos. |

**Cables used:** the iDRAC cable is 2 m long and labelled "ESXI02-IDRAC" on both ends. The removed cable and its Lenovo adapter are in the spare cable bags.

**Departures from the steps**

1. Step 4: the cord went into itc-uvy-core01 port 34, not port 33. Port 33 was not a good fit (owner statement). The plan names port 34 as the second choice. Port 34 has the same settings: shut, labelled "UNUSED held shut", no VLAN. The known difference in 6.7 therefore applies to port 34, and port 33 is unused.
2. Step 1 expected all lights off. The light on PDU-01 was on, although its switch was off: its input cord is still in the wall socket. No device had power. No effect.
3. The photos were also sent to the project chat. One shows part of a service tag. None is in the repository.

**Found, not changed:** a label "PI-ESXI-50" on the back of itc-uvy-esxi02. It is not the name of this server. It is recorded in the register.

**Evidence:** photos, held outside the repository. The phone's file names are one hour behind the times in this record. These are owner statements: the reason for port 34, check 2, the length and labels of the iDRAC cable, and where the removed cable is now.

### 6.9 Post-implementation review

Added 2026-12-25.

- **Did it achieve its reason?** Yes. No normal server port is on the management switch any more, and the iDRAC has its own path. itc-uvy-oob01 Gi0/2 can be opened later, by its own change.
- **What went well:**
  - The plan review found a backout in the wrong order before any cable was moved.
  - A photo after each cable step showed that port 34 was used, before the next step started.
  - The second-choice port was already in the plan, so the work did not have to stop.
- **What changes next time:**
  - A backout is written as the steps in reverse order.
  - "All lights are off" becomes "no device has a light on". A PDU can keep its own light.
- **Still open:** no link is tested. See 6.7.

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every check in 6.7 has a result.
- The Outcome names every departure from the steps.
- No switch port was opened.
- The Physical Port Map and the register match the rack, and the port map holds the rule on direct runs.
- Device Configuration and Validation and Handover no longer describe the old cabling.

## 8. References

- **Physical Port Map** — the cable paths.
- **Lab Asset Register** — 6.9 to 6.11.
- **CR-0003** — the cable route on the right side of the rack.
