---

kanban-plugin: board

---

## Backlog

- [ ] [[Replacement VLAN 20 test host (blocks validation)]]
    - Why: the PN52 was the VLAN 20 test host and is sold. Validation (E2) needs a host in VLAN 20.
    - Done when: a replacement is chosen and named on this card.
- [ ] [[Network device hardening - console auth, exec-timeout, PoE, Null0]]
    - Why: 2026-11-26, oob01 has no console login and no enable password. The design defers users (device-configuration.md line 80). Also: PoE off on unused ports, Null0 for unused 10.x on core01.
    - Done when: every network device asks for a login on the console, logs out idle sessions, and the design says so.
    - Also (2026-12-03): core01 call-home active, stray switchport mode access on Gi1/0/40, leftover PnP files in flash. oob01 leftover dhcp-snoop file. rtr01 runs a 2015 IOS image.
- [ ] [[Phase 1 Document Corrections]]
    - Why: the documents do not match the lab. Known: the port map labels the T470s as PAW-02. To verify: core01 is 48P, esxi01 has 8 NICs, the iLO name itc-uvy-ms-01, dc01 iDRAC placement.
    - Done when: the Phase 1 design documents match the devices after validation.
    - Verified 2026-12-03: core01 is WS-C3850-48P (show version). The port map still says 48T.
    - Stale facts known 2026-12-04, not to be trusted until fixed: Operational Change Procedure 6.7 names the PN52 as break-glass workstation. The Privileged Access Log baseline (2026-10-08) is out of date. Project instructions section 11 (esxi01 "ESXi 8.0", dc01 RAID1). Each is corrected against the asset register.
- [ ] [[Privileged Access Log 1.1 — break-glass from another workstation]]
    - Why: the PN52 is gone. The Wi-Fi-off rule assumed two workstations (H4), and no break-glass workstation exists (H2).
    - Proposal: Wi-Fi may stay on for console-only sessions and stays off for Gi0/8. The PAW end of the cable is the single control.
    - Done when: the log's rules work with one workstation, published as version 1.1.
- [ ] [[Reset All Servers to Baseline (normal change)]]
    - Why: servers and BMCs start Phase 2 from a known baseline (agreed 2026-10-08). Network devices keep their Phase 1 config.
    - Done when: every server and BMC is at baseline, with a change record.
- [ ] [[dc01 disk redundancy]]
    - Why: dc01 becomes the domain controller in Phase 2 and has no disk redundancy yet. Plan: 2x 300 GB SAS once a second 3.5" to 2.5" adapter is available.
    - Done when: dc01 runs on mirrored disks (RAID1) before AD is installed.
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


## Ready

- [ ] [[Apply Device Configuration 1.2 and re-run validation]]
    - Status 2026-12-03: read-only surveys done on all three devices (PAL entries 2, 3, 4). Saved config matches running config on all three.
    - Drift vs Device Configuration 1.2: core01 - web server on, vty lines open, MGMT-OUT ACL missing, Vlan1 not shut, no nonegotiate on Gi1/0/48. oob01 - web server on, vty lines open, Gi0/8 description. rtr01 - Gi8 description missing; leftover VLAN 10 to remove.
    - Next (superseded 2026-12-04, see Paused): write CR-0004 (normal change, all three devices, save config after) and review the plan before any work. Validation stays blocked by H1.
    - Paused 2026-12-04: waits for the card "Lab asset register and evidence baseline" (gate, decision 2026-12-04). The survey record v0.1 and the PuTTY logs of 26 Nov - 3 Dec were never committed, and the logs have gaps. They are not evidence. When this card resumes, each before state is read again by pasted console output, then CR-0004 is written.


## Priority



## WIP

- [ ] [[Lab asset register and evidence baseline]]
    - Why: the repo has no single verified list of what the lab holds. Phase 1 was built on assumed hardware (core01 recorded as 48T; the old inventory was wrong for 3 of 4 servers). Facts are spread over run records, chat and laptop logs. Decision 2026-12-04: this card is a gate. No build work, CR-0004 included, until it is done.
    - In: one night survey of everything in the lab, recorded as found: the rack, every item, every data cable (both ends, label), every power cord (device to PDU outlet), PDUs, patch panel, spares, console cables, the T470s, the unmanaged WAN switch. Network devices and servers are powered and read. Nothing is re-plugged or changed.
    - In: method. Claude asks one question at a time, the owner observes and answers. Console output is pasted in full; no session logs. Each block is saved on the branch and pushed before the next.
    - In: docs/asset-register.md (type Register), a run record, sanitised outputs, and one running config file per network device. Serial numbers are shortened to the last four characters.
    - Out: fixing any finding (each becomes a card). Any change to a device or cable.
    - Done when: every item and every cable has a row; every fact has a date and an evidence pointer, or says unknown; no fact rests only on chat, memory or a laptop log; section 11 of the project instructions points to the register.
    - Skill evidence: configuration management (CMDB). Q1: How do you know what is in your environment, and how do you keep that list accurate? Q2: You inherit an undocumented server room. What do you do in week one?
    - Status 2026-12-04: card created. Next: night session in blocks - A physical walk-down, B switches, C router, D servers, E T470s, F close. Prep: monitor and keyboard for the servers, USB stick for the Dell exports.
    - Handover 2026-12-04 21:15: Block A part 1 (power walk-down) done. Branch feature/lab-asset-register, commit d364c1c: docs/asset-register.md v0.1 and docs/runs/2026-12-04-lab-asset-survey.md v0.1. Deviation 1: screen power cable moved during the survey, recorded. Findings F1 (Perel strip daisy-chained, core01 has no power redundancy), F2 (T470s not encrypted), F3 (raw evidence single copy): cards not yet created. Open: both files lack a final newline, fix on next edit. Raw evidence: C:\IHPC-raw\2026-12-04\. Next: Block A part 2, starting with the rack make and model, then wall sockets, PDU-02 bars, data cables, patch panel, UPS, spares, console cables, T470s, WAN switch.
    - Addendum 2026-12-04 21:40: run record v0.2, commit 0817836. Adds Deviation 2 (core01 power cords moved during the survey) and the 2026-12-03 power moves of the network devices. Open: correction rows for PAL entries 3 and 4; whether oob01 had a console session on 2026-12-03. Rule from tonight: the lab is do-not-touch unless a card or change record covers the action.
    - Handover 2026-12-11 18:25: Block A part 2 done. Branch feature/lab-asset-register, commit 2c9a082: docs/asset-register.md v0.2 (verified date on every row, new evidence code S) and docs/runs/2026-12-11-lab-asset-survey.md v0.1 (rule: one run record per session date). The 12-04 open item on final newlines is fixed. Deviation 1 (12-11): rack moved forward during the survey, not reverted. Findings 4-8: one power feed and PDU-02 without input cord; esxi02 cabling differs from the design (LOM2 ends at PP05, LOM1 on oob01, iDRAC not cabled); PP23/24 front cords lead nowhere; mixed cable-tag conventions; Physical Port Map does not match the panel. Cards not yet created. Raw evidence: C:\IHPC-raw\2026-12-11\. Open: whether the rack goes back by the wall; where the PDU-02 input cord is. Next: Block A part 3 - U30 shelf items, UPS, spares, console cables and USB hub, loose grey USB cable, T470s, unmanaged WAN switch.
    - Handover 2026-12-18 18:10: Session 1 done (Groups 1-3). Branch feature/lab-asset-register, commits 11bd9d2 and 78ece70: register v0.4, run record 2026-12-11 v0.2, run record 2026-12-18 v0.2, configs/network/ (running configs of core01, oob01, rtr01), docs/runs/evidence/2026-12-18/, Privileged Access Log rows 5-7 (row 5 = today 16:54-17:44, rows 6-7 correct entries 3 and 4). Deviation 1: servers kept running for link checks, then forced off with a long press (D5 said short press). Findings 9-16 not yet on the board. Card scope correction: the WAN switch is managed (Finding 9), not unmanaged. Raw evidence: C:\IHPC-raw\2026-12-11\ and C:\IHPC-raw\2026-12-18\. Open: register 6.16 (servers incl. BIOS power recovery and per-tag far ends, T470s, PDU-02 cord and output numbers, spare cable bags, WAN switch socket, console cable makes, screen dark at power-on); whether oob01 had a session on 2026-12-03; PuTTY profile still has session logging on. Next: Session 2 - Group 4, servers via screen and KVM; check first why the screen stayed dark.
    - Handover 2026-12-18 20:10: Session 2 done (Group 4, servers). Branch feature/lab-asset-register, commits 81de022, 5aa48fd, 9f6b2d7: register v0.5 (6.16 Servers), run record 2026-12-18 v0.4. Planned change 1: screen cord put back on PDU-01-BAR2 outlet 4. Findings 17 (screen cord swapped, no record) and 18 (servers set to Last, yet most started after a long-press off). Per-tag ends: no tag at the server end; confirm by link state under CR-0004. Raw photos: C:\IHPC-raw\2026-12-18\. Open: register 6.17 (T470s, PDU-02 cord and output numbers, spare cable bags, WAN switch socket, console cable makes); Finding 18 check at next power-on; oob01 session on 2026-12-03; PuTTY logging still on. Next: Session 3 - finish 6.17, then PR, squash-merge, card closed.

## Review



## Done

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
