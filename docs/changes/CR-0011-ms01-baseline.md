# CR-0011 ms01 baseline — plans and records a known, clean state for the HPE server.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2026-12-26 · **Owner:** Ioannis Mintzivyris

## 2. Overview

itc-uvy-ms01 will run Microsoft services, including the second domain controller. This change resets its BIOS and cleans up its iLO (HPE's management chip): known users only, a new password, the right name, and the network off.

**The iLO is not reset to factory defaults.** HPE states that this clears all user and licence data. This iLO has an Advanced licence.

## 3. Scope

### In scope

- BIOS settings to manufacturing defaults, and the clock set.
- iLO: only the `Administrator` user, a new password, and network access off.
- The iLO name is read, set to `itc-uvy-ms01-ilo`, and put in the register.

### Out of scope

- An iLO factory reset, until the licence key is saved.
- The disk, and the old Windows partition on it.
- The blank serial number and product number in the BIOS (Rack Inventory Verification Run, Finding 5).
- Firmware updates, and opening itc-uvy-oob01 Gi0/3.

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.2) — the process this change follows.
- **CR-0008** (completed 2026-12-25) — the repair of this server.
- **Lab Asset Register** (Approved 1.4), 6.16 — the state of this server.

## 5. Deliverables

- itc-uvy-ms01 with default settings and a correct clock.
- An iLO with one known user and no network access.
- The register updated.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0011 |
| Type | Normal |
| Priority | P3. Impact high: a management chip controls the whole server. Urgency low: the switch port is shut. |
| Devices affected | itc-uvy-ms01 |
| Date raised | 2026-12-25 |
| Planned date | 2026-12-26. The actual time goes in the Outcome. |
| Privileged Access Log entry | None. PAW-01 is not connected, so no session starts under the log's rule 6.1. |

### 6.2 Reason

- Every server starts from a known baseline (agreed 2026-10-08).
- Nothing is installed on this server before it is at baseline.
- Board card: "Reset All Servers to Baseline (normal change)".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| Factory reset is chosen by mistake in the iLO menu | Low | The licence is lost. The step says which menu **not** to open. |
| The wrong BIOS reset is chosen | Medium | There are two. Only **Restore Default Manufacturing Settings** also deletes the old boot entries. Step 3 names it. |
| The old Windows starts from the disk, because F9 was missed | Medium | Hold the power button until the server is off, and start again. |
| Error 312 (Smart Storage Battery) comes back | Unknown | Seen once on 2026-12-25. It does not stop this change. It is noted, and becomes a new card. |
| The keyboard stops working after a restart | Medium | It did in CR-0010. Say it first. Then swap the keyboard and mouse plugs on the KVM switch, and note it. |
| The new password is typed wrong or lost | Medium | It can be set again from the same screen. |
| The keyboard gives other characters than expected | Medium | Letters and digits only. |
| The iLO asks for its old password | Low | STOP. The old password is not known, and the way in is a new decision. |

No service stops working.

### 6.4 Before state

- Register, 6.16.
- BIOS and iLO pages: photographed in step 2. Photos stay outside the repository.
- itc-uvy-oob01 Gi0/3 is shut (`configs/network/`).

### 6.5 Steps

**STOP means:** change nothing more, note what you see, and go to 6.6.

**Preparation:** choose the new iLO password, 16 to 20 characters, letters and digits only. Store it where you keep the lab passwords.

| # | Do | Expect | If not |
|---|---|---|---|
| 1 | Switch on PDU-01, the upper power unit on the left side of the rack. Time: ________ Any server can start by itself: switch off every server except itc-uvy-ms01 (U12). Then set the KVM switch to PC2. Start itc-uvy-ms01 with its power button, or restart it if it is already running. Watch for error 312: yes / no. Press F9. Write its date and time: ____________ | System Utilities opens and shows ProLiant DL360 Gen9. The date is right. | The date is years wrong: the repair did not work, STOP. A small difference: note it and go on. Error 312: note it and go on. Another model, or a password is asked for: STOP |
| 2 | Photograph every page and sub-page of BIOS/Platform Configuration, and the iLO 4 Configuration Utility pages. Do not send a photo that shows the licence key to the chat. Write the **Boot Mode**: ____________ **Automatic Power-On**: ____________ **iLO name**: ____________ If the licence key is shown, store it with the passwords. | The before state is saved. | — |
| 3 | In BIOS/Platform Configuration, open System Default Options. Choose **Restore Default Manufacturing Settings** and confirm. **Point of no return for the old boot entries.** Restart and press F9. | System Utilities opens. | 6.6 |
| 4 | Open System Configuration, **iLO 4 Configuration Utility**, User Management, Edit/Remove User. Delete every user except `Administrator`. Set its new password. Save with F10. **Do not open "Set to factory defaults".** | One user is left. | No `Administrator` user: STOP before deleting anything |
| 5 | In the same utility, open Network Options. First set the DNS Name to `itc-uvy-ms01-ilo`, and read it back from the screen. Then set the Network Interface Adapter to **OFF**. Save with F10. The iLO restarts, and its menu stays closed until the server is restarted. | It is saved. | The name cannot be changed: note it and go on. The adapter cannot be set to OFF: STOP |
| 6 | In BIOS/Platform Configuration, open Date and Time. Set **Time Format** to **Local Time**, and Daylight Savings Time to Disabled. Then set the date and Swedish time. The order is month, day, year, and the clock is 24-hour. Read them back, and save with F10. | Correct. | STOP |
| 7 | Restart, press F9, and do checks 1 to 5. Write the **Boot Mode** again: ____________ **Automatic Power-On**: ____________ Change neither. The build decides them. Error 312: yes / no. Switch the server off, then PDU-01. Time: ________ | All pass. | STOP |

**Why Local Time:** Windows reads this clock as local time. Until now the clock held Swedish time but was labelled UTC. Windows handles summer time itself, so the BIOS setting is off.

**Later use of Ubuntu on this server:** Ubuntu reads this clock as UTC, one hour behind Swedish winter time. Check the clock before such a session.

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5.

| Situation | Backout |
|---|---|
| Before step 3 | Leave without saving. |
| After step 3 | Set the BIOS values back from the photos. The old boot entries are gone. They are not wanted. |
| After step 4 | **Point of no return for users and password.** The old passwords are not known. Go forward with the new one. |
| After step 5 | Set the network adapter back to ON. It is not wanted. |
| The server does not start | Switch it off and leave it off. |

### 6.7 Verification

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | iLO users | Only `Administrator` | PASS |
| 2 | iLO network adapter | OFF | PASS |
| 3 | iLO name | `itc-uvy-ms01-ilo` | Not verified |
| 4 | Time Format | Local Time | PASS |
| 5 | Date and time | Correct within 2 minutes | PASS |

The first normal start afterwards shows whether the clock holds. No waiting test is done. A wrong clock then becomes a new card.

Before itc-uvy-oob01 Gi0/3 is opened, the iLO network adapter setting is read once more.

**Not tested:** whether the new password works. With the network off, there is nothing to log in to.

### 6.8 Outcome

Added 2026-12-26.

**Result: completed.** The BIOS of itc-uvy-ms01 is at its manufacturing defaults, and its clock is right and set to Local Time. The iLO has one user, a new password and no network access. The iLO was not reset to factory defaults, and no switch port was opened. Four of the five checks passed. Check 3, the iLO name, could not be read.

| Item | Time (2026-12-26) |
|---|---|
| Plan approved (comment on PR #50, commit dcdfc06) | 01:38 |
| PDU-01 on | 01:40 |
| itc-uvy-esxi01 and itc-uvy-esxi02, which had started by themselves, switched off | By 01:42 |
| itc-uvy-ms01: System Utilities open | 01:46 |
| BIOS reset saved (point of no return) | 01:57 |
| System Utilities open again | By 02:01 |
| Old iLO user deleted | By 02:04 |
| New iLO password saved | 02:07 |
| iLO name and network setting saved | 02:10 |
| Clock set to Local Time | 02:13 |
| Restarted, System Utilities open | By 02:16 |
| Checks read | 02:17 to 02:20 |
| itc-uvy-ms01 off | 02:21 |
| PDU-01 off | 02:22 |

**Verification results**, read after a restart

| # | Result |
|---|---|
| 1 | PASS. Only `Administrator`. |
| 2 | PASS. OFF. |
| 3 | **Not verified.** The page hides the name while the adapter is OFF. The right name was on the screen before the adapter was set to OFF and saved. That does not prove that the name was saved. |
| 4 | PASS. Local Time. |
| 5 | PASS. 33 seconds behind. |

**What was read**

| Item | Before | After |
|---|---|---|
| Clock | 23 seconds behind, the same as at 22:00 on 2026-12-25 | 33 seconds behind |
| Time Format, Time Zone | UTC, UTC-00:00 | Local Time, unspecified |
| Boot Mode | UEFI | UEFI |
| UEFI boot order | USB, disk, LOM1 network boot (IPv4, IPv6) | The same |
| Automatic Power-On | Restore Last Power State | Restore Last Power State |
| Secure Boot | Disabled | Not read again |
| iLO users | `Administrator` and `itchef-admin` | `Administrator` |
| iLO name | `itc-uvy-ms-01` | Check 3 |
| iLO network | On, DHCP on, no IPv4 address | OFF |

- **Error 312 did not come back** at any of the three starts. Its cause is still not known.
- **The server has no TPM** (a security chip that disk encryption normally uses). This was not known before.
- After the reset the server showed message 269: the defaults were restored on the user's request. This is expected.
- iLO Advanced was still ticked on the start-up screen after the BIOS reset.
- The boot list held only standard entries, before and after. There were no old entries to delete.
- `itchef-admin` was an old account of the owner.
- itc-uvy-esxi01 and itc-uvy-esxi02 started by themselves when PDU-01 was switched on. Both had been switched off before the power was cut, and both are set to Last. They should have stayed off, as they did at 23:42 on 2026-12-25. The cause is not known.

**Departures from the steps**

1. Step 2: photos were taken of the start-up, clock, boot, security, power-on, serial console, asset and advanced pages. For the other BIOS pages it is not confirmed. The round was stopped because it had little value: the settings had already gone to their defaults on 2026-12-25, when the battery was changed. Response: continue.
2. Step 2: of the iLO pages, only Network Options was photographed before the reset. The user list was photographed in step 4, before anything was deleted. The licence key was not looked for.
3. Step 6: the Time Zone was first set to UTC+01:00, with Time Format still on UTC. The clock chip would then have held UTC, and Windows would have started one hour behind. This was seen in a photo and corrected before the restart.
4. Check 3 cannot be read in the state this change ends in. This is a fault in the plan. Response: continue, and leave the adapter OFF.
5. Photos were also sent to the project chat. Some show the iLO's MAC address and its IPv6 address. Neither is in the repository.

**Evidence:** photos of the screens, held outside the repository. The phone's file names are one hour behind the times in this record. These have no photo and are owner statements: the approval comment, how the servers started, the password, that no error appeared at the last start, that the name was hidden once the adapter was OFF, and the times of PDU-01 and the switch-offs.

### 6.9 Post-implementation review

Added 2026-12-26.

- **Did it achieve its reason?** Yes. itc-uvy-ms01 starts from a known baseline. It was the last of the four servers.
- **What went well:**
  - The plan named the exact BIOS reset. The menu has two, with almost the same name.
  - The list of users was read before one was deleted.
  - A photo before saving showed the wrong Time Format.
- **What changes next time:**
  - A check is only planned if the final state can show it. A name is saved and read back first, and the network is turned off after that.
  - Before a reset, only the pages that matter for the way back are photographed.
- **Still open, before itc-uvy-oob01 Gi0/3 is opened:**
  - Read the network adapter setting once more.
  - Read the iLO name.
  - Test the new password.
  - Read the permissions of `Administrator`. They were not looked at.
- **For the build of this server:** plan disk encryption without a TPM, and decide on Secure Boot.

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every check in 6.7 has a result.
- The Outcome names every departure from the steps.
- The iLO was not reset to factory defaults.
- No switch port was opened.
- No password, licence key, full serial number or MAC address appears in this record.

## 8. References

- **Lab Asset Register** — 6.7 and 6.16.
- **CR-0008** — the repair.
- **HPE UEFI System Utilities User Guide, ProLiant Gen9** — the iLO 4 Configuration Utility.
