# CR-0007 dc01 baseline — plans and records the reset of itc-uvy-dc01 to a known, clean state before Phase 2.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2026-12-25 · **Owner:** Ioannis Mintzivyris

## 2. Overview

itc-uvy-dc01 becomes the first domain controller in Phase 2. It still carries settings from before this project.

This change resets its BIOS (the server's start-up settings) and its iDRAC (Dell's management chip, which can control the server on its own). It then turns the iDRAC's network access off. The work is done at the rack, with screen and keyboard. No network port is opened and no cable is moved.

## 3. Scope

### In scope

- itc-uvy-dc01: BIOS settings to default, and the clock set.
- itc-uvy-dc01: iDRAC to factory default, a new password, and network access off.

### Out of scope

- The other three servers. Each gets its own change record before its first use.
- The disk, the RAID controller and any operating system. They belong to the Phase 2 build.
- Firmware updates.
- Repairs to itc-uvy-ms01 and itc-uvy-esxi01. itc-uvy-ms01 is only read here (Part C), to prepare them.
- Opening itc-uvy-core01 Gi1/0/10, the switch port of this server.

## 4. Dependencies

- **Segmentation Design** (Approved 1.1), 6.3 — the iDRAC network access is off before the switch port is opened.
- **Operational Change Procedure** (Approved 1.2) — the process this change follows.
- **Lab Asset Register** (Approved 1.0), 6.16 — the iDRAC settings as last read.
- **Rack Inventory Verification Run** (2026-10-02), 6.2 — the hardware and firmware of this server.

## 5. Deliverables

- itc-uvy-dc01 with default BIOS settings and a correct clock.
- An iDRAC with a new password and no network access.
- A completed Outcome and Post-implementation review in this record.
- The register row for itc-uvy-dc01 updated.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0007 |
| Type | Normal |
| Priority | P3. Impact high: a management controller could answer on the Servers segment. Urgency low: the switch port is shut. |
| Devices affected | itc-uvy-dc01 |
| Date raised | 2026-12-25 |
| Planned date | The first rack session after plan approval. The actual date goes in the Outcome. |
| Privileged Access Log entry | None. The work uses the rack's own screen and keyboard. PAW-01 is not connected, so no session starts under the log's rule 6.1. |

### 6.2 Reason

- The iDRAC still has an address and a name from before this project (Rack Inventory Verification Run, Finding 2).
- It shares the first network port with the server. That port belongs to the Servers segment, where no controller may answer (Segmentation Design, 6.3).
- A domain controller starts from a state that is known, not inherited.
- Board card: "Reset All Servers to Baseline (normal change)".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| The reset turns the iDRAC network on, with Dell's published default password | High | Expected. Nothing can reach it, because the switch port is shut. The password is changed and the network turned off in the same session (B3, B4). |
| The new password is typed wrong or lost | Medium | The iDRAC is locked. Recovery: reset it again from the same menu (6.6). |
| The keyboard gives other characters than expected | Medium | The setup screens may use the US layout. The password uses letters and digits only. |
| The wrong server is reset | Low | The model and the service tag are read on screen first (A3). |
| Another server starts by itself | High | itc-uvy-ms01 did on 2026-12-22 and 2026-12-23. It is switched off at once (A2). |
| The clock is lost without power | Unknown | itc-uvy-ms01 loses its clock, and itc-uvy-esxi01 shows a low battery warning (owner statement). The itc-uvy-dc01 clock is read before any change (A4). |
| The iDRAC licence is lost | Low | The licence is Express, the basic level, and the network is turned off. Nothing in this project needs it. |
| The server does not start with default settings | Low | See 6.6. |

No service stops working. The server has no role.

### 6.4 Before state

- **iDRAC:** Lab Asset Register, 6.16. Network on, static address 10.10.99.2, name `idrac-dc01`.
- **BIOS:** version 2.20.0. The settings are not recorded. They are photographed in A5.
- **Switch port:** itc-uvy-core01 Gi1/0/10 is shut (`configs/network/`).
- **Disk:** one 600 GB SAS disk, not touched.

Photos can show the service tag and MAC addresses. They stay outside the repository.

### 6.5 Steps

**STOP means:** change nothing more, note what is on the screen, and go to 6.6.

Menu names can differ a little from the screen. If a menu is not found, STOP and ask. Do not try other menus.

#### Preparation

| # | Do | Expect | If not |
|---|---|---|---|
| P1 | Choose the new iDRAC password: 16 to 20 characters, letters A–Z and a–z and digits only. Store it where you keep the lab passwords. | It is stored before the work starts. It is never in the chat, a photo or the repository. | STOP |
| P2 | Look at the cords behind the rack. Touch nothing. | No cord is taut. | STOP |
| P3 | Write down when the rack last lost power: ________ | — | — |

#### Part A — Power on and before state

| # | Do | Expect | If not |
|---|---|---|---|
| A1 | Set the KVM switch (one screen and keyboard for all servers) to PC1. Switch on PDU-01, the upper power unit on the left side of the rack. Time: ________ | The screen is on. | STOP |
| A2 | Switch off every other server that starts, with a short press. | Only itc-uvy-dc01 is used. | — |
| A3 | Press the power button of itc-uvy-dc01, the tower at the bottom of the rack. Press F2 during start-up. | System Setup opens. It shows PowerEdge T330 and a service tag ending MYQ2. | Another model or tag, or a password is asked for: STOP |
| A4 | **Before any change,** read the BIOS date and time. Write it: ____________ The real time: ________ | Correct within a few minutes. The battery works. | Wrong: the battery is weak, or the clock was never set. Note it and go on. B5 sets it. |
| A5 | Photograph the BIOS settings pages and the iDRAC network page. Change nothing. | The before state is saved. | — |
| A6 | Look at the network lights on LAN port 1, at the back of itc-uvy-dc01. | No link light. The switch port is shut. | A link light: STOP |

#### Part B — Reset

| # | Do | Expect | If not |
|---|---|---|---|
| B1 | In System BIOS, choose **Default** and confirm. Then choose **Finish** and save. Let the server restart. Press F2 again. | System Setup opens. | It does not start: 6.6 |
| B2 | Open iDRAC Settings. Choose **Reset iDRAC configurations to defaults** and confirm. **Point of no return.** Wait 5 minutes. Restart the server and press F2. | iDRAC Settings opens. The old address 10.10.99.2 is gone. | Still the old address: wait 5 minutes and look again. Then STOP |
| B3 | In iDRAC Settings, open **User Configuration**. Type the new password for the user `root`. | It is accepted. | STOP, but do B4 first |
| B4 | In iDRAC Settings, open **Network**. Set **Enable NIC** to **Disabled**. Choose Back, then **Finish**, and save. | It is saved. | STOP. The switch port stays shut. |
| B5 | In System BIOS, open the date and time. Set today's date and Swedish time. Windows reads this clock as local time. | The correct time is shown. | STOP |
| B6 | Write down the **Boot Mode** (BIOS or UEFI). Change nothing. The Phase 2 build decides it. | ____________ | — |
| B7 | Save and exit. Restart, press F2, and do checks 1 to 4 in 6.7. | All pass. | STOP |

#### Part C — Read itc-uvy-ms01, then power off

This part only reads. It prepares the repair of itc-uvy-ms01.

| # | Do | Expect | If not |
|---|---|---|---|
| C1 | Switch off itc-uvy-dc01. Set the KVM switch to PC2. | itc-uvy-dc01 is off. | — |
| C2 | Switch on itc-uvy-ms01. Press F9 during start-up. Read the date and time. Write it: ____________ | — | A wrong date: straight to the repair (CR-0008). No more tests. |
| C3 | Find the memory information. Photograph the list of slots and sizes. Change nothing, and leave without saving. | Every module is listed, with its slot and size. | Not found: note it and go on. |
| C4 | Switch off itc-uvy-ms01. Then switch off PDU-01. Time: ________ | The rack is off. | — |

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5, or any doubt about which server is on the screen.

| Situation | Backout |
|---|---|
| Before B1 | Leave System Setup without saving. Nothing has changed. |
| After B1, before B2 | Set the BIOS values back from the photos in A5. |
| After B2 | **No way back to the old iDRAC state.** Its old password is not known. The old address can be typed in again, but it is not wanted. Go forward: repeat B2 to B4. |
| The new password does not work | Repeat B2 to B4. The menu needs no iDRAC password. |
| The server does not start after B1 | Switch it off and leave it off. Opening the case is a new change. |

In every case, itc-uvy-core01 Gi1/0/10 stays shut until check 3 has passed.

### 6.7 Verification

| # | Check | Expected |
|---|---|---|
| 1 | iDRAC Settings, Network: the address | Not 10.10.99.2 |
| 2 | iDRAC Settings, Network: the name | Not `idrac-dc01` |
| 3 | iDRAC Settings, Network: Enable NIC | Disabled |
| 4 | BIOS date and time | Correct within 2 minutes |

The first normal start afterwards shows whether the clock holds. No waiting test is done. A wrong clock then becomes a new card.

Before itc-uvy-core01 Gi1/0/10 is opened, Enable NIC is read once more. That check belongs to the change that opens the port.

**Not tested:** whether the new password works. With the network off, there is nothing to log in to.

### 6.8 Outcome

Added 2026-12-25.

**Result: completed.** The BIOS and the iDRAC of itc-uvy-dc01 were reset, the iDRAC has a new password, and its network access is off. No network port was opened and no cable was moved. itc-uvy-ms01 was only read.

| Item | Time |
|---|---|
| Plan approved (PR #46) | Before 15:28 |
| Rack last without power | From the end of the last session, about 00:44 on 2026-12-24 (owner statement and Privileged Access Log entry 10). About 39 hours |
| PDU-01 on | 15:45 |
| BIOS defaults saved | 16:15 |
| iDRAC reset started (point of no return) | 16:18 |
| iDRAC reset reported complete | By 16:25 |
| New password and network setting saved | 16:35 |
| itc-uvy-dc01 off | 16:43 |
| itc-uvy-ms01 off | 17:01 |
| PDU-01 off | 17:02 |

**Verification results**, read after a restart

| # | Result |
|---|---|
| 1 | PASS. 192.168.0.120, the factory default. |
| 2 | PASS. The factory default name: `idrac-` and the service tag, ending MYQ2. |
| 3 | PASS. Disabled. |
| 4 | PASS. The server showed 16:43:49 when the real time was 16:42:30. It is 1 minute 19 seconds fast. |

**What was read on itc-uvy-dc01**

- A4: the date was right and the clock was 8 hours behind (07:57 against 15:58). The minutes matched, so the battery kept the clock for about 39 hours. The clock was most likely set for another time zone.
- A5: the iDRAC was also set to VLAN 99, which the register did not show. After the reset, VLAN tagging is off.
- A6: no link light on LAN port 1.
- B6: Boot Mode is **BIOS**. Before the reset it was UEFI.
- Before the reset, Secure Boot (only signed software may start the server) was disabled, and the TPM (a security chip) was version 1.2 and off. Neither was read again after the reset.

**For the Phase 2 build:** set Boot Mode to UEFI before Windows is installed. Decide on Secure Boot and the TPM at the same time.

**What was read on itc-uvy-ms01 (Part C, for CR-0008)**

- C2: the clock showed 2001-01-01 01:03 at 16:50, about 65 minutes after PDU-01 was switched on. It started from zero. The "default configured" message appeared again.
- The start-up screen showed three errors: 207 and 295 for Processor 1, DIMM 12, and 266 (stored settings corrupt, defaults loaded). Code 266 was not recorded before.
- C3: eight identical 32 GB modules, HP part number 752372-081. Both processors have slots 1, 4, 9 and 12 filled. All other slots are empty.
- For CR-0008, step C5: slots 10 and 11 of Processor 1 are empty, so no other module moves. The memory should then be 224 GB.

**Departures from the steps**

1. A1: PDU-01 was switched on before the KVM switch was set to PC1. The KVM switch has no power of its own. It is fed over USB from the servers (Lab Asset Register, 6.6). No effect.
2. A5: the photos were also sent to the project chat. They show the full service tag and the iDRAC MAC address. Neither is in the repository.

**Evidence:** photos of the screens, held outside the repository. These have no photo and are owner statements: P1 to P3, A1 to A3, A6, B3, B5, B6, C1 and C4, and the messages that the settings were saved.

### 6.9 Post-implementation review

Added 2026-12-25.

- **Did it achieve its reason?** Yes. itc-uvy-dc01 starts from a known state, and its iDRAC network access is off. The board card stays open for the other three servers.
- **What went well:**
  - One action per message, with a check after each.
  - The restart was confirmed before the point of no return.
  - Part C answered the open question in CR-0008 before the server is opened.
- **What changes next time:**
  - Power first, then the KVM switch. CR-0011, step 1, has the same wrong order and is corrected before its approval.
  - The plan lists every BIOS page and sub-page to photograph. Four were missed at first.
  - The plan says what to answer when a menu asks to save changes.
- **Still open:** the new password is not tested. See 6.7.

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every check in 6.7 has a result.
- itc-uvy-core01 Gi1/0/10 was not opened.
- No password, full service tag or MAC address appears in this record.
- The register shows the new state of itc-uvy-dc01.
- The Outcome states completed, backed out or failed, and names every departure from the steps.

## 8. References

- **Segmentation Design** — the rule for this iDRAC, 6.3.
- **Lab Asset Register** — 6.7 for the KVM ports, 6.10 for the network ports, 6.16 for the iDRAC settings.
- **Rack Inventory Verification Run (2026-10-02)** — hardware and firmware, and Finding 2.
- **Phase 1 Internet Tests Run (2026-12-23)** — the clock lost by itc-uvy-ms01, Finding 1.
- **Operational Change Procedure** — the change process.
- **Privileged Access Log** — 6.1, what counts as a session.
- **iDRAC8 User's Guide 2.70.70.70** (dell.com) — resetting the iDRAC from the setup screens.
