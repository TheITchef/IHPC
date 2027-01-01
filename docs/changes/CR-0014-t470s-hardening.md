# CR-0014 T470s hardening — plans and records how the admin laptop is made safe before the domain is created.

**Status:** Approved · **Version:** 1.2 · **Last updated:** 2027-01-01 · **Owner:** Ioannis Mintzivyris

## 2. Overview

The T470s is the lab's only computer. Soon it will administer a domain. Today its disk is not encrypted, and the account used for mail and web is also an administrator.

This change encrypts the disk, separates daily work from administration, gives the laptop a lab name, and makes a second copy of the raw evidence. It also records the access rules that follow from having one computer.

## 3. Scope

### In scope

- BitLocker (Windows disk encryption) on the laptop's disk.
- A new administrator account, and the daily account as a standard user.
- The computer name.
- The second copy of the raw evidence (`C:\IHPC-raw`).
- The access rules for the Privileged Access Log, version 1.1.
- The home Wi-Fi as a public network in Windows.

### Out of scope

- PAW-01, the virtual machine on this laptop. Its hardening is Phase 3.
- The TPM firmware (6.3, decision 9).
- Encryption of itc-uvy-dc01 (CR-0012).
- The private files on the ST750 disk.

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.4) — the process. Its scope excludes the T470s today. See 6.3, decision 1.
- **Privileged Access Log** (Approved 1.0) — the rules that version 1.1 replaces.
- **CR-0012 dc01 build** (Draft) — waits for this change before the domain is created.

## 5. Deliverables

- The laptop in the state described in 6.9.
- Before the card closes, these documents are corrected:
  - Privileged Access Log 1.1: the new rules, the baseline, the two names, and a correction row for entry 12.
  - Operational Change Procedure: the scope line for the T470s, and the break-glass text in 6.7.
  - Validation and Handover 6.8 and 6.9.2: the names and the open items.
  - Lab Asset Register: the computer name, the USB stick, Docker Desktop, and the ST750 out of the lab.
  - The board: the backup disk on the card "AD redundancy - DC02 and backup, no RAID1".
- The whole repository is searched for the old state before this list is called complete.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0014 |
| Type | Normal |
| Priority | P3. Impact high: this laptop reaches the management segment. Urgency low: no domain exists yet. |
| Devices affected | T470s (new name: itc-uvy-ws01) |
| Date raised | 2027-01-01 |
| Planned date | Not set. After plan approval. |
| Privileged Access Log entry | None. No cable connects the laptop to the lab. |

### 6.2 Reason

- Raw evidence with password hashes is on a disk that anyone who takes the laptop can read (Lab Asset Survey Run 2026-12-04, Finding 2).
- The daily account is an administrator (Lab Asset Survey Run 2026-12-18, Finding 19).
- The raw evidence has one copy (Lab Asset Survey Run 2026-12-04, Finding 3).
- Board card: "T470s hardening and access rules".

### 6.3 Decisions

All were made by the owner on 2027-01-01.

| # | Question | Decision |
|---|---|---|
| 1 | Does the T470s need change records? | Yes, for encryption, administrator accounts, computer name and firmware. No, for everyday use: updates, apps and normal settings. |
| 2 | How is the disk unlocked at start? | By the TPM (a security chip that holds the key) together with a PIN of at least 8 digits. The whole disk is encrypted. The fingerprint stays for the Windows login only. |
| 3 | Where is the recovery key kept? | On paper with the lab passwords, and in the owner's Microsoft account. Never in the repository, in the chat, or only on the laptop. |
| 4 | Which accounts? | A new local account `itc-admin` is the administrator. The daily account becomes a standard user. The built-in Administrator stays disabled. Hyper-V is started with `itc-admin`. |
| 5 | Docker Desktop? | It stays, for a course. It does not start by itself, and it is closed before every lab session. |
| 6 | Computer name? | `itc-uvy-ws01` (ws: workstation). PAW-01 is only the name of the virtual machine. |
| 7 | Second copy of the raw evidence? | On an encrypted USB stick. The ST750 leaves the lab plan: it holds the only copy of private files. |
| 8 | When may the laptop be online during a lab session? | See 6.4. |
| 9 | TPM firmware? | Not updated. |
| 10 | The phone as an emergency console? | Rejected. See 6.4. |

**Reasons that are not obvious**

- **Decision 2.** With the TPM alone, the disk unlocks before anyone logs in. Microsoft advises a PIN against an attacker who has the device for a long time. The whole disk is encrypted, because deleted files may still be readable.
- **Decision 4.** The group Hyper-V Administrators has almost the same power as an administrator. Putting the daily account in it would undo this change.
- **Decision 9.** The chip (STMicroelectronics, 71.12) has a known weakness, CVE-2019-16863. Microsoft states that Windows security features do not use the affected method. No update from Lenovo for this chip was found. Lenovo's general "TPM Firmware Update Utility" is for another maker's chip and must not be used.

### 6.4 Access rules for Privileged Access Log 1.1

| Connection to the lab | Rule |
|---|---|
| Console cable only | The laptop may be online, on the home Wi-Fi or the phone hotspot. Docker, mail and other websites are closed. |
| Any network cable | The laptop is fully offline: Wi-Fi and Bluetooth off, checked in the adapter list. The chat runs on the phone. |
| If the lab gets a second computer | The laptop is always offline during a session. |

**Why the rule changes.** Version 1.0 says Wi-Fi off in every session. With one computer, the console sessions did not follow it. A console cable carries text and cannot join two networks. A network cable can.

**What the Wi-Fi log showed.** Wi-Fi was off in every session with a network cable. Entry 12 is wrong: the laptop left the phone hotspot at 22:27 and joined the home Wi-Fi, 12 minutes before the console cable was out. Nobody noticed. The hotspot is therefore no longer a requirement: it protects little, and it can drop without being seen.

**Why the phone is rejected as emergency console**

1. It is not needed. In an emergency, a cable is unplugged or the power is cut. Nothing in the lab has to stay online, and configuration can wait for a working computer.
2. It adds a risk. The network devices ask for no password on the console. A phone with a third-party app would be a second privileged device to protect.
3. The test itself needs the rack, a log entry and an adapter, for something that is not needed.

### 6.5 Risk and impact

**Impact:** the laptop is not usable for about three restarts. No lab service stops.

| Risk | Likelihood | Effect and control |
|---|---|---|
| The PIN and the recovery key are both lost | Low | Everything on the disk is lost. Two copies of the key, and the paper copy is tested once (check 4). |
| No working administrator is left | Low | The laptop cannot be managed. `itc-admin` is created and tested before the daily account is changed. |
| The disk fails during encryption | Low | All Git work is pushed first (P2), and the raw evidence is copied (A1). |
| Git refuses to work for a standard user | Medium | Git checks who owns the folder. Read and corrected in A3. |
| Docker does not work for a standard user | Low | Docker states that no extra group is needed with WSL 2 (Linux inside Windows). Tested in check 8. |
| The printer is not found on a public network | Medium | Tested in check 10. The setting is changed back if needed. |

**Accepted by the owner on 2027-01-01:**

- One laptop is used for daily work, a course and administration. A company would separate them.
- Docker gives its user a way around some limits of a standard user.
- During console sessions, an infected laptop could be controlled from the internet.
- There is no break-glass workstation (a second computer for emergencies).
- The TPM firmware keeps its known weakness.

### 6.6 Before state

`docs/runs/evidence/2027-01-01/t470s-present-state.txt`. In short: disk not encrypted, TPM 2.0 ready, Secure Boot on, one usable administrator (the daily account), computer name T470S.

The BIOS is 1.55. It is listed as the newest in a search copy of Lenovo's page. P1 confirms it on the page itself.

**Done before this plan was approved:** the owner encrypted the USB stick on 2027-01-01, between 17:31 and 17:42. It was empty. It has a password, and its recovery key is on paper. It was checked at 17:42 and accepted.

### 6.7 Steps

The laptop is on its charger. No lab cable is connected. `<USER>` is the daily Windows account.

**STOP means:** change nothing more, note what you see, and go to 6.8.

**Preparation**

| # | Do | Expect | If not |
|---|---|---|---|
| P1 | Look at Lenovo's BIOS page for the T470s, type 20JS/20JT. | 1.55 is the newest. | Update the BIOS first, then start again from P1. |
| P2 | Push all Git work, in every repository on the laptop. No other important file exists only here (owner statement, 2027-01-01). | Every repository is pushed. | Do not go on. |
| P3 | Choose the BitLocker PIN (8 digits or more, not the Windows PIN) and the password of `itc-admin` (16 characters or more). Store both with the lab passwords. | Both are stored. | Do not go on. |
| P4 | Check that the printer works. | A page is printed. | Write the key by hand in B3. |

**Part A — evidence, account and name.** In PowerShell as administrator.

| # | Do | Expect | If not |
|---|---|---|---|
| A1 | Unlock the stick. Check that it is drive D. Run the A1 commands. | `Files: 47  Not equal: 0` | Copy again once. Then STOP |
| A2 | Run the A2 commands. Then sign out, sign in as `itc-admin`, and open PowerShell as administrator. Sign out again. | The sign-in works, and the window opens without asking for another account. | Set the password again as the daily account. Then STOP |
| A3 | `Get-Acl C:\IHPC, C:\IHPC\.git \| Format-List Path, Owner` | The owner is `<USER>`. | `icacls C:\IHPC /setowner <USER> /T /Q` |
| A4 | `Rename-Computer -NewName 'itc-uvy-ws01' -Restart` | After the restart, `hostname` shows the new name. | STOP |

A1:

```
$src = 'C:\IHPC-raw'; $dst = 'D:\IHPC-raw'
robocopy $src $dst /E
$bad = Get-ChildItem $src -Recurse -File | Where-Object {
  $t = $_.FullName.Replace($src, $dst)
  -not (Test-Path -LiteralPath $t) -or (Get-FileHash -LiteralPath $_.FullName).Hash -ne (Get-FileHash -LiteralPath $t).Hash
}
"Files: $((Get-ChildItem $dst -Recurse -File).Count)  Not equal: $(@($bad).Count)"
```

A2:

```
$pw = Read-Host 'Password for itc-admin' -AsSecureString
New-LocalUser -Name 'itc-admin' -Password $pw -PasswordNeverExpires -Description 'Administration only'
Add-LocalGroupMember -Group 'Administrators' -Member 'itc-admin'
```

**Part B — BitLocker.** Signed in as the daily account, which is still an administrator. `itc-admin` is not used here and never gets a Microsoft account. Only the daily account can save the key in the Microsoft account. The new name comes first, so that the key is listed under it.

| # | Do | Expect | If not |
|---|---|---|---|
| B1 | Open `gpedit.msc`: Computer Configuration, Administrative Templates, Windows Components, BitLocker Drive Encryption, Operating System Drives. Set the two policies below. Then run `gpupdate /force`. | The policy update is completed. | Correct it before B2. |
| B2 | Control Panel, BitLocker Drive Encryption, drive C, **Turn on BitLocker**. Choose to enter a PIN. Type the PIN from P3. | The PIN is accepted. | Cancel. Read B1 again |
| B3 | Save the recovery key **to the Microsoft account**. Then also **print** it. Compare the Key ID on the paper with the one at `account.microsoft.com/devices/recoverykey`. | The same Key ID in both places. | Do not go on without two copies. |
| B4 | Choose **Encrypt entire drive**, **New encryption mode**, and **Run BitLocker system check**. Restart. | The laptop asks for the PIN and starts. | Windows starts without encryption and says why. STOP |
| B5 | `manage-bde -status C:`, now and then until it is finished. It can take hours. The laptop can be used, but it stays on the charger. Encryption goes on by itself after a restart. | `Percentage Encrypted: 100%` and `Protection On`. | STOP |

B1, the two policies:

| Policy | Setting |
|---|---|
| Require additional authentication at startup | Enabled. "Allow BitLocker without a compatible TPM": not ticked. TPM startup: **Do not allow TPM**. TPM startup PIN: **Require startup PIN with TPM**. The two startup key lines: **Do not allow**. |
| Configure minimum PIN length for startup | Enabled, 8. |

**Part C — the daily account and the network.** The standard user comes last, after everything that needs the daily account as administrator.

| # | Do | Expect | If not |
|---|---|---|---|
| C1 | On the home Wi-Fi: `Set-NetConnectionProfile -InterfaceAlias 'Wi-Fi' -NetworkCategory Public` | No error message. | Note it and go on. |
| C2 | Docker Desktop, Settings, General: starting at sign-in is off. | Off. | — |
| C3 | Sign out. Sign in as `itc-admin`. In PowerShell as administrator, run the C3 commands. | Only `Administrator` and `itc-admin` are administrators. | STOP. Stay signed in |
| C4 | Sign out. Sign in as the daily account. Do the checks in 6.9. | All pass. | 6.8 |

C3:

```
Add-LocalGroupMember -Group 'Users' -Member '<USER>' -ErrorAction SilentlyContinue
Remove-LocalGroupMember -Group 'Administrators' -Member '<USER>'
Get-LocalGroupMember -Group 'Administrators'
```

### 6.8 Backout plan

**Trigger:** a STOP line, or a daily task that no longer works and has no simple fix.

| Situation | Backout |
|---|---|
| The laptop does not accept the PIN | Press Esc at the PIN screen and type the recovery key from the paper. |
| BitLocker causes problems | `manage-bde -off C:` decrypts the disk. It takes time, and no files are lost. |
| The daily account cannot do its work | As `itc-admin`: `Add-LocalGroupMember -Group 'Administrators' -Member '<USER>'`. |
| The computer name causes problems | `Rename-Computer -NewName 'T470S' -Restart`. |
| The printer is not found | `Set-NetConnectionProfile -InterfaceAlias 'Wi-Fi' -NetworkCategory Private`. |

**Point of no return:** none. Every step can be undone. But from B4 on, a lost PIN together with a lost recovery key means that the files are lost.

### 6.9 Verification

| # | Check | Expected |
|---|---|---|
| 1 | `manage-bde -status C:` | 100% encrypted, XTS-AES 128, Protection On. Key protectors: `TPM And PIN` and `Numerical Password` |
| 2 | Cold start | The PIN is asked for before Windows starts |
| 3 | A search for a recovery key file on the laptop | None |
| 4 | Restart, press Esc at the PIN screen, type the recovery key **from the paper** | Windows starts. The next restart asks for the PIN again |
| 5 | `hostname` | `itc-uvy-ws01` |
| 6 | `net localgroup Administrators` | `Administrator` and `itc-admin` |
| 7 | As the daily account: open PowerShell as administrator | Windows asks for the password of `itc-admin` |
| 8 | As the daily account: `git pull`, and `docker run hello-world`. Then close Docker | Both work, without an extra group for the daily account |
| 9 | Hyper-V Manager, run as administrator with `itc-admin` | PAW-01 is listed, state Off. It is not started |
| 10 | Home Wi-Fi: network type, internet and printer | Public, and both work |
| 11 | USB end of the console cable in the laptop, the other end loose. Open COM3 in the terminal program | The port opens |
| 12 | Raw evidence on the stick (A1) | 47 files, all equal |

**After this change:** BitLocker is paused before every BIOS or TPM change (`manage-bde -protectors -disable C:`). The laptop is shut down, not put to sleep, when it leaves the house.

### 6.10 Outcome

Added 2027-01-01.

**Result: completed.** The disk is encrypted, daily work and administration are separate accounts, the laptop has its lab name, and the raw evidence has a second copy. All 12 checks passed. The documents in part 5 are corrected before the card closes.

| Item | Time (2027-01-01) |
|---|---|
| Plan approved by the owner | 18:17 |
| Preparation P1 to P4 | 18:32 to 18:49 |
| Raw evidence copied (A1) | 18:50 |
| `itc-admin` created and tested (A2) | 18:52 to 18:56 |
| Owner of the Git folders corrected (A3) | 18:59 |
| New computer name (A4) | 19:02 |
| Policies active (B1) | 19:12 |
| PIN set (B2) | 19:19 |
| Recovery key printed twice (B3) | 19:22 and 19:23 |
| Restart, encryption started (B4) | 19:24 |
| Encryption finished (B5) | By 19:55 |
| Public network, Docker start off (C1, C2) | 19:33 to 19:35 |
| Daily account is a standard user (C3, C4) | 20:13, in effect from 20:17 |
| Last check | 20:43 |

**Verification results**

| # | Result |
|---|---|
| 1 | PASS. 100%, XTS-AES 128, Protection On, `TPM And PIN` and `Numerical Password`. |
| 2 | PASS. |
| 3 | PASS. Searched as `itc-admin`, in all user folders. |
| 4 | PASS. Windows started with the key from the paper, and with the PIN after that. |
| 5 | PASS. |
| 6 | PASS. |
| 7 | PASS. |
| 8 | PASS, after a correction. See departure 5. |
| 9 | PASS. |
| 10 | PASS. |
| 11 | PASS. |
| 12 | PASS. 47 files, all equal. |

**Decision 3 is changed.** The recovery key could not be saved in the Microsoft account. Windows gave the error 0x800488bd twice, at 19:19 and 19:28. The code is not documented by Microsoft. Reports link it to the sign-in of the account. The cause was not found. The owner decided at 19:32: two paper copies in two different places, and no copy in the Microsoft account for now. The cost: the key cannot be read from the phone.

**Departures from the steps**

1. A2: the owner switched user instead of signing out. It tests the same thing. Response: continue.
2. A3: four other Git folders, two of them with the blog and the course, belonged to the group Administrators. Git would have refused them for a standard user. The owner decided to correct them too. Response: continue.
3. C1 and C2 were done while the encryption was running. Response: continue.
4. C3: shorter commands (`net localgroup`) were typed by hand, with the same effect. The daily account still had an open session, so it kept its old rights until a full sign-out at 20:17. Response: continue.
5. Check 8: the daily account was already in the group `docker-users`. The before state did not show this. The first test therefore proved nothing. The account was removed from the group, and Docker still worked. Response: continue.

**Missing from the plan.** Device Configuration also became untrue with this change, but part 5 does not name it. It said that PAW-01 reaches the serial consoles. It is corrected together with the others (version 1.6).

**Evidence:** `docs/runs/evidence/2027-01-01/t470s-results.txt`.

### 6.11 Post-implementation review

Added 2027-01-01.

- **Did it achieve its reason?** Yes. Someone who takes the laptop cannot read the disk. A bad file opened in daily work no longer has administrator rights. The condition in CR-0012 for creating the domain is met.
- **What went well:**
  - The new administrator was tested before the old one lost its rights.
  - Every result was read, not assumed. This found the missing PIN policy, the old session and the Docker group.
  - The recovery key was used once, not only printed.
- **What changes next time:**
  - The before state lists the members of all local groups, not only the two that are expected to matter.
  - A change of group membership counts from the next sign-in. The plan says "sign out fully", and checks the session itself.
  - A disk is checked for its content before it gets a role in a plan. The ST750 had been planned as a backup disk, and nobody had looked.
- **What is left:** the Microsoft account copy of the recovery key can be tried again at any time. It is not needed.

## 7. Acceptance criteria

- No step in 6.7 started before the plan was approved.
- `itc-admin` was tested before the daily account lost its administrator rights.
- The recovery key exists in two places, and the paper copy was tested.
- Every check in 6.9 has a result.
- The documents named in part 5 are corrected.
- No password, PIN, recovery key, Wi-Fi name or Windows user name appears in this record.

## 8. References

- **Lab Asset Survey Run 2026-12-04** (Findings 2 and 3) and **2026-12-18** (Finding 19) — the findings behind this change.
- **CR-0012 dc01 build** (Draft, branch `feature/dc01-build-plan`) — what waits for it.
- **CR-0013 WAN protection** — the session of Privileged Access Log entry 12.
- **BitLocker countermeasures** and **Configure BitLocker** (learn.microsoft.com) — the PIN and the policies.
- **ADV190024** (Microsoft) and **TPM firmware update** (st.com/tpm-update) — the TPM weakness.
- **BIOS Update for ThinkPad T470s**, DS120418 (support.lenovo.com) — the newest BIOS.
- **Windows permission requirements** and **Virtual Machine Manager** (docs.docker.com) — Docker for a standard user.
