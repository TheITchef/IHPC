# CR-0012 dc01 build — plans and records the build of the first domain controller.

**Status:** Approved · **Version:** 1.0 · **Last updated:** 2027-01-01 · **Owner:** Ioannis Mintzivyris

## 2. Overview

itc-uvy-dc01 becomes the first domain controller (the server that holds the accounts and checks the logins) of the lab. This record holds the whole build, from an empty server to working DNS and DHCP.

**Version 1.0 is the full plan.** It answers the four open points of version 0.1, and adds the steps, the backout plan and the checks. No work starts before the plan is approved.

## 3. Scope

### In scope

- BIOS settings that Windows needs, and the install of Windows Server.
- The domain, DNS and DHCP on itc-uvy-dc01.
- itc-uvy-core01: port Gi1/0/10 for itc-uvy-dc01, and port Gi1/0/34 for the test client.
- The WAN cable, while a step needs it.
- itc-uvy-esxi02 as a test client. Its disk is not touched.
- The fallback, only if itc-uvy-esxi02 fails: itc-uvy-ms01 on itc-uvy-core01 Gi1/0/3.

### Out of scope

- The build of itc-uvy-ms01 and DC02 (board card "AD redundancy - DC02 and backup, no RAID1").
- A backup of itc-uvy-dc01 (same board card). See 6.3, decision 12.
- The role of itc-uvy-esxi02. It is decided in Phase 3.
- Hybrid identity (the link to Entra ID, Microsoft's cloud directory).

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.5), 6.10 — one change record per server build.
- **CR-0007** (completed 2026-12-25) — the baseline of this server.
- **CR-0013** (completed 2026-12-26) — the router and the WAN switch are protected. It had to come before Windows is installed.
- **CR-0014** (completed 2027-01-01) — the admin laptop is encrypted, and daily work is a standard user. It had to come before the domain is created.

## 5. Deliverables

- itc-uvy-dc01 as a domain controller, with DNS and DHCP that answer.
- The build scripts in `scripts/itc-uvy-dc01/`, and the results in `docs/runs/evidence/<date>/`.
- As-built notes in the Phase 2 design document, with the expiry date and the number of extensions left.
- Before the card closes, these documents are corrected:
  - Lab Asset Register: itc-uvy-dc01, and the install stick (SanDisk Ultra USB 3.0, 16 GB, SDCZ48-016G, serial ending 5198).
  - VLAN and IP Address Plan: the address of itc-uvy-dc01, and 10.20.0.10 to 10.20.0.19 for permanent domain controllers.
  - Device Configuration, and the saved configuration of itc-uvy-core01 in `configs/network/`: ports Gi1/0/10 and Gi1/0/34.
  - Master Document, 6.1: the folder `scripts/` and its rule (6.3, decision 16).
- The whole repository is searched for the old state before this list is called complete.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0012 |
| Type | Normal |
| Priority | P4. Impact medium: later services depend on this server. Urgency low: nothing uses it yet. |
| Devices affected | itc-uvy-dc01. itc-uvy-core01 Gi1/0/10 and Gi1/0/34. itc-uvy-rtr01 Gi8 and the WAN switch (cable only). itc-uvy-esxi02 (test client). Fallback: itc-uvy-ms01 and itc-uvy-core01 Gi1/0/3 |
| Date raised | 2026-12-26 |
| Planned date | Not set. The first rack session after approval |
| Privileged Access Log entry | One per console session, in parts D and G. The numbers go in the Outcome |

### 6.2 Reason

- Phase 2 starts with a working domain controller.
- Board cards: "Phase 2 server build - decisions and open checks" and "dc01 - first domain controller".

### 6.3 Decisions

The owner made decisions 1 to 7 on 2026-12-26, and 8 to 17 on 2027-01-01.

| # | Item | Decision |
|---|---|---|
| 1 | Version | Windows Server 2022 Standard, Desktop Experience (with the full desktop). DC02 gets the same. |
| 2 | Licence | The 180-day evaluation edition. |
| 3 | Install media | The evaluation ISO (disc image) in English (United States), from the Microsoft Evaluation Center. On the SanDisk USB stick, 14.3 GB, serial ending 5198. |
| 4 | Secure Boot | On, with Boot Mode UEFI. |
| 5 | TPM and disk encryption | TPM 1.2 set to "On with Pre-boot Measurements". BitLocker on before the server becomes a domain controller. |
| 6 | Domain name | `ad.theitchef.com`, short name (NetBIOS) `IHPC`. |
| 7 | Time source | `sth1.ntp.se`, `gbg1.ntp.se` and `mmo1.ntp.se`. |
| 8 | Address | 10.20.0.10/24, gateway 10.20.0.1. The range 10.20.0.10 to 10.20.0.19 is for permanent domain controllers. |
| 9 | Recovery key and passwords | On paper. The recovery key in two places, tested once. Never in the repository, in the chat, in a photo, or only on this server. |
| 10 | DHCP test client | itc-uvy-esxi02, started from the Ubuntu USB stick. Fallback: itc-uvy-ms01. |
| 11 | The untested iDRAC password | Not tested. Accepted risk. |
| 12 | Backup during this build | None. Accepted risk, with a limit (6.4). |
| 13 | Files between the laptop and this server | On the install stick. |
| 14 | DNS servers for internet names | Quad9: 9.9.9.9 and 149.112.112.112. No fallback to the root servers of the internet. |
| 15 | Administrator account | `itc-da-ioannis`, member of Domain Admins. The built-in Administrator is the reserve. |
| 16 | Scripts | `scripts/itc-uvy-dc01/`. One folder per server, or one per subject. No loose scripts. |
| 17 | Problems during the build | Discuss, find the cause and fix it. Stop only if that fails, then review the plan (6.8). |

itc-uvy-ms01 gets the Datacenter edition. That belongs to its own build.

### 6.4 Reasons for the decisions

**1. Version.** Server 2022 was chosen over 2025. The evaluation can probably be extended more often. There are reports of login problems when 2025 and older domain controllers are mixed. The new Active Directory features in 2025 are not needed here. The cost: 2022 gets security fixes only since October 2026.

**2. Licence.** There is no budget for a licence.

- The evaluation must activate over the internet in the first 10 days, or the server shuts down by itself. So the WAN cable is needed soon after the install, and the WAN protection comes first.
- A domain controller on the evaluation edition cannot be converted to a licensed server.
- The command `slmgr /rearm` restarts the 180 days a limited number of times. Sources disagree on how many. The real number is read on the server with `slmgr /dlv`, before the promotion.

**3. Install media.** This server has no remote console, so the install is done at the rack. The stick needs FAT32 to start with UEFI. The main install file is larger than FAT32 allows (4 GB), so it is split. The file name and the SHA256 hash (a fingerprint of the file) of the ISO are added to this record.

**4. Secure Boot.** It lets the server start only software with a trusted signature. The certificates from 2011 in this server started to expire in June 2026. Dell gives no update for this generation. The server still starts and gets normal updates. Conditions:

- The certificates from 2023 are not loaded by hand during the build.
- If the stick does not start with Secure Boot on, work stops until the cause is known. Secure Boot is not switched off to get past it.

**5. TPM and disk encryption.** The disk of a domain controller holds the password hashes of every account, and this server is not in a locked room. BitLocker encrypts the disk, and the TPM (a security chip) keeps the key. The recovery key is kept off this server and out of the repository. BitLocker is paused before any change in the BIOS.

**6. Domain name.** The owner holds `theitchef.com`. A name below it cannot clash with the public domain, and it suits hybrid identity later. The short name is typed in by hand, because Windows would suggest `AD`.

**7. Time source.** This server is the master clock of the domain. It takes the time from Netnod, the Swedish national time service, from three places. When the WAN cable is out, it runs on its own hardware clock. The sync is checked at every WAN connection. DC02 follows itc-uvy-dc01, not its Hyper-V host.

**8. Address.** Every machine in the domain uses this address for DNS, so it is easy to remember and never changes. Ten addresses leave room for DC02 and for replacements. A domain for practice and fault-finding gets its own network later. It is not mixed with this one.

**9. Recovery key and passwords.** This is the rule of the laptop (CR-0014). The secrets are the recovery key, the Administrator password, the iDRAC password, and the DSRM password (Directory Services Restore Mode, a start mode to repair the directory). They are all different. The recovery key is written by hand from the screen, so it never passes the laptop.

**10. Test client.** itc-uvy-esxi02 has no role yet, and itc-uvy-ms01 will be busy as the host of the virtual machines. Its cable is in place (CR-0009). Its link, and a start from the Ubuntu stick, were never tested. itc-uvy-ms01 worked in this role on 2026-12-23.

**11. iDRAC password.** It can only be tested over the network, and the network of this iDRAC must stay off (Segmentation Design, 6.3). No step uses the password. The F2 menu can reset the iDRAC without it. The list of its users is not read: the factory reset left only `root`.

**12. Backup.** Right after the build the domain is empty, so a rebuild loses time and no data. **The limit:** until DC02 runs, or one restore is tested, this server gets nothing that cannot be rebuilt from the repository. That means no hybrid identity, and no accounts beyond this build.

**13. Files.** The laptop and this server have no network path, and they get none.

- A script is committed first. Its SHA256 hash is compared on this server before it runs.
- No password or key is on the stick. Scripts ask for passwords on the screen.
- The stick has no other use until the card closes.
- This server does not download scripts.

**14. DNS servers.** Quad9 blocks known harmful names and checks that answers are genuine. The fallback is off, because it would go around that filter.

**15. Administrator account.** A personal account shows in the logs who did what. It signs in only on domain controllers. For now this is a rule, not a technical limit. The built-in Administrator does the build, and after that it is for emergencies.

**17. Problems during the build.** Small faults are normal in a server build, and finding the cause is part of the work. The Operational Change Procedure (6.10) covers everything inside the plan. So this plan includes the fixes, within the limits in 6.8.

### 6.5 Risk and impact

**Impact:** no service stops, because nothing uses this server yet. The first five risks were accepted by the owner on 2026-12-26, and the next four on 2027-01-01. The last four belong to the build work, and were accepted on 2027-01-01 with this plan.

| Risk | Likelihood | Effect and control |
|---|---|---|
| The evaluation ends | High | The server must be replaced: a new domain controller first, then this one is retired. The expiry date is tracked. |
| Dell does not list Server 2022 for the T330 | Medium | A driver may be missing. Another Dell page allows older servers "with limited support". It shows during the install. |
| New fixes for the start-up stage no longer arrive | High | The protection of Secure Boot weakens over time. No control. |
| The clock drifts while the WAN cable is out | Medium | The sync is checked at every WAN connection. |
| The recovery key is lost | Low | The disk cannot be read after a hardware fault. There are two paper copies, and the key is used once from the paper (E3). |
| The disk fails before DC02 runs | Low | There is no backup. The server is built again from this record. |
| The paper with the secrets is lost or read | Low | There is no log of who reads it. A company would use a password vault. |
| The stick carries something harmful from the laptop, which is online | Low | The hash protects the scripts, not the whole stick. A company would use a separate admin machine. |
| The iDRAC password is wrong | Unknown | No effect on the build. It can be reset from the F2 menu. |
| Windows Setup finds no disk | Medium | Dell's list of drivers inside Windows 2022 does not name the family of this controller (PERC H330). Its driver is on the stick. |
| The WAN cable is connected for hours during the updates | High | The router drops traffic from the internet (CR-0013). The owner is at home, and the cable comes out when part D or G ends. |
| The new router rule blocks the replies to this server | Low | Never tested with a server. It shows in D4. |
| A new BIOS setting or start order makes BitLocker ask for the recovery key | Medium | BitLocker is paused before such a change. The key is on paper. |

### 6.6 Open points

None. The four open points of version 0.1 are answered by decisions 8 to 11.

### 6.7 Before state

- **Server:** CR-0007, 6.8, and the Lab Asset Register, 6.16. Boot Mode is BIOS.
- **Disk:** one 600 GB SAS disk in bay 0, without RAID (Rack Inventory Verification Run, 6.2). Nothing on it is needed.
- **Switch:** `configs/network/itc-uvy-core01-running-config.txt`. All three ports are shut.

### 6.8 Steps

**If a result is not as expected: PAUSE.**

1. Leave the step as it is, and note what is on the screen. In parts D and G, the WAN cable comes out if the internet side is in doubt.
2. Discuss it, find the cause, and fix it. Then repeat the step.
3. Write the problem, the cause and the fix in the Outcome.

**STOP** comes only when the problem cannot be solved, or when the fix needs something outside this plan: another device, cable or port, or a change to a decision in 6.3. Then the server is left in a safe state (6.9), and the plan is reviewed before the work goes on.

Each part ends in a safe state. The work can stop after any part and go on another day. The exact commands are in the scripts, which are committed in part A. The rack work uses the screen and keyboard of the rack.

**Part A — Desk**

| # | Do | Expect |
|---|---|---|
| A1 | Download the ISO from the Microsoft Evaluation Center. Add its file name and SHA256 hash to this record. | The signature of `setup.exe` inside it is valid, from Microsoft. |
| A2 | Download the Windows driver for the PERC H330 from Dell. | Its signature is valid, from Dell or its supplier. |
| A3 | Plug in only the install stick. Read its serial. Format it as FAT32, and copy the ISO, with the large file split, and the driver. | The serial ends in 5198. Another serial: PAUSE. |
| A4 | Write the scripts, review them and commit them. Copy them to the stick. | The hashes on the stick match the repository. |
| A5 | Choose the Administrator, DSRM and `itc-da-ioannis` passwords. Write them on paper. | Three different passwords. |

**Part B — BIOS**

| # | Do | Expect |
|---|---|---|
| B1 | Switch on PDU-01 (the upper power unit, left side of the rack). Note every server that starts by itself, and switch it off. | Only itc-uvy-dc01 is used. |
| B2 | Press F2. Read iDRAC Settings, Network, **Enable NIC**. | Disabled. If not: PAUSE. |
| B3 | Set Boot Mode to UEFI, Secure Boot to Enabled, and TPM Security to "On with Pre-boot Measurements". Save and restart. Read them again. | All three are kept. |

**Part C — Windows, no network**

| # | Do | Expect |
|---|---|---|
| C1 | Start from the stick. Choose Windows Server 2022 Standard Evaluation (Desktop Experience). | It starts with Secure Boot on. If not: PAUSE. |
| C2 | Look at the disk list. If it is empty, load the driver from the stick. Then delete the partitions and install. **Point of no return.** | One disk of about 558 GB, and the stick. Anything else: PAUSE. |
| C3 | Run `01-base-settings.ps1`: name, time zone, address from decision 8, and Quad9 as DNS for now. Restart. | Name `itc-uvy-dc01`, address 10.20.0.10. No unknown device. |

**Part D — Network, activation, updates**

| # | Do | Expect |
|---|---|---|
| D1 | Console to itc-uvy-rtr01: run V14 and V15 (Validation and Handover). | The same results as in that document. |
| D2 | Console to itc-uvy-core01: enter the lines below the tables. Then save the configuration. | Gi1/0/10 is connected in VLAN 20. Gi1/0/34 is shut. |
| D3 | On itc-uvy-dc01: `ping 10.20.0.1`. | Replies. |
| D4 | Connect the WAN cable. On itc-uvy-dc01: open a Microsoft website by name. | It opens. If not: cable out, PAUSE. |
| D5 | Activate Windows. Install all updates, and restart until none are left. | Activated. No updates left. |
| D6 | Run `slmgr /dlv`. Write down the expiry date and the number of extensions left. | Both are noted. |
| D7 | Unplug the WAN cable. | No cable in itc-uvy-rtr01 port 8. |

**Part E — BitLocker**

| # | Do | Expect |
|---|---|---|
| E1 | Take out the stick. From now on it is only plugged in while Windows is running. Install the BitLocker feature and restart. | No error. |
| E2 | Run `02-bitlocker.ps1`: the TPM and a recovery key, for the whole disk. Write the key on paper, twice. | Encryption starts. |
| E3 | When it is finished, force one recovery start. Type the key **from the paper**. | Windows starts. The next restart asks for nothing. |

**Part F — Domain**

| # | Do | Expect |
|---|---|---|
| F1 | Run `03-domain.ps1`: a new forest `ad.theitchef.com`, short name `IHPC`, level Windows Server 2016, with DNS. Type the DSRM password. The server then uses itself for DNS. | The server restarts and accepts `IHPC\Administrator`. |
| F2 | Run checks 5 and 6 in 6.10. | Both pass. If not: PAUSE. |
| F3 | Create `itc-da-ioannis`. Sign out fully, and sign in with it. | It is a member of Domain Admins. |

**Part G — Time, DNS and DHCP**

| # | Do | Expect |
|---|---|---|
| G1 | Connect the WAN cable. Run `04-services.ps1`: the time source, the DNS servers for internet names, and the reverse zone (address to name). | The time comes from Netnod. Internet names resolve. If they do not, restart the DNS service once. Checks 7 and 8 pass. |
| G2 | Unplug the WAN cable. Run `05-dhcp.ps1`: the scope 10.20.0.100 to 10.20.0.239, with gateway, DNS server and domain name. Authorise it in the domain. | The scope is active. |
| G3 | Start itc-uvy-esxi02 from the Ubuntu stick. Choose "Try Ubuntu". **Do not install.** | The desktop opens. If not: the fallback. |
| G4 | Console to itc-uvy-core01: open Gi1/0/34. **Do not save.** Run check 9. | An address from the scope. If there is no link: the fallback. |
| G5 | Shut Gi1/0/34. Switch off itc-uvy-esxi02. | The port is shut. |

**Part H — Close**

| # | Do | Expect |
|---|---|---|
| H1 | Restart itc-uvy-dc01 and run `06-checks.ps1`. Checks 7 to 9 were done in part G. | All checks in 6.10 have a result. |
| H2 | Copy the results to the stick. Read and clean them on the laptop, then commit them. | No secret, full serial number or MAC address. |
| H3 | Correct the documents in part 5, and write the as-built notes. | The search finds no old state. |

Lines for itc-uvy-core01 (D2):

```
configure terminal
interface GigabitEthernet1/0/10
 description itc-uvy-dc01 LOM1
 no shutdown
interface GigabitEthernet1/0/34
 description itc-uvy-esxi02 LOM1 test client - open only for a test
 switchport mode access
 switchport access vlan 20
 shutdown
end
```

**The fallback in G3 and G4:** the same steps with itc-uvy-ms01 on Gi1/0/3. That port is already in VLAN 20. It is opened without saving, and shut again after the test.

**After the build:** Gi1/0/10 stays open, because the server is in service. The DHCP scope stays active, but no port for a client is open.

### 6.9 Backout plan

**Trigger:** a STOP (6.8). The table also shows the safe state for each part.

| Situation | Backout |
|---|---|
| Part A | Nothing in the lab has changed. |
| Part B | Load the BIOS defaults. That is the before state. |
| From C2 on | **No way back to the old disk.** It is not needed. Install Windows again from C1, or switch the server off. |
| Internet does not work (D4, G1) | WAN cable out first. Then look for the cause. |
| itc-uvy-core01, after D2 | Shut Gi1/0/10. Put back both ports from the saved configuration in `configs/network/`, and save. |
| BitLocker asks for the key | Type it from the paper. If the key is refused: install again from C1. |
| The domain is wrong, and the cause is not found (F1, F2) | Install again from C1. Nothing else depends on the domain yet. |
| DHCP gives wrong answers (G4) | Shut the test port. Deactivate the scope and correct it. |

**Full backout:** itc-uvy-dc01 is switched off, both switch ports are back as they were, and the WAN cable is out.

### 6.10 Verification

| # | Check | Expected |
|---|---|---|
| 1 | Secure Boot, TPM and Boot Mode, read in Windows | On, ready, UEFI |
| 2 | `manage-bde -status C:` | 100% encrypted, protection on |
| 3 | `slmgr /dlv` | Activated, with the expiry date and extensions noted |
| 4 | Date order: BitLocker and the last update against the domain | Both are before the domain |
| 5 | `dcdiag` (Microsoft's test for domain controllers) | Every test passes, or the failure is explained in the Outcome |
| 6 | SYSVOL and NETLOGON (the shares that clients read) | Both are shared |
| 7 | `w32tm /query /status`, with the WAN cable in | The source is a Netnod server |
| 8 | DNS: `ad.theitchef.com`, 10.20.0.10, and one internet name (WAN cable in) | All three resolve |
| 9 | On the test client: its address, gateway and DNS server. Then look up `itc-uvy-dc01.ad.theitchef.com` | 10.20.0.100 to .239, 10.20.0.1, 10.20.0.10. The name gives 10.20.0.10 |
| 10 | Members of Domain Admins | `Administrator` and `itc-da-ioannis` only |
| 11 | Windows Firewall | On for all three profiles |
| 12 | V14 and V15 on itc-uvy-rtr01 (D1) | As in Validation and Handover |
| 13 | itc-uvy-core01: saved configuration | Gi1/0/10 open. Gi1/0/3 and Gi1/0/34 shut |
| 14 | Which servers started by themselves (B1) | Noted. No expected result |
| 15 | WAN cable | Out |

### 6.11 Outcome

Written after the work.

### 6.12 Post-implementation review

Written after the work.

## 7. Acceptance criteria

- No work started before the plan was approved.
- The recovery key exists on paper in two places, and was used once from the paper.
- BitLocker was on before the server became a domain controller.
- Every check in 6.10 has a result.
- Every problem during the build is in the Outcome, with its cause and its fix.
- The documents named in part 5 are corrected.
- No password, recovery key, full serial number or MAC address appears in this record.

## 8. References

- **Lab Asset Register** — 6.12 for the WAN switch, 6.16 for this server.
- **VLAN and IP Address Plan** — the address ranges.
- **Routing and ACL Design** — 6.4, the internet edge.
- **Validation and Handover** — V14 and V15.
- **Privileged Access Log** — 6.1, when the laptop may be online.
- **Microsoft Evaluation Center** (microsoft.com/evalcenter) — Windows Server 2022, the 10-day activation.
- **Convert Windows Server editions** (learn.microsoft.com) — evaluation and domain controllers.
- **Windows Server 2022 lifecycle** (learn.microsoft.com) — the support dates.
- **Securing Domain Controllers Against Attack** (learn.microsoft.com) — TPM and BitLocker.
- **Dell KB 000362511** — the Secure Boot certificates. **Dell KB 000195562** — the TPM and Server 2022.
- **Dell KB 000191294** — the drivers inside Windows Server 2022.
- **Active Directory functional levels** and **DNS forwarding** (learn.microsoft.com).
- **Quad9** (quad9.net) — the DNS servers.
- **Netnod** (netnod.se) — the time servers.
