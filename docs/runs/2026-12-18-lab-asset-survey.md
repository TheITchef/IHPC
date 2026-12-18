# Lab Asset Survey Run 2026-12-18 — records the third survey session behind the lab asset register, as found.

**Status:** Draft · **Version:** 0.5 · **Last updated:** 2026-12-18 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This record covers the third read-only survey session of the lab, on 2026-12-18. It holds a look-only check of the rack (Group 2), the console reads of the three network devices (Group 3), and, in Sessions 2 and 3 the same evening, the servers read by screen and KVM (Group 4) and the T470s read by PowerShell (Group 5). Results go into the Lab Asset Register, versions 0.3 to 0.6. This record holds the method, the claims checked, the deviations and the findings.

## 3. Scope

### In scope

- Group 2: a look-only check of the rack with no power. Cord tension after the rack move, the lower PDU's outputs, the Perel socket numbers, server network ports, cables outside the patch panel, console equipment, KVM power, the screen mount, the rtr01 WAN cable.
- Group 3: read-only console reads of itc-uvy-core01, itc-uvy-oob01 and itc-uvy-rtr01, with the rack powered.
- Group 4 (Session 2): the four servers, read by screen and KVM. BIOS power-recovery setting, second power supply, leftover iDRAC configuration, ms01 disk model, cable tags at the server end.
- Group 5 (Session 3): the T470s, read by PowerShell. Identity, Windows version, Hyper-V, BitLocker, network adapters, administrators, Defender, firewall. Also where the spare cable bags are kept.

### Out of scope

- Any change to a device or cable, except Planned change 1 (6.5). Fixing a finding becomes its own card.
- The items left as unknown by owner decision (register 6.17).

## 4. Dependencies

- **Operational Change Procedure 1.1** — a read-only survey is a record, not a change.
- **Lab Asset Survey Run 2026-12-04** — method and evidence rules, 6.1 and 6.2.

## 5. Deliverables

- **As-found results** — written into the Lab Asset Register v0.3 and v0.4 (6.3 points to them).
- **Running configs** — `configs/network/`, one file per network device, sanitised.
- **Console evidence** — `docs/runs/evidence/2026-12-18/`, one file per network device, sanitised.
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
- **Pause:** 15:28 to 16:37 (owner away).
- **Group 3 power-on:** PDU-01 switched on at about 16:47–16:48. The upper PDU feeds all three network devices, the screen and every server supply. PDU-02 has no input.
- **Group 3 console:** one Privileged Access Log session, 16:54 to 17:44 (log entry 5). Cable 2 (USB-to-RJ45) directly in the T470s, COM3, 9600 8N1. T470s on the phone hotspot from 16:43. Device times:
  - itc-uvy-core01: 16:54 to about 17:16.
  - itc-uvy-oob01: 17:23 to about 17:30.
  - itc-uvy-rtr01: 17:37 to 17:41. WAN cable unplugged at both ends, as found (decision D3).
- **Commands, all read-only:** show version, show inventory, enable, show running-config, show startup-config, show logging, show clock, show interfaces status or show ip interface brief, show vlan brief or show vlan-switch, show vtp status, show cdp neighbors, exit. `terminal length 0` changes only the session.
- **Power-off:** servers forced off 17:42 (Deviation 1). PDU-01 off 17:44. T470s back on home Wi-Fi 17:44.
- **Session 2 open:** 18:11. Goal: Group 4.
- **Session 2 power plan** (agreed before power-on, replaces D5 for this session): switch on PDU-01; read the power supply lights; one short press on each server so it shuts down cleanly; then one server at a time: power on, open setup, read, exit without saving, long press to switch off (no operating system is running in setup); PDU-01 off at the end.
- **Session 2 times:** cable tags read 18:39. PDU-01 on 18:43. Servers that started were shut down with a short press; the power supply lights were read after that, at 18:47 (the plan had them before). Reads: itc-uvy-dc01 18:52–18:56, off 18:57. Pause 18:57–19:15 (PDU-01 on, all servers off). itc-uvy-esxi01 to 19:28, off 19:29. itc-uvy-esxi02 19:40–19:43, off 19:44. itc-uvy-ms01 19:48–19:59, off 20:01. PDU-01 off about 20:03.
- **Session 2 photos:** screen photos of the iDRAC and Smart Storage Administrator pages in the raw folder. They show full service tags and serials: never in the repository.
- **Console sessions in Session 2:** none. No Privileged Access Log row: the T470s was not connected to the lab.
- **Session 3:** started 20:17, in the same chat thread by owner decision. T470s read by PowerShell 20:18–20:24, as the daily user account, then in an elevated window. Read only, except Deviation 2. Sanitised output: `docs/runs/evidence/2026-12-18/t470s-powershell.txt`. The rack was not touched or powered.
- **Raw console files:** one per device in the raw folder. The oob01 file also holds two copies of the core01 session ahead of the oob01 part, from a clipboard paste. Raw files are not edited.
- **Device clocks are not set** (no time source, a Phase 1 deferral). core01 ran about 20 minutes ahead, rtr01 about 18 minutes behind, oob01 showed 1993. Device timestamps in the evidence are approximate.

### 6.2 Evidence rules added

The sanitising rules of the 2026-12-04 run, 6.2, stand. From this session, these are also replaced with `<REMOVED>` before anything is committed, keeping the line itself:

- Type 7 passwords (`password 7 …`). Type 7 is a weak, reversible encoding, not a hash.
- Full serial numbers inside configs and command output, for example `license udi pid … sn …`. They are shortened to the last four characters.
- MAC addresses.
- Any public IP address.

### 6.3 Results

Recorded in the Lab Asset Register v0.3: 6.4, 6.5, 6.6, 6.10, 6.11, 6.12, 6.13 and 6.14. Group 3: register v0.4, 6.15, with the configs and evidence files listed in 5. Group 4: register v0.5, 6.16, and the notes in 6.10. Group 5: register v0.6, 6.12, 6.14 and 6.17.

Certificate bodies are cut from the configs. They are public data, not secrets, and add only length. Startup configs are not stored: each was compared line by line with its running config and matched (header lines and certificate storage aside). The comparison is noted in each evidence file.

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
| PP17: oob01 port 9 to core01 port 48 | Register v0.3, 6.9 (per tag) | CDP on oob01: Gi0/9 neighbour is itc-uvy-core01 Gi1/0/48 | **Confirmed** |
| PP21: rtr01 port 7 to core01 port 46 | Register v0.3, 6.9 (traced) | rtr01 Gi7 and core01 Gi1/0/46 both up, VLAN 30. CDP is off on rtr01 | Consistent |
| core01 model WS-C3850-48P | Device Configuration 1.2, 6.1 | WS-C3850-48P-E | Confirmed |
| Management ACL on core01 Vlan10: MGMT-IN in, MGMT-OUT out, both deny-all | Device Configuration 1.2, 6.1 | MGMT-IN in only. No MGMT-OUT | **Different** (Finding 13) |
| Web server off and vty lines `transport input none` on all three devices | Device Configuration 1.2, 6.1 to 6.3 | rtr01 matches. core01 and oob01: web server on, no `transport input none` | **Different** (Finding 15) |
| rtr01 Gi8 description "WAN to ISP" | Device Configuration 1.2, 6.2 | No description | **Different** (Finding 15) |
| rtr01 internal switch holds VLAN 30 only | Device Configuration 1.2, 6.2 | VLANs 1, 10 "MGMT" and 30. VLAN 10 has no ports | **Different** (Finding 15) |
| A server booting on its own is pressed off with a short press | Decision D5, 2026-12-11 | All four booted; kept running, then forced off with a long press | Not followed (Deviation 1) |
| itc-uvy-dc01 iDRAC: LAN enabled, 10.10.99.2, name `idrac-dc01` | Rack Inventory Verification Run, Finding 2 | Same. Shares LOM1, static, DHCP off | Confirmed, unchanged |
| itc-uvy-esxi02 iDRAC: address 192.168.0.196, name `itc-uvy-idrac-prx-01` | Rack Inventory Verification Run, Finding 3 | Name the same. DHCP on; unused static fields hold 10.0.10.4. The 2026-10-02 address was most likely a DHCP lease (not proven) | **Different** in detail; leftover config confirmed |
| itc-uvy-esxi01 and itc-uvy-esxi02: supply 2 not powered | Rack Inventory Verification Run, Finding 4 | Supply 2 light green on both, and on itc-uvy-ms01 | **Different**: now powered (cords added under CR-0002) |
| itc-uvy-ms01 disk: Samsung 870 EVO 1 TB | Old inventory, in the Rack Inventory Verification Run | "ATA Samsung SSD 870", 1 TB. EVO not shown; firmware prefix points to EVO | Confirmed as far as shown |

### 6.5 Deviations

Group 2: none. Nothing was touched.

**Deviation 1 — the servers were kept running, then forced off.**
All four servers powered on by themselves when PDU-01 was switched on. Decision D5 said: one short press on the front power button, and record it. At 16:51 the owner and Claude agreed to keep them running instead, so that switch link state could confirm the "per tag" cables. That did not work: the switch ports facing the servers are shut down by configuration. At 17:42 the servers were switched off with a long press, which cuts power without an operating-system shutdown.

- **As found:** servers off.
- **As left:** servers off.
- **Risk:** low. The servers hold no data that IHPC depends on, and they are due to be wiped to baseline.
- **What changes:** the decision written beforehand is followed, or changed explicitly and recorded at the time.

**Deviation 2 (Session 3) — a T470s setting was changed during the read.**
At about 20:19 the owner switched off the Windows Update setting "Get the latest updates as soon as they're available". No plan was written first.
- **As found:** on.
- **As left:** off. Kept off: it is the right state for a machine used for privileged access. Security updates are not affected.
- **Risk:** low.
- **What changes:** the same as Deviation 1. Change first, record after is the pattern to stop.

**Planned change 1 (Session 2) — screen power cord put back.**
- **As found** (18:17–18:20, look only): the screen's power inlet holds a Schuko cord, plug end free. The cord labelled "Screen" is in PDU-01-BAR2 outlet 4 (upper PDU, upper bar), screen end free. When the cords were swapped: not recorded (Finding 17).
- **Change:** unplug the Schuko cord from the screen. Plug the cord labelled "Screen" into the screen. Nothing else is touched. The rack is not powered.
- **As left:** screen on PDU-01-BAR2 outlet 4, as in register 6.5. Schuko cord parked in a spare cable bag.
- **Why:** the screen is needed to read the servers (Group 4).
- **Backout:** put the Schuko cord back in the screen.
- **Done at:** about 18:34.

### 6.6 Changes before this session

- The mini-USB console cable moved from itc-uvy-core01 to itc-uvy-oob01 after 2026-10-08. When, and in which session: not in the repository.
- The spare disks were taken off the U30 shelf for photos and put back on 2026-12-11. Recorded in the 2026-12-11 run, 6.9.
- itc-uvy-rtr01: startup config last changed 2026-09-22, 18:09 UTC (device clock). itc-uvy-core01: 2026-09-23, 19:01 UTC (device clock). No record in the repository covers either date (Finding 14).
- itc-uvy-oob01: same configuration as read on 2026-11-27 (Privileged Access Log entry 2). That read was never committed, so this is an owner and Claude recollection, not evidence.

### 6.7 Findings

None of these is fixed in this record. Each becomes a card on the board, or joins an existing one.

**Finding 10 — an unrecorded cable is plugged into itc-uvy-core01 port 40.**
It has no tag. Its loose far end carries a Lenovo RJ45-to-USB-C network adapter. It is probably a test cable from earlier lab iterations. No design or record names it. Any laptop plugged into the adapter would be connected to the core switch.
Evidence: register 6.11.

**Finding 11 — the Privileged Access Log baseline no longer matches the console cables.**
The baseline puts the mini-USB cable on itc-uvy-core01. It is on itc-uvy-oob01. The log has no row for the move. Belongs with the PAL correction rows for entries 3 and 4.
Evidence: register 6.13, claims checked 6.4.

**Finding 12 — no network device asks for any authentication.**
On all three, the console opens without a login and `enable` asks for no password. The vty lines have `login` with no password, so remote login is refused; SSH is enabled by default on core01 and oob01. Belongs to the Backlog card "Console authentication and exec-timeout — all network devices".
Evidence: the three evidence files.

**Finding 13 — the management ACL fix is not applied.**
core01 Vlan10 has MGMT-IN inbound (deny all), and no MGMT-OUT. Device Configuration 1.2 holds the corrected design. This is Finding 1 of the 2026-09-18 validation run, unchanged. Belongs to CR-0004.
Evidence: `configs/network/itc-uvy-core01-running-config.txt`.

**Finding 14 — two saved configuration changes have no record.**
rtr01 was last changed and saved on 2026-09-22, core01 on 2026-09-23 (device clocks, not authoritative). The repository has records for 2026-09-18 and a check on 2026-09-28, but nothing for these dates. What changed is not known.
Evidence: the startup-config headers in the core01 and rtr01 evidence files.

**Finding 15 — the running configs differ from Device Configuration 1.2.**
- core01 and oob01: web server (HTTP and HTTPS) on; vty lines without `transport input none`.
- oob01: Gi0/8 description says "T470".
- rtr01: Gi8 has no description; VLAN 10 "MGMT" exists on its internal switch with no ports.
Belongs with CR-0004 and the card "Phase 1 Document Corrections".
Evidence: `configs/network/`.

**Finding 16 — all three devices are VTP servers with an empty domain.**
core01: version 1, revision 11. oob01: version 1, revision 9. rtr01: version 2, revision 2. The design says nothing about VTP. Belongs to the VTP and spanning-tree Backlog card.
Evidence: `show vtp status` in the three evidence files.

**Finding 17 — the screen's power cord was swapped without a record.**
The cord labelled "Screen" was in PDU-01-BAR2 outlet 4, as the register says, but not in the screen. The screen held a Schuko cord with its plug free. This is why the screen stayed dark at power-on on 2026-12-18. The Schuko cord may be the test cable listed as a spare in register 6.14.
Evidence: Planned change 1 (Session 2), 6.5.

**Finding 18 — the servers' power-on behaviour does not match their setting as read.**
All four are set to return to their last state (Last / Restore Last Power State). They were switched off with a long press at 17:42, before PDU-01 went off at 17:44. Yet most of them started by themselves when PDU-01 came on at 18:43 (owner, uncertain which). Either a long press does not count as "off" for this setting, or the observation is wrong. Not yet explained. Check at the next power-on: note which servers start.
Evidence: register 6.16.

**Finding 19 — the T470s is not yet fit for privileged access.**
- BitLocker is off on C: (fully decrypted). Confirms Finding 2 of the 2026-12-04 run.
- Hyper-V is not enabled (no hypervisor running, no vmms service). Decision D7 needs it for the PAW-01 VM.
- The daily account is a member of the local Administrators group.
- The computer name, T470S, does not follow the `itc-uvy-` pattern.

In order: Windows 11 26H2 release build (not a preview build), Defender and real-time protection on, firewall on for all profiles. Becomes the Backlog card "T470s baseline hardening". BitLocker stays with its own card (decision D8).
Evidence: `docs/runs/evidence/2026-12-18/t470s-powershell.txt`.

### 6.8 Open items

- The items still to survey are listed in the Lab Asset Register, 6.16.
- Far ends marked "per tag": no server cable carries a tag at the server end (R, 18:39, look only). Not confirmed. Not traced by hand (hooks and velcro; owner decision 18:40). Confirm by link state when the ports are enabled under CR-0004.
- Whether itc-uvy-oob01 had a console session on 2026-12-03: still unknown.

### 6.9 End state

Session 3: T470s left as found, except the Windows Update setting (Deviation 2). The rack was not touched.

Session 2: all four servers off (last at 20:01). PDU-01 off at about 20:03. No setting was saved on any server. The screen is now powered from PDU-01-BAR2 outlet 4 (Planned change 1). The Schuko cord is in a spare cable bag. The rack stays forward from the wall.

Group 2: the lab was left as found. Nothing was plugged, unplugged or switched.

Group 3: everything powered off (servers 17:42, PDU-01 17:44). Console cable 2 loose in the rack, both ends free, as found. T470s back on home Wi-Fi at 17:44: Privileged Access Log baseline restored. No configuration was changed on any device. The rack stays forward from the wall.

## 7. Acceptance criteria

- Every part of the session has a time.
- Every deviation states as found, as left and why.
- Every finding names its evidence.
- No full serial number, password, key, MAC address or public IP address appears.

## 8. References

- **Lab Asset Register** (`docs/asset-register.md`) — the results, versions 0.3 to 0.6.
- **Lab Asset Survey Run 2026-12-04** (`docs/runs/2026-12-04-lab-asset-survey.md`) — method, evidence rules, Findings 1 to 3.
- **Lab Asset Survey Run 2026-12-11** (`docs/runs/2026-12-11-lab-asset-survey.md`) — Findings 4 to 9.
- **Rack Inventory Verification Run** (`docs/runs/2026-10-02-rack-inventory-verification.md`) — server hardware and Findings 2 to 4, checked in 6.4.
- **Device Configuration 1.2** (`docs/design/device-configuration.md`) — the design checked in 6.4.
- **2026-09-18 validation run** (`docs/runs/2026-09-18-phase1-validation-run.md`) — Finding 1, the ACL direction.
- **Privileged Access Log** (`docs/runs/privileged-access-log.md`) — the baseline checked in 6.4.
- **Physical Port Map** (`docs/design/physical-port-map.md`) — claims checked in 6.4.
- **Operational Change Procedure** — record versus change.
