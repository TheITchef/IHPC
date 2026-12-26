# CR-0011 ms01 baseline — plans and records a known, clean state for the HPE server.

**Status:** Approved · **Version:** 1.0 · **Last updated:** 2026-12-26 · **Owner:** Ioannis Mintzivyris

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

| # | Check | Expected |
|---|---|---|
| 1 | iLO users | Only `Administrator` |
| 2 | iLO network adapter | OFF |
| 3 | iLO name | `itc-uvy-ms01-ilo` |
| 4 | Time Format | Local Time |
| 5 | Date and time | Correct within 2 minutes |

The first normal start afterwards shows whether the clock holds. No waiting test is done. A wrong clock then becomes a new card.

Before itc-uvy-oob01 Gi0/3 is opened, the iLO network adapter setting is read once more.

**Not tested:** whether the new password works. With the network off, there is nothing to log in to.

### 6.8 Outcome

*Added after the work.*

### 6.9 Post-implementation review

*Added after the work.*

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
