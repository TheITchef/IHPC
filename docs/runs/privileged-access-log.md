# Privileged Access Log — records every privileged session into the lab, planned or emergency.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2027-01-01 · **Owner:** Ioannis Mintzivyris

## 2. Overview

Privileged access to the lab is disconnected by default. It is connected only for a specific task, then disconnected again. This is just-in-time access: no standing path exists between sessions.

The lab has one computer: the laptop **itc-uvy-ws01** (the Lenovo T470s). Two systems on it reach the lab:

- **Windows** reaches the network devices by console cable only.
- **PAW-01**, a virtual machine on the laptop, connects to the management switch, and only when a task needs the management network.

Every session is logged here as one of two types. A planned session is normal admin work. A break-glass session is an emergency, used when the normal path has failed. A session that is not in this log did not follow the rules.

**Version 1.1** changes the rule for when the laptop may be online (6.1), corrects the baseline (6.2), and adds a correction of entry 12 (6.4). It also separates two names: version 1.0 used PAW-01 for the laptop as well. The decisions are in CR-0014, 6.3 and 6.4.

## 3. Scope

### In scope

- Every privileged connection into the lab: console cables to lab devices, the management switch port (itc-uvy-oob01 Gi0/8), and the settings page of the WAN switch.
- The disconnected baseline these sessions start from and return to.

### Out of scope

- Test-host connections during bench sessions. Those are recorded in each session's run record.
- Hardening of the laptop (see CR-0014) and of PAW-01 (Phase 3).

## 4. Dependencies

- **Validation and Handover** (Approved 1.9), section 6.9.2 — the decision that each connection to the lab is deliberate and logged.
- **Routing and ACL Design** (Approved 1.3) — PAW-01 as the only trusted origin for management access.
- **Physical Port Map** (Approved 1.5) — the management switch port Gi0/8.

## 5. Deliverables

- **A baseline** — the verified disconnected state, dated.
- **An entry format** — the fields every session records.
- **The log** — one entry per session, newest last.

## 6. Detailed content

### 6.1 What counts as a session

- A session starts when any cable connects the laptop to a lab device or to itc-uvy-oob01 Gi0/8.
- It ends when every such cable is unplugged at the laptop end and the baseline in 6.2 is restored.
- This holds whether the rack is powered or not.
- A cable whose other end is loose connects nothing. It is not a session.
- A break-glass session also records why the normal path failed, and a short review afterwards.

**When the laptop may be online**

| Connection to the lab | Rule |
|---|---|
| Console cable only | The laptop may be online, on the home Wi-Fi or the phone hotspot. Docker, mail and other websites are closed. |
| Any network cable | The laptop is fully offline: Wi-Fi and Bluetooth off, checked in the adapter list before the cable goes in. The chat runs on the phone. |

- A console cable carries text and cannot join two networks. A network cable can.
- PAW-01 is the only system that uses a network cable to the lab. Windows does so only if a change record allows it, as CR-0013 did for the WAN switch.
- **If the lab gets a second computer,** the laptop is offline in every session.

### 6.2 Baseline

Verified 2027-01-01, evening, by the owner at the rack and at the laptop.

| Item | State |
|---|---|
| Laptop network | No network cable connected. Internet through the home Wi-Fi, set as a public network in Windows. |
| PAW-01 | Off. |
| USB hub | Not connected to the laptop. |
| Console cable 1 (USB to mini-USB) | Not connected to any device. On the owner's desk, both ends loose. |
| Console cable 2 (USB to RJ45) | In the rack. Both ends loose. |
| itc-uvy-oob01 Gi0/8 | Cable present at the switch. Far end loose. |
| rtr01 WAN cable | Not connected at either end. |
| Rack | Powered off. |

Not checked: the switch port state of Gi0/8. The saved configuration holds it shut (`configs/network/`).

### 6.3 Entry format

One row per session. Rows are added at the bottom and never edited afterwards. A correction is a new row that names the row it corrects.

| Field | Content |
|---|---|
| # | Running number |
| Date | YYYY-MM-DD |
| Start – End | Local time |
| Type | Planned or Break-glass |
| Path | Console to which device(s), and/or Gi0/8 |
| Task | One line, with a pointer to its card or run record |
| Wi-Fi off | Yes, with the times / No, with the network used. "No" is allowed with a console cable only (6.1) |
| Changes made | None, or a pointer to the change record |
| Baseline restored | Yes, with time |
| Review | Break-glass only: why the normal path failed, and what follows |

No password, key or address of a lab device is written in this log.

### 6.4 Log

Sessions before 2026-10-08 were not logged. The known ones are recorded in the run records of 2026-09-11 and 2026-09-18. The device check of 2026-09-28 has no record.

| # | Date | Start – End | Type | Path | Task | Wi-Fi off | Changes made | Baseline restored | Review |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-11-26 | ~14:17 (approximate) - 15:06 | Planned | Console to itc-uvy-oob01 (cable 2, via USB hub) | Console path test and read-only check of oob01 before card "Apply Device Configuration 1.2 and re-run validation" | No - Git and chat ran on the same workstation; PN52 no longer available. See card "Privileged Access Log 1.1" | None - read-only: show version, show ip interface brief, show running-config | Yes, 15:06 | n/a (planned) |
| 2 | 2026-11-27 | 15:18 - 15:33 | Planned | Console to itc-uvy-oob01 (cable 2, via USB hub) | Read-only before-state survey for card "Apply Device Configuration 1.2 and re-run validation" | No - same single workstation. See card "Privileged Access Log 1.1" | None - read-only: show running-config, show startup-config, show vtp status, show vlan brief, dir flash: | Yes, 15:33 | n/a (planned) |
| 3 | 2026-12-03 | 16:10 - 16:18 | Planned | Console to itc-uvy-rtr01 (cable 2) | Read-only before-state survey for card "Apply Device Configuration 1.2 and re-run validation". WAN isolated: upstream unmanaged switch powered off | No - phone hotspot. See card "Privileged Access Log 1.1" | None - read-only: show version, show inventory, show running-config, show startup-config, show ip interface brief, show ip route, show vlan-switch, show zone-pair security, show clock, dir flash: | Yes, 16:18 | n/a (planned) |
| 4 | 2026-12-03 | 16:25 - 16:38 | Planned | Console to itc-uvy-core01, RJ45 console port (cable 2) | Read-only before-state survey for card "Apply Device Configuration 1.2 and re-run validation" | No - phone hotspot. See card "Privileged Access Log 1.1" | None - read-only: show version, show inventory, show running-config, show startup-config, show vlan brief, show vtp status, show spanning-tree summary, show interfaces status, show ip interface brief, show ip route, show access-lists, show clock, dir flash: | Yes, 16:38 | n/a (planned) |
| 5 | 2026-12-18 | 16:54 - 17:44 | Planned | Console, cable 2 (USB-to-RJ45) directly in the T470s: itc-uvy-core01 16:54, itc-uvy-oob01 17:23, itc-uvy-rtr01 17:37 - 17:41. rtr01 WAN cable unplugged, as found | Read-only survey for card "Lab asset register and evidence baseline". Lab Asset Survey Run 2026-12-18 | No - phone hotspot. See card "Privileged Access Log 1.1" | None - read-only. Commands listed in the run record, 6.1 | Yes, 17:44 | n/a (planned) |
| 6 | 2026-12-18 | - | Correction to #3 | - | Corrects #3. The upstream switch is a managed switch (D-Link DGS-1100-08V2), not unmanaged. The rtr01 WAN cable was found unplugged at both ends on 2026-12-11; it may have been unplugged on 2026-12-03 (owner statement, uncertain). Sources: Lab Asset Survey Run 2026-12-11, 6.9 | - | Corrects #3 "None": rtr01 was powered from the wall power strip for the session and moved back to PDU-01-BAR2 the same day. No change record. Source: Lab Asset Survey Run 2026-12-04, 6.5 | - | n/a |
| 7 | 2026-12-18 | - | Correction to #4 | - | Corrects #4. Source: Lab Asset Survey Run 2026-12-04, 6.4 and 6.5 | - | Corrects #4 "None": core01 was powered from the wall power strip for the session and stayed there until 2026-12-04 (Deviation 2 of that run). No change record | - | n/a |
| 8 | 2026-12-22 | 19:28 - 19:59 | Planned | Console, cable 2 (USB-to-RJ45) directly in the T470s: itc-uvy-core01, then itc-uvy-rtr01, then itc-uvy-oob01. rtr01 WAN cable unplugged | Apply Device Configuration 1.2, for card "Apply Device Configuration 1.2 and re-run validation" | No - phone hotspot, 19:18 - 19:59. See card "Privileged Access Log 1.1" | CR-0004 | Yes, 19:59 | n/a (planned) |
| 9 | 2026-12-23 | About 19:10 - 21:24 | Planned | Console, cable 2 (USB-to-RJ45) directly in the T470s: itc-uvy-core01, itc-uvy-rtr01, itc-uvy-oob01, then core01 and oob01 again as needed. itc-uvy-oob01 Gi0/8 with the PAW-01 VM, about 20:44 to 21:10. rtr01 WAN cable unplugged | Validation re-run, for card "Apply Device Configuration 1.2 and re-run validation". Phase 1 Validation Run 2026-12-23 | Yes while Gi0/8 was connected (off 20:43, on again after the cable was out). No for the console-only parts - phone hotspot. This departs from 6.1. See card "Privileged Access Log 1.1" | CR-0005 | Yes, 21:27 | n/a (planned) |
| 10 | 2026-12-23 | About 23:09 - 00:40 (2026-12-24) | Planned | Console, cable 2 (USB-to-RJ45) directly in the T470s: itc-uvy-core01, itc-uvy-oob01, itc-uvy-rtr01, then core01, rtr01 and oob01 again. itc-uvy-oob01 Gi0/8 with the PAW-01 VM, about 00:00 to 00:17. rtr01 WAN cable connected 23:33 to 00:15 | Internet tests, for card "Apply Device Configuration 1.2 and re-run validation". Phase 1 Internet Tests Run 2026-12-23 | Yes while Gi0/8 was connected (off 23:58, on again after the cable was out). No for the other parts - phone hotspot. This departs from 6.1. See card "Privileged Access Log 1.1" | CR-0006 | Yes, 00:44 | n/a (planned) |
| 11 | 2026-12-26 | 20:32 - 21:08 | Planned | Settings page of the WAN switch (D-Link), from Windows on the T470s with the USB-C network adapter in port 8. An exception, decided in CR-0013, 6.3, decision 2. The switch was isolated: no other network cable in it | CR-0013 Part A, for card "WAN protection - rtr01 and the D-Link switch" | Yes, 20:28 - 21:12. Bluetooth off | CR-0013 | Yes, 21:12 | n/a (planned) |
| 12 | 2026-12-26 | 22:08 - 22:39 | Planned | Console, cable 2 (USB-to-RJ45) directly in the T470s: itc-uvy-rtr01. rtr01 WAN cable connected 22:17 to 22:35 | CR-0013 Part B, for card "WAN protection - rtr01 and the D-Link switch" | No - phone hotspot, 22:03 - 22:40. This departs from 6.1. See card "Privileged Access Log 1.1" | CR-0013 | Yes, 22:40 | n/a (planned) |
| 13 | 2027-01-01 | - | Correction to #12 | - | Corrects #12. Source: the Wi-Fi log of Windows, `docs/runs/evidence/2027-01-01/t470s-present-state.txt`, part 4 | Corrects #12 "phone hotspot, 22:03 - 22:40": the laptop left the phone hotspot at 22:27 and was on the home Wi-Fi for the rest of the session. It was not noticed at the time | - | - | n/a |

## 7. Acceptance criteria

- The baseline is verified, dated, and states what was not checked.
- Every field in the entry format can be filled with a fact, not an opinion.
- The rules for what starts and ends a session are stated.
- For each kind of connection, it is stated if the laptop may be online.
- The log is append-only: corrections are new rows, never edits.
- Break-glass entries carry a reason and a review.
- No password, key or device address appears in the log.

## 8. References

- **CR-0014 T470s hardening** — the reasons for the rules in 6.1, and why the phone is not an emergency console.
- **Operational Change Procedure** — SC-01, and what happens when the laptop cannot be used.
- **Validation and Handover** — section 6.9.2, how the lab is reached.
- **Routing and ACL Design** — PAW-01 as the only trusted origin for management access.
- **Physical Port Map** — the management switch port Gi0/8.
- **Device Configuration and Bring-Up** — holds Gi0/8 shut.
- **Master Document** — where this document sits in the repository.
