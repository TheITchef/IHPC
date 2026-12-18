# Lab Asset Survey Run 2026-12-18 — records the third survey session behind the lab asset register, as found.

**Status:** Draft · **Version:** 0.1 · **Last updated:** 2026-12-18 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This record covers the third read-only survey session of the lab, on 2026-12-18. It holds a look-only check of the rack (Group 2) and, later the same day, the console reads of the network devices (Group 3). Results go into the Lab Asset Register, version 0.3. This record holds the method, the claims checked, the deviations and the findings.

## 3. Scope

### In scope

- Group 2: a look-only check of the rack with no power. Cord tension after the rack move, the lower PDU's outputs, the Perel socket numbers, server network ports, cables outside the patch panel, console equipment, KVM power, the screen mount, the rtr01 WAN cable.
- Group 3: console reads of itc-uvy-core01, itc-uvy-oob01 and itc-uvy-rtr01. Added in a later version of this record.

### Out of scope

- Any change to a device or cable. Fixing a finding becomes its own card.
- The servers' firmware and settings (Group 4) and the T470s (Group 5).

## 4. Dependencies

- **Operational Change Procedure 1.1** — a read-only survey is a record, not a change.
- **Lab Asset Survey Run 2026-12-04** — method and evidence rules, 6.1 and 6.2.

## 5. Deliverables

- **As-found results** — written into the Lab Asset Register v0.3 (6.3 points to them).
- **Evidence rules added** (6.2), **claims checked** (6.4), **deviations** (6.5), **changes before this session** (6.6), **findings** (6.7) and **open items** (6.8).
- **End state** (6.9).

## 6. Detailed content

### 6.1 Session and method

- **Date:** 2026-12-18, afternoon.
- **Session open:** 14:24. **Group 2 start:** 14:33. **Group 2 end:** 15:02.
- **Method:** as in the 2026-12-04 run, 6.1. Claude asks one question at a time and the owner observes and answers. Look only: nothing was touched, plugged or switched. The rack was not powered.
- **Rack position:** forward from the wall, as left on 2026-12-11 (Lab Asset Survey Run 2026-12-11, Deviation 1).
- **Raw evidence:** `C:\IHPC-raw\2026-12-18\`.
- **Console sessions:** none in Group 2.

### 6.2 Evidence rules added

The sanitising rules of the 2026-12-04 run, 6.2, stand. From this session, these are also replaced with `<REMOVED>` before anything is committed, keeping the line itself:

- Type 7 passwords (`password 7 …`). Type 7 is a weak, reversible encoding, not a hash.
- Full serial numbers inside configs and command output, for example `license udi pid … sn …`. They are shortened to the last four characters.
- MAC addresses.
- Any public IP address.

### 6.3 Results

Recorded in the Lab Asset Register v0.3: 6.4, 6.5, 6.6, 6.10, 6.11, 6.12, 6.13 and 6.14.

### 6.4 Claims checked

| Claim | Source | As found 2026-12-18 | Result |
|---|---|---|---|
| A cord or cable may have been pulled during the rack move | Run 2026-12-11, Deviation 1, risk | No cord or cable taut or partly out of its socket (look only) | Confirmed intact, as far as seen |
| Console cable 1 (USB mini-B) is attached to the itc-uvy-core01 console port | Privileged Access Log 1.0, 6.2 baseline (2026-10-08) | The mini-USB cable is in **itc-uvy-oob01**'s mini-USB console port. No console cable on itc-uvy-core01 | **Different** |
| itc-uvy-oob01 Gi0/8: cable present at the switch, far end unplugged | Privileged Access Log 1.0, 6.2 baseline | Cable plugged into oob01 port 8, far end loose in the rack | Confirmed |
| Console cable 2: not attached to any device | Privileged Access Log 1.0, 6.2 baseline | USB-to-RJ45 cable, both ends free, in the rack | Confirmed |
| A loose grey cable with a USB end lies on the floor in front of the rack | Run 2026-12-11 and register v0.2, 6.11 | Not found. Most likely the light-blue USB-to-RJ45 console cable, similar in colour (owner statement, uncertain) | Closed |
| itc-uvy-esxi02 iDRAC has no cable | Register v0.2, 6.9 | No cable | Confirmed |
| Every server network cable passes through the patch panel | Physical Port Map 1.2 | 9 server cables, 9 server tags on the patch panel rear. Cables not followed by eye (hooks and velcro) | Consistent by count |

### 6.5 Deviations

None. Nothing was touched.

### 6.6 Changes before this session

- The mini-USB console cable moved from itc-uvy-core01 to itc-uvy-oob01 after 2026-10-08. When, and in which session: not in the repository.
- The spare disks were taken off the U30 shelf for photos and put back on 2026-12-11. Recorded in the 2026-12-11 run, 6.9.

### 6.7 Findings

None of these is fixed in this record. Each becomes a card on the board, or joins an existing one.

**Finding 10 — an unrecorded cable is plugged into itc-uvy-core01 port 40.**
It has no tag. Its loose far end carries a Lenovo RJ45-to-USB-C network adapter. It is probably a test cable from earlier lab iterations. No design or record names it. Any laptop plugged into the adapter would be connected to the core switch.
Evidence: register 6.11.

**Finding 11 — the Privileged Access Log baseline no longer matches the console cables.**
The baseline puts the mini-USB cable on itc-uvy-core01. It is on itc-uvy-oob01. The log has no row for the move. Belongs with the PAL correction rows for entries 3 and 4.
Evidence: register 6.13, claims checked 6.4.

### 6.8 Open items

- Group 3, the console reads of the network devices: later this session.
- The items still to survey are listed in the Lab Asset Register, 6.15.
- Far ends marked "per tag": confirmed by link state when the devices are powered.

### 6.9 End state

Group 2: the lab was left as found. Nothing was plugged, unplugged or switched. The rack stays forward from the wall.

## 7. Acceptance criteria

- Every part of the session has a time.
- Every deviation states as found, as left and why.
- Every finding names its evidence.
- No full serial number, password, key, MAC address or public IP address appears.

## 8. References

- **Lab Asset Register** (`docs/asset-register.md`) — the results, version 0.3.
- **Lab Asset Survey Run 2026-12-04** (`docs/runs/2026-12-04-lab-asset-survey.md`) — method, evidence rules, Findings 1 to 3.
- **Lab Asset Survey Run 2026-12-11** (`docs/runs/2026-12-11-lab-asset-survey.md`) — Findings 4 to 9.
- **Privileged Access Log** (`docs/runs/privileged-access-log.md`) — the baseline checked in 6.4.
- **Physical Port Map** (`docs/design/physical-port-map.md`) — claims checked in 6.4.
- **Operational Change Procedure** — record versus change.
