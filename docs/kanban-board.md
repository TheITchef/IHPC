---

kanban-plugin: board

---

## Backlog

- [ ] [[AD redundancy - DC02 and backup, no RAID1]]
    - Why: dc01 has one 600 GB disk, and there is no adapter for a second. Decision 2026-12-03, confirmed 2026-12-25: no RAID1, risk accepted. A second domain controller runs as a VM on ms01.
    - Condition: until DC02 runs, dc01 is backed up to the ST750 (encrypted), and one restore is tested.
    - Done when: DC02 replicates with dc01, and the restore test has a run record.
- [ ] [[Network device hardening - console auth, exec-timeout, PoE, Null0]]
    - Why: 2026-11-26, oob01 has no console login and no enable password. The design defers users (device-configuration.md line 80). Also: PoE off on unused ports, Null0 for unused 10.x on core01.
    - Done when: every network device asks for a login on the console, logs out idle sessions, and the design says so.
    - Also (2026-12-23): device clocks are not synchronised. core01 is about 20 minutes fast, oob01 has no set time.
    - Also (2026-12-23): itc-uvy-rtr01 has no firewall policy for traffic to the router itself (the self zone). It is protected only because no service listens. Decide on an outside-to-self policy.
    - Also (2026-12-25, CR-0009): core01 Gi1/0/34 now holds itc-uvy-esxi02 LOM1, but is still labelled UNUSED and has no VLAN.
    - Also (2026-12-03): core01 call-home active, stray switchport mode access on Gi1/0/40, leftover PnP files in flash. oob01 leftover dhcp-snoop file. rtr01 runs a 2015 IOS image.
- [ ] [[Privileged Access Log 1.1 — break-glass from another workstation]]
    - Why: the PN52 is gone. The Wi-Fi-off rule assumed two workstations (H4), and no break-glass workstation exists (H2).
    - Proposal: Wi-Fi may stay on for console-only sessions and stays off for Gi0/8. The PAW end of the cable is the single control.
    - Also (2026-12-24): the baseline (2026-10-08) and the document versions in the log are out of date. Test the phone as a backup console: USB adapter, console cable, terminal app.
    - Done when: the log's rules work with one workstation, published as version 1.1.
- [ ] [[Repo structure and navigation]]
    - Why: the Master Document has drifts D1-D12 (2026-11-26). Also covers README/CHANGELOG, Charter folders, an ADR home, and removing the Obsidian/ folder.
    - Done when: the Master Document matches git ls-files, and Obsidian/ is gone from the repo.
- [ ] [[VTP and spanning-tree design]]
    - Why: 2026-12-03, core01 and oob01 both run VTP server mode with an empty domain. Spanning-tree priorities are set (core01 4096, oob01 28672), but no design document covers VTP or spanning tree.
    - Done when: the design states the VTP mode and the spanning-tree root for every switch, and the devices match.
- [ ] [[Decision log and one-time harvest]]
    - Why: 2026-12-04, decisions made in chat threads did not reach the repo. Example to confirm: dc01 without RAID1, AD redundancy from a second DC as a VM (2026-12-03). This conflicts with the card "dc01 disk redundancy".
    - Done when: docs/decision-log.md exists, and every decision found in chat threads, notes and the paper notebook has a row or a card.
- [ ] [[Record the operating model in the repo]]
    - Why: the lighter operating model of 2026-11-06 lives only in the project instructions. The repo still names Operational Change Procedure 1.1 as the only rule.
    - Done when: a short governance note records the model, and the procedure points to it.
    - Also (2026-12-18, PR #38 R6): the README Now block and phase ticks are updated at every card close, in the board commit on main.

- [ ] [[Triage survey findings]]
    - Why: the asset survey (2026-12-04 to 12-18) recorded Findings 1-19 in its run records. Most are not yet on this board. Some belong to existing cards (CR-0004, network device hardening, VTP, Phase 1 Document Corrections).
    - Also: Finding 18 - note which servers start by themselves at the next power-on. Whether oob01 had a console session on 2026-12-03. PuTTY profile still has session logging on.
    - Also (2026-12-22, CR-0004): Findings 13 and 15 are fixed on the devices. Finding 18: only ms01 started by itself at this power-on, and again on 2026-12-23.
    - Also (2026-12-23): Finding 9 - the WAN switch is at factory default (owner statement), so its default password is still set.
    - Also (2026-12-24): the core01 list MGMT-IN counts each ping twice. Cause unknown, the block is not affected.
    - Done when: every finding is on a card or closed with a reason.
    - Also (2026-12-18, PR #38 R7): build the findings register docs/findings.md, IDs FND-nnn. Then add "Open findings: N" to the README Now block.
- [ ] [[T470s baseline hardening]]
    - Why: Finding 19 (2026-12-18). Daily account is a local administrator. Computer name not to the itc-uvy- pattern. BitLocker stays with its own card (D8).
    - Hyper-V enabled 2026-12-22.
    - Done when: separate admin account, daily account standard user, name set, recorded in the register.
- [ ] [[Cable tags - easier to read]]
    - Why: 2026-12-25 (CR-0008), the tags were hard to read, and two were first put on the cables of the wrong server.
    - Idea: one colour of tape per server, short text on both sides, 5 cm from the plug.
    - Done when: one way is chosen, and all server cables have it.


## Ready

- [ ] [[Backlog cleanup]]
    - Why: too many cards, some left from earlier iterations. First job after Phase 1, before any Phase 2 work.
    - Test per card: does Phase 2 fail or become unsafe without it? Yes: keep, in priority order. No: merge or delete.
    - Also: CR-0003 still says "Not verified" for its cable checks. The survey of 2026-12-11 answers most of them. Project instructions, sections 11 and 12, are out of date.
    - Done when: every card left is needed and has a priority, and the open-items list in Validation and Handover, 6.8, uses the same card names.
    - Handover 2026-12-25: paused for the rack day. Decided: baseline, esxi02 cabling, ms01 repair, AD redundancy. The other 8 Backlog cards are undecided. Still open: CR-0003 checks, project instructions 8, 11 and 12, the learning note, Validation 6.8.



## Priority



## WIP

- [ ] [[Reset All Servers to Baseline (normal change)]]
    - Why: servers and BMCs start from a known baseline (agreed 2026-10-08). Network devices keep their Phase 1 config.
    - Left: ms01 (CR-0011).
    - Handover 2026-12-26: next is CR-0011. No open branch. The text is reviewed but not on GitHub: it is only in the zip IHPC-CR-0008-0010-0011-reviewed on the T470s.
    - Correct in CR-0011 before approval: step 1, power first, then the KVM switch, and ms01 is started with its power button. Lab Asset Register is 1.4. Decide on the clock: it holds Swedish time, but Time Zone is UTC+0 and Time Format is UTC. The new iLO password is chosen and stored first.
    - Look for error 312 (Smart Storage Battery) at the next start of ms01. Seen once on 2026-12-25.
    - dc01: done 2026-12-25, CR-0007 (PR #46, squash commit d1634c0). Read Enable NIC once more before core01 Gi1/0/10 is opened.
    - esxi02 and esxi01: done 2026-12-26, CR-0010 (PR #49, squash commit c3906f3). Before oob01 Gi0/1 or Gi0/2 is opened: read Enable NIC again, test the new password and read the list of iDRAC users.
    - For the Phase 2 build of dc01: Boot Mode to UEFI before Windows is installed. Decide on Secure Boot and the TPM.
    - ms01: no factory reset of the iLO, it can delete the licence. Password and network are set by hand.
    - Also: read the ms01 iLO name and put it in the register. An old card called it itc-uvy-ms-01.
    - Done when: every server and BMC is at baseline, with its result in a change record.


## Review



## Done
- [ ] [[ms01 hardware health]] — Done 2026-12-25: CR-0008 (PR #48, squash commit dc1251e). New system batteries in ms01 and esxi01, failed memory module removed, ms01 has 224 GB. Both keep their clock without power. Module and old batteries still to be recycled.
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