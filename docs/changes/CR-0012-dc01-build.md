# CR-0012 dc01 build — plans and records the build of the first domain controller.

**Status:** Draft · **Version:** 0.1 · **Last updated:** 2026-12-26 · **Owner:** Ioannis Mintzivyris

## 2. Overview

itc-uvy-dc01 becomes the first domain controller (the server that holds the accounts and checks the logins) of the lab. This record will hold the whole build, from an empty server to working DNS and DHCP.

**Version 0.1 holds the decisions only.** The steps, the backout plan and the checks are not written yet. No work may start from this version.

## 3. Scope

### In scope

- BIOS settings that Windows needs, and the install of Windows Server.
- The domain, DNS and DHCP on itc-uvy-dc01.
- Opening itc-uvy-core01 Gi1/0/10, and the WAN cable while a task needs it.

### Out of scope

- The build of itc-uvy-ms01 and DC02 (board card "AD redundancy - DC02 and backup, no RAID1").
- Protection of itc-uvy-rtr01 and the WAN switch. It has its own change.
- Hybrid identity (the link to Entra ID, Microsoft's cloud directory).

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.4), 6.10 — one change record per server build.
- **CR-0007** (completed 2026-12-25) — the baseline of this server.
- **WAN protection, before Windows is installed:** a rule on itc-uvy-rtr01 for internet traffic to the router itself, and a new password on the WAN switch. Reason: 6.4, decision 2.
- **T470s, before the domain is created:** BitLocker and a standard user (board card "T470s hardening and access rules").

## 5. Deliverables

- itc-uvy-dc01 as a domain controller, with DNS and DHCP that answer.
- The expiry date and the number of extensions left, in the as-built notes.
- The register updated.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0012 |
| Type | Normal |
| Priority | P4. Impact medium: later services depend on this server. Urgency low: nothing uses it yet. |
| Devices affected | itc-uvy-dc01, itc-uvy-core01 Gi1/0/10, itc-uvy-rtr01 Gi8 and the WAN switch (cable only) |
| Date raised | 2026-12-26 |
| Planned date | Not set. It depends on part 4. |
| Privileged Access Log entry | Not set |

### 6.2 Reason

- Phase 2 starts with a working domain controller.
- Board cards: "Phase 2 server build - decisions and open checks" and "dc01 - first domain controller".

### 6.3 Decisions

All seven were made by the owner on 2026-12-26.

| # | Item | Decision |
|---|---|---|
| 1 | Version | Windows Server 2022 Standard, Desktop Experience (with the full desktop). DC02 gets the same. |
| 2 | Licence | The 180-day evaluation edition. |
| 3 | Install media | The evaluation ISO (disc image) in English (United States), from the Microsoft Evaluation Center. On the SanDisk USB stick, 14.3 GB, serial ending 5198. |
| 4 | Secure Boot | On, with Boot Mode UEFI. |
| 5 | TPM and disk encryption | TPM 1.2 set to "On with Pre-boot Measurements". BitLocker on before the server becomes a domain controller. |
| 6 | Domain name | `ad.theitchef.com`, short name (NetBIOS) `IHPC`. |
| 7 | Time source | `sth1.ntp.se`, `gbg1.ntp.se` and `mmo1.ntp.se`. |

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

### 6.5 Risk and impact

Accepted by the owner on 2026-12-26 with the decisions. Risks of the build work itself are added with the steps.

| Risk | Likelihood | Effect and control |
|---|---|---|
| The evaluation ends | High | The server must be replaced: a new domain controller first, then this one is retired. The expiry date is tracked. |
| Dell does not list Server 2022 for the T330 | Medium | A driver may be missing. Another Dell page allows older servers "with limited support". It shows during the install. |
| New fixes for the start-up stage no longer arrive | High | The protection of Secure Boot weakens over time. No control. |
| The clock drifts while the WAN cable is out | Medium | The sync is checked at every WAN connection. |
| The recovery key is lost | Low | The disk cannot be read after a hardware fault. The key is read back once after it is saved. |

### 6.6 Open points

Each needs an answer before the plan is approved.

- The fixed address of itc-uvy-dc01, between 10.20.0.2 and 10.20.0.99. Not 10.20.0.50, the test host.
- Where the BitLocker recovery key and the passwords are kept.
- The DHCP test client. Proposal: itc-uvy-ms01 with the Ubuntu USB stick.
- The new iDRAC password was never tested, and cannot be while the iDRAC network is off (CR-0007).

### 6.7 Before state

- CR-0007, 6.8, and the Lab Asset Register, 6.16.
- Before itc-uvy-core01 Gi1/0/10 is opened, the iDRAC setting Enable NIC is read once more. It must be Disabled, because the iDRAC shares that port.

### 6.8 Steps

Not written yet.

### 6.9 Backout plan

Not written yet.

### 6.10 Verification

Not written yet.

### 6.11 Outcome

Written after the work.

### 6.12 Post-implementation review

Written after the work.

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every open point in 6.6 has an answer.
- Windows was not installed before the WAN protection was in place.
- BitLocker was on before the server became a domain controller.
- Every check in 6.10 has a result.
- No password, recovery key, full serial number or MAC address appears in this record.

## 8. References

- **Lab Asset Register** — 6.12 for the USB sticks and the WAN switch, 6.16 for this server.
- **VLAN and IP Address Plan** — the address ranges.
- **Routing and ACL Design** — 6.4, the internet edge.
- **Microsoft Evaluation Center** (microsoft.com/evalcenter) — Windows Server 2022, the 10-day activation.
- **Convert Windows Server editions** (learn.microsoft.com) — evaluation and domain controllers.
- **Windows Server 2022 lifecycle** (learn.microsoft.com) — the support dates.
- **Securing Domain Controllers Against Attack** (learn.microsoft.com) — TPM and BitLocker.
- **Dell KB 000362511** — the Secure Boot certificates. **Dell KB 000195562** — the TPM and Server 2022.
- **Netnod** (netnod.se) — the time servers.
