---

kanban-plugin: board

---

## Backlog

- [ ] [[Operating model and Master Document]]
    - Priority: 1
    - Why: the working rules are only in the project instructions, and the Master Document is out of date.
    - Rules to include: if two decisions conflict, the newer one counts. A decision goes in its change record or in the phase document. The README Now block is updated at every card close.
    - Done when: one short document holds the rules and the repo map, the change procedure points to it, and `Obsidian/` is gone.
- [ ] [[Phase 2 server build - decisions and open checks]]
    - Priority: 2
    - Why: 2026-12-26, left from the baseline of the four servers (CR-0007, CR-0010, CR-0011).
    - Before the switch port of an iDRAC or the iLO is opened: read that its network is off, test the new password, read the list of users. For dc01 the port is core01 Gi1/0/10.
    - ms01 also: read the iLO name (not verified in CR-0011) and the permissions of Administrator.
    - Decide before Windows is installed: Secure Boot on dc01 and ms01, the TPM on dc01, disk encryption on ms01, which has no TPM. dc01 needs Boot Mode UEFI.
    - At the next start: note which servers start by themselves, and watch for error 312 on ms01.
    - Done when: every check has a result, and the decisions are in the build plan.
- [ ] [[T470s hardening and access rules]]
    - Priority: 3
    - Why: the disk is not encrypted, the daily account is an administrator, and the Wi-Fi rule does not work with one laptop.
    - Done when: BitLocker is on, the daily account is a standard user, the computer name is set, raw evidence has a second, encrypted copy, and Privileged Access Log 1.1 is published with a correct baseline and a tested or rejected phone console.
- [ ] [[Network device hardening]]
    - Priority: 4
    - First: a rule on rtr01 for internet traffic to the router itself, and a new password on the WAN switch.
    - Then: console login and idle logout, VTP and spanning tree (VLAN 20 included), clocks, PoE off on unused ports, Null0 for unused 10.x on core01.
    - Leftovers: core01 Gi1/0/34 label and VLAN, call-home, access mode on Gi1/0/40, PnP files. oob01 dhcp-snoop file. rtr01 IOS image from 2015.
    - Done when: the devices and the design match.
- [ ] [[dc01 - first domain controller]]
    - Priority: 5
    - Why: Phase 2 starts here. dc01 is at baseline, with no operating system.
    - Decide first: the domain name.
    - Done when: Windows Server runs on dc01, the domain exists, DNS and DHCP answer, and the as-built notes are in the repo.
- [ ] [[AD redundancy - DC02 and backup, no RAID1]]
    - Priority: 6
    - Why: dc01 has one disk. No RAID1, risk accepted (2026-12-03, confirmed 2026-12-25).
    - Until DC02 runs: dc01 is backed up to the ST750 (encrypted), and one restore is tested.
    - Done when: ms01 runs Hyper-V, DC02 runs there as a VM and replicates with dc01, and the restore test has a run record.
- [ ] [[Later - ideas for when there is budget]]
    - No priority. Cable tags that are easier to read, a second patch panel, coloured patch cables.


## Ready



## Priority



## WIP

- [ ] [[Backlog cleanup]]
    - Why: too many cards, some left from earlier iterations. First job after Phase 1, before any Phase 2 work.
    - Decided 2026-12-26: 11 cards became 7. Each has a priority, except Later.
    - Survey findings: the open ones are on their cards. 1 and 4 (one power feed, core01 on one strip) are accepted risks. The rest are fixed, or closed with no effect on Phase 2.
    - Still open: CR-0003 checks, card names in Validation 6.8 and the change procedure 6.7, Asset Register 6.16, project instructions 8, 11 and 12, the learning note.
    - Done when: the open points above are done.



## Review



## Done
- [ ] [[Reset All Servers to Baseline (normal change)]] — Done 2026-12-26: dc01 in CR-0007 (PR #46), esxi02 and esxi01 in CR-0010 (PR #49), ms01 in CR-0011 (PR #50, squash commit 5d31223). BIOS at defaults, new management chip passwords, their network off. Open checks moved to the card "Phase 2 server build - decisions and open checks".
- [ ] [[ms01 hardware health]] — Done 2026-12-25: CR-0008 (PR #48, squash commit dc1251e). New system batteries in ms01 and esxi01, failed memory module removed, ms01 has 224 GB. Both keep their clock without power. Module and old batteries sent for recycling, 2026-12-26 (owner statement).
- [ ] [[Correct itc-uvy-esxi02 cabling and remove the port 40 cable]] — Done 2026-12-25: CR-0009 (PR #47, squash commit 83e48a3). LOM1 on core01 Gi1/0/34, iDRAC through panel port 16 on oob01 Gi0/2, port 40 cable removed. Links not tested, both ports stay shut.
- [ ] [[Phase 1 Document Corrections]] — Done 2026-12-24: PR #45, squash commit 9d03d40. Eight documents corrected and approved, Asset Register 1.0, dated notes in two records. Last item of Phase 1.
- [ ] [[Sanitise certificate names in older files]] — Done 2026-12-24: PR #44, squash commit 4c1d6d7. The number is removed from 5 files, 15 lines. Documentation Standard 1.1, Rule 7 lists every value to remove. The Git history is not rewritten (accepted risk, PR #43).
- [ ] [[Apply Device Configuration 1.2 and re-run validation]] — Done 2026-12-24: configuration applied under CR-0004 (PR #39). All 30 active tests passed: Phase 1 Validation Run and Phase 1 Internet Tests Run, both 2026-12-23 (PR #42, PR #43, squash commit f2e0aa0).
- [ ] [[Replacement VLAN 20 test host (blocks validation)]] — Done 2026-12-22: itc-uvy-ms01 chosen, live Linux from USB, nothing installed. 10.20.0.50 on core01 Gi1/0/3. Fallback: itc-uvy-esxi01 on Gi1/0/1.
- [ ] [[README status page]] — Done 2026-12-18: PR #38, squash commit f2935b6. README is the status page; decisions R1–R8 in the PR.
- [ ] [[Lab asset register and evidence baseline]] — Done 2026-12-18: PR #37, squash commit 5be3039. Register docs/asset-register.md v0.6; run records 2026-12-04, 12-11, 12-18; configs/network/. Open items moved to the cards "Triage survey findings" and "T470s baseline hardening"
- [ ] [[Change-Management SOP 1.1 — scope, lifecycle by type, approval evidence]] — Cancelled: superseded by lighter operating model (2026-11-06); PR #33 closed unmerged
- [ ] [[Retro Change Records — 10-02 disk swap, 10-06/07 rack work]]
- [ ] [[Operational Change Procedure 1.1 — backout choices and point of no return]]
- [ ] [[Operational Change Procedure]]
- [ ] [[Documentation Standard — approve and add document types]]
- [ ] [[PAW-01 Break-Glass End State (E4)]]
- [ ] [[Rack Inventory Verification]]
- [ ] [[Correct Asset Inventory and Project Structure sheet]] — Cancelled: premise invalid (inventory not in repo)
- [ ] [[Device Configuration Revision — management ACL and hardening]]
- [ ] [[Validation Plan Revision — V8 redesign]]
- [ ] [[Device Configuration Revision — bring-up deviations]]
- [ ] [[Phase 1 Network Fabric Bring-Up]]
- [ ] [[Validation and Handover]]
- [ ] [[Device Configuration and Bring-Up]]
- [ ] [[Routing and ACL Design]]
- [ ] [[VLAN and IP Address Plan]]
- [ ] [[Segmentation Design]]
- [ ] [[Physical Port Map Revision — WAN Topology and Lifeline Removal]]
- [ ] [[Physical Port Map and Rack Verification]]
- [ ] [[Update Master Document]]
- [ ] [[Repo bootstrap]]
- [ ] [[Write Project Charter]]
- [ ] [[Write Change-Management SOP]]
- [ ] [[Write Documentation Standard]]
- [ ] [[Populate docs/learning companions]]
- [ ] [[Write root README]]
- [ ] [[Write Phase 0 Learning Log entries]]
- [ ] [[Charter compliance pass and naming alignment]]




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%