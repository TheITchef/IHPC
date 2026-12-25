# CR-0010 esxi02 and esxi01 baseline — plans and records a known, clean state for both Dell R620 servers.

**Status:** Approved · **Version:** 1.0 · **Last updated:** 2026-12-25 · **Owner:** Ioannis Mintzivyris

## 2. Overview

Both servers still carry settings from before this project. This change resets their BIOS (start-up settings). On the iDRAC (Dell's management chip) it sets a new password and turns the network off, by hand.

**The iDRAC is not reset to factory defaults.** Both have an Enterprise licence. Owners of the same model report that a reset deleted it, and there is no saved copy.

One record covers both servers, because the model and the steps are the same. Each server has its own part and its own results.

## 3. Scope

### In scope

- BIOS settings to default, and the clock set, on both servers.
- iDRAC on both servers: a new password for `root`, and network access off.
- itc-uvy-esxi02: the old iDRAC name replaced.

### Out of scope

- An iDRAC factory reset, until the licence files are saved.
- Disks, RAID controllers and operating systems.
- Firmware updates.
- Opening itc-uvy-oob01 Gi0/1 or Gi0/2.

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.2) — the process this change follows.
- **Lab Asset Register** (Approved 1.3), 6.16 — the iDRAC settings as last read.
- **Rack Inventory Verification Run** (2026-10-02), 6.2 — hardware and licences.
- **CR-0008** (completed 2026-12-25) — the new battery in itc-uvy-esxi01.

## 5. Deliverables

- Both servers with default BIOS settings and a correct clock.
- Both iDRACs with a new password and no network access.
- The register updated.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0010 |
| Type | Normal |
| Priority | P3. Impact high: a management chip controls the whole server. Urgency low: the switch ports are shut. |
| Devices affected | itc-uvy-esxi02, itc-uvy-esxi01 |
| Date raised | 2026-12-25 |
| Planned date | Part A: any rack session after CR-0007. Part B: after CR-0008. |
| Privileged Access Log entry | None. PAW-01 is not connected, so no session starts under the log's rule 6.1. |

### 6.2 Reason

- Every server starts from a known baseline (agreed 2026-10-08).
- The itc-uvy-esxi02 iDRAC still has a name and an address from before this project (register, 6.16).
- Board card: "Reset All Servers to Baseline (normal change)".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| The new password is typed wrong or lost | Medium | It can be set again from the same screen, without the old one. |
| The keyboard gives other characters than expected | Medium | The setup screens may use the US layout. Letters and digits only. |
| Factory reset is chosen by mistake | Low | The licence could be lost. The step says which menu **not** to open. |
| The wrong server is changed | Medium | Both are the same model. The service tag is read first. |
| Old user accounts stay on the iDRAC | Unknown | The F2 screen shows only one user. The full list is checked before Gi0/1 or Gi0/2 is opened. Until then nothing can reach the iDRAC. |

No service stops working.

### 6.4 Before state

- Register, 6.16, for the iDRAC settings.
- BIOS settings: photographed in step 2. Photos stay outside the repository.
- itc-uvy-oob01 Gi0/1 and Gi0/2 are shut (`configs/network/`).

### 6.5 Steps

**STOP means:** change nothing more, note what you see, and go to 6.6.

**Preparation:** choose one new password for each iDRAC, 16 to 20 characters, letters and digits only. Store them where you keep the lab passwords. Never in the chat, a photo or the repository.

| | Part A: itc-uvy-esxi02 | Part B: itc-uvy-esxi01 |
|---|---|---|
| Rack position | U13 | U14 |
| KVM port | PC4 | PC3 |
| Service tag ends in | 18X1 | L5Y1 |
| Before it starts | — | Battery replaced (CR-0008, done) |

Do all steps on one server. Then do them all on the other.

| # | Do | Expect | If not |
|---|---|---|---|
| 1 | Switch on PDU-01, the upper power unit on the left side of the rack. Any server can start by itself: switch off every server except this one. Start this server, or restart it if it is already running, and press F2. Write its date and time: ____________ | PowerEdge R620, and the service tag ending from the table. | Another tag, or a password is asked for: STOP. A wrong date or time: note it, with the real time, and go on. Step 6 sets it. |
| 2 | Photograph every page and sub-page of System BIOS, and the iDRAC network page. Write down the **Boot Mode**: ____________ | The before state is saved. | — |
| 3 | In System BIOS, choose **Default** and confirm. Choose **Finish**, and answer **Yes** when it asks to save. Restart and press F2. | System Setup opens. | 6.6 |
| 4 | In iDRAC Settings, open **User Configuration**. Type the new password for `root`. **Do not open "Reset iDRAC configurations to defaults".** | It is accepted. | STOP, but do step 5 first |
| 5 | In iDRAC Settings, open **Network**. Only on itc-uvy-esxi02: first set the iDRAC name to `itc-uvy-esxi02-idrac`. Then set **Enable NIC** to **Disabled**. | It is saved. | The name cannot be changed: note it and go on. The NIC cannot be disabled: STOP |
| 6 | Set the BIOS date and Swedish time. | Correct. | STOP |
| 7 | Save, restart, press F2, and do checks 1 to 3. Write down the **Boot Mode** again: ____________ Write down **AC Power Recovery**: ____________ Change nothing. The build decides it. Switch the server off. | All pass. | STOP |

When the last server is done, switch off PDU-01. Time: ________

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5, or any doubt about which server is on the screen.

| Situation | Backout |
|---|---|
| Before step 3 | Leave System Setup without saving. |
| After step 3 | Set the BIOS values back from the photos. |
| After step 4 | **Point of no return for the password.** The old one is not known. Set the new one again if needed. |
| After step 5 | Set Enable NIC back to Enabled. It is not wanted. |
| The server does not start | Switch it off and leave it off. Opening it is a new change. |

### 6.7 Verification

| # | Check | Expected | esxi02 | esxi01 |
|---|---|---|---|---|
| 1 | iDRAC Settings, Network: Enable NIC | Disabled | | |
| 2 | iDRAC name | esxi02: `itc-uvy-esxi02-idrac`. esxi01: unchanged | | |
| 3 | BIOS date and time | Correct within 2 minutes | | |

The first normal start afterwards shows whether the clock holds. No waiting test is done. A wrong clock then becomes a new card.

Before itc-uvy-oob01 Gi0/1 or Gi0/2 is opened, Enable NIC is read once more.

**Left as it is:** the old address fields of the itc-uvy-esxi02 iDRAC (DHCP on, 10.0.10.4). With the network off they do nothing. The change that opens Gi0/2 sets the right address.

**Not tested:** the new password, and whether other user accounts exist. Both are checked before the switch ports are opened.

### 6.8 Outcome

*Added after the work.*

### 6.9 Post-implementation review

*Added after the work.*

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every check in 6.7 has a result.
- The Outcome names every departure from the steps.
- No iDRAC was reset to factory defaults.
- No switch port was opened.
- No password, full service tag or MAC address appears in this record.

## 8. References

- **Lab Asset Register** — 6.7 and 6.16.
- **CR-0007** — the same work on itc-uvy-dc01.
- **iDRAC 7/8 User's Guide** (dell.com) — the iDRAC Settings screens.
