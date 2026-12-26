---

kanban-plugin: board

---

## Backlog

- [ ] [[T470s hardening and access rules]]
    - Priority: 3
    - Why: the disk is not encrypted, the daily account is an administrator, and the Wi-Fi rule does not work with one laptop.
    - Before the domain is created: BitLocker and the standard user.
    - Done when: BitLocker is on, the daily account is a standard user, the computer name is set, raw evidence has a second, encrypted copy, and Privileged Access Log 1.1 is published with a correct baseline and a tested or rejected phone console.
- [ ] [[dc01 - first domain controller]]
    - Priority: 4
    - Why: Phase 2 starts here. dc01 is at baseline, with no operating system.
    - Handover 2026-12-26: seven decisions are in CR-0012 (Draft 0.1), branch `feature/dc01-build-plan`, commit 88d3ca0, not merged. Next: answer its open points (6.6), then write the steps, backout and checks. No work starts before the plan is approved.
    - Before core01 Gi1/0/10 is opened: read that the iDRAC network is off, and the list of users. Its new password cannot be tested while the network is off (CR-0007).
    - At the first power-on: note which servers start by themselves.
    - Done when: Windows Server runs on dc01, the domain exists, DNS and DHCP answer, and the as-built notes are in the repo.
- [ ] [[AD redundancy - DC02 and backup, no RAID1]]
    - Priority: 5
    - Why: dc01 has one disk. No RAID1, risk accepted (2026-12-03, confirmed 2026-12-25).
    - Until DC02 runs: dc01 is backed up to the ST750 (encrypted), and one restore is tested.
    - ms01 gets Windows Server 2022 Datacenter, DC02 gets Standard, both evaluation (decided 2026-12-26).
    - Decide before Windows is installed on ms01: Secure Boot, and disk encryption without a TPM.
    - Before oob01 Gi0/3 is opened: read that the iLO network is off, its name, the list of users and the permissions of Administrator. The new password can only be tested once that network is on.
    - Watch for error 312 on ms01 at every start.
    - Done when: ms01 runs Hyper-V, DC02 runs there as a VM and replicates with dc01, and the restore test has a run record.
- [ ] [[Network device hardening]]
    - Priority: 6
    - Console login and idle logout, VTP and spanning tree (VLAN 20 included), clocks, PoE off on unused ports, Null0 for unused 10.x on core01.
    - Leftovers: core01 Gi1/0/34 label and VLAN, call-home, access mode on Gi1/0/40, PnP files. oob01 dhcp-snoop file. rtr01 IOS image from 2015.
    - Done when: the devices and the design match.
- [ ] [[Later - ideas for when there is budget]]
    - No priority. Cable tags that are easier to read, a second patch panel, coloured patch cables.


## Ready



## Priority



## WIP

- [ ] [[WAN protection - rtr01 and the D-Link switch]]
    - Priority: 2
    - Why: Windows on dc01 must activate over the internet within 10 days of the install. Until this is done, the WAN cable stays out.
    - rtr01: a rule for internet traffic to the router itself.
    - D-Link WAN switch: a new password, and a check of the firmware. The home internet runs through it (ports 1 and 2).
    - Done when: both are changed under a change record and tested, and the home internet works.
    - Handover 2026-12-26, 23:15: Part B (the router) is completed, all 11 checks passed. The rule is saved on the router, the WAN cable is out, the rack is off. Six documents are corrected. All of it is on branch `feature/wan-protection-plan`, commit a908fac, PR #53. Next, in a new thread: the owner reads Routing and ACL Design 1.3 and Device Configuration 1.5 as a whole, on paper. Then squash-merge PR #53, delete the branch, close the card, update the README. Open: run V14 and V15 again when the router is next on. Check server traffic past the new rule when dc01 first goes online. The old D-Link firmware is in Documents\CR-0013 on the T470s, delete it when the card closes.



## Review



## Done
- [ ] [[Phase 2 server build - decisions and open checks]] — Done 2026-12-26: the seven dc01 decisions are in CR-0012 (Draft 0.1, branch `feature/dc01-build-plan`, commit 88d3ca0). Re-scoped: the checks at the rack moved to "dc01 - first domain controller", the ms01 decisions and checks to "AD redundancy - DC02 and backup, no RAID1". New card "WAN protection - rtr01 and the D-Link switch", split from "Network device hardening". Next: that card.
- [ ] [[Operating model and Master Document]] — Done 2026-12-26: PR #52, squash commit 6698e52. Master Document 1.2 (working rules, repo map), Operational Change Procedure 1.4 (one change record per server build), Change-Management SOP 1.1, `Obsidian/` removed. Next: "Phase 2 server build - decisions and open checks".
- [ ] [[Backlog cleanup]] — Done 2026-12-26: 11 cards became 7, six with a priority (commit 6f94bae). PR #51, squash commit ce4ee1a: CR-0003 check results, card names in two documents, Asset Register 1.6, learning note. Open survey findings are on their cards. Findings 1 and 4 (one power feed, core01 on one strip) are accepted risks. The other findings are fixed, or closed with no effect on Phase 2. Next: "Operating model and Master Document".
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