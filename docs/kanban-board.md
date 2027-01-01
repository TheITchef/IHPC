---

kanban-plugin: board

---

## Backlog

- [ ] [[AD redundancy - DC02 and backup, no RAID1]]
    - Priority: 5
    - Why: dc01 has one disk. No RAID1, risk accepted (2026-12-03, confirmed 2026-12-25).
    - Until DC02 runs: dc01 is backed up to an encrypted disk, and one restore is tested. Not the ST750: it holds private files (CR-0014). Candidate: SD-04 in a USB case. Read its content and health first.
    - ms01 gets Windows Server 2022 Datacenter, DC02 gets Standard, both evaluation (decided 2026-12-26).
    - Decide before Windows is installed on ms01: Secure Boot, and disk encryption without a TPM.
    - Before oob01 Gi0/3 is opened: read that the iLO network is off, its name, the list of users and the permissions of Administrator. The new password can only be tested once that network is on.
    - Watch for error 312 on ms01 at every start.
    - Done when: ms01 runs Hyper-V, DC02 runs there as a VM and replicates with dc01, and the restore test has a run record.
- [ ] [[Network device hardening]]
    - Priority: 6
    - Console login and idle logout, VTP and spanning tree (VLAN 20 included), clocks, PoE off on unused ports, Null0 for unused 10.x on core01.
    - Leftovers: core01 Gi1/0/34 label and VLAN, call-home, access mode on Gi1/0/40, PnP files. oob01 dhcp-snoop file. rtr01 IOS image from 2015.
    - Decide if the router's own outbound traffic is limited (Routing and ACL Design, 6.4).
    - Faster rollback: test `configure replace`. Not tested, risk accepted 2027-01-01. Until then: erase and rebuild.
    - Idea: test router rules behind the home router first, before the real internet line.
    - Done when: the devices and the design match.
- [ ] [[AD practice domain]]
    - Priority: 7
    - Why: practise faults that must never hit the real domain. Examples: a read-only domain controller, broken replication, lost FSMO roles, forest recovery.
    - Its own domain on its own isolated network, as VMs on ms01. Not in VLAN 20.
    - Done when: the practice domain runs, and one fault is caused, fixed and written down.
- [ ] [[Later - ideas for when there is budget]]
    - No priority. Cable tags that are easier to read, a second patch panel, coloured patch cables, a NAS (network storage) for backups.


## Ready



## Priority



## WIP

- [ ] [[dc01 - first domain controller]]
    - Priority: 4
    - Why: Phase 2 starts here. dc01 is at baseline, with no operating system.
    - Handover 2027-01-01: the plan is approved. CR-0012 1.0, PR #55, branch `feature/dc01-build-plan`, commit ef8dad9. The PR stays open until the build is done.
    - Next: part A at the desk. The Windows ISO, the disk controller driver, the install stick, the scripts and the passwords. Then the rack.
    - Done when: Windows Server runs on dc01, the domain exists, DNS and DHCP answer, and the as-built notes are in the repo.


## Review



## Done
- [ ] [[T470s hardening and access rules]] — Done 2027-01-01: CR-0014, PR #54, squash commit 9faa684. The disk is encrypted with a PIN at start, daily work is a standard user, and `itc-admin` is the administrator. The laptop is called itc-uvy-ws01. The raw evidence has a second, encrypted copy. Privileged Access Log 1.1 has new access rules. The phone console is rejected, no break-glass workstation is an accepted risk. Learned: group changes count from the next sign-in. Next: "dc01 - first domain controller".
- [ ] [[WAN protection - rtr01 and the D-Link switch]] — Done 2027-01-01: CR-0013, PR #53, squash commit 796216b. The router drops internet traffic to itself, except DHCP answers and replies to its own traffic. The WAN switch has new firmware and a new password, and unused ports are off. The documents were read on paper and corrected. Learned: the saved switch configurations do not hold the VLANs, so a rebuild needs both (Device Configuration, 6.5). Next: "T470s hardening and access rules".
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