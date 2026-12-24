---

kanban-plugin: board

---

## Backlog

- [ ] [[Network device hardening - console auth, exec-timeout, PoE, Null0]]
    - Why: 2026-11-26, oob01 has no console login and no enable password. The design defers users (device-configuration.md line 80). Also: PoE off on unused ports, Null0 for unused 10.x on core01.
    - Done when: every network device asks for a login on the console, logs out idle sessions, and the design says so.
    - Also (2026-12-23): device clocks are not synchronised. core01 is about 20 minutes fast, oob01 has no set time.
    - Also (2026-12-23): itc-uvy-rtr01 has no firewall policy for traffic to the router itself (the self zone). It is protected only because no service listens. Decide on an outside-to-self policy.
    - Also (2026-12-03): core01 call-home active, stray switchport mode access on Gi1/0/40, leftover PnP files in flash. oob01 leftover dhcp-snoop file. rtr01 runs a 2015 IOS image.
- [ ] [[Phase 1 Document Corrections]]
    - Why: the documents do not match the lab. Known: the port map labels the T470s as PAW-02. To verify: core01 is 48P, esxi01 has 8 NICs, the iLO name itc-uvy-ms-01, dc01 iDRAC placement.
    - Done when: the Phase 1 design documents match the devices after validation.
    - Verified 2026-12-03: core01 is WS-C3850-48P (show version). The port map still says 48T.
    - Also (2026-12-23): validation plan 1.3, 6.9.2 says the PAW-01 VM is not built yet. It is built (PR #41).
    - Also (2026-12-23, validation run): the itc-uvy-ms01 LOM1 cable to core01 Gi1/0/3 is confirmed by link state (register 6.9 says "per tag"). itc-uvy-ms01 has 220 GiB usable memory, not 256 GB. SC-01 worked once and can become an active standard change.
    - Also (2026-12-23): validation plan 6.5 says the missing outside-to-inside policy protects the edge. That covers traffic through the router, not to its own address (V17). Asset register 6.11 still says the WAN cable is in the spare bags: it is on the bench, labelled "WAN".
    - Also (2026-12-24): Finding 5 of the validation run 2026-12-23 is wrong. The comparison command adds the `length 0` line, not `terminal length 0`.
    - Also (2026-12-24): validation plan 1.3, 6.8 still says the management posture is not validated. It now is.
    - Handover 2026-12-24: this is the last item before Phase 1 closes. Nothing started, no open branch. First step: list every known correction against its document.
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
    - Also (2026-12-18, PR #38 R6): the README Now block and phase ticks are updated at every card close, in the board commit on main.

- [ ] [[Triage survey findings]]
    - Why: the asset survey (2026-12-04 to 12-18) recorded Findings 1-19 in its run records. Most are not yet on this board. Some belong to existing cards (CR-0004, network device hardening, VTP, Phase 1 Document Corrections).
    - Also: Finding 18 - note which servers start by themselves at the next power-on. Whether oob01 had a console session on 2026-12-03. PuTTY profile still has session logging on.
    - Also (2026-12-22, CR-0004): Findings 13 and 15 are fixed on the devices. Finding 18: only ms01 started by itself at this power-on, and again on 2026-12-23.
    - Also (2026-12-23): Finding 9 - the WAN switch is at factory default (owner statement), so its default password is still set.
    - Also (2026-12-24): the core01 list MGMT-IN counts each ping twice. Cause unknown, the block is not affected.
    - Done when: every finding is on a card or closed with a reason.
    - Also (2026-12-18, PR #38 R7): build the findings register docs/findings.md, IDs FND-nnn. Then add "Open findings: N" to the README Now block.
- [ ] [[ms01 hardware health]]
    - Why: 2026-12-23, itc-uvy-ms01 reset its BIOS settings to defaults at power-on and its clock went back to 2001. The wrong clock stopped Ubuntu from starting. Processor 1, DIMM 12 has failed. The Windows partition on its disk was not shut down cleanly. Source: Phase 1 Validation Run 2026-12-23, Findings 1 to 4.
    - Also (2026-12-24): the clock was lost again after about 1.5 hours without power. Until this is fixed, set it before every start of Ubuntu. Ubuntu also ran one hour fast, cause unknown.
    - Done when: the cause of the reset is known (battery checked), the settings survive a power-off, the failed module is removed or replaced, and the register is updated. Before itc-uvy-ms01 hosts anything.
- [ ] [[T470s baseline hardening]]
    - Why: Finding 19 (2026-12-18). Daily account is a local administrator. Computer name not to the itc-uvy- pattern. BitLocker stays with its own card (D8).
    - Hyper-V enabled 2026-12-22.
    - Done when: separate admin account, daily account standard user, name set, recorded in the register.


## Ready







## Priority



## WIP

- [ ] [[Sanitise certificate names in older files]]
    - Why: the number in the self-signed certificate names holds part of a device's MAC address (Documentation Standard, Rule 7). 15 lines in 5 files: 2 in configs/network/, 3 in docs/runs/evidence/. The Git history is not rewritten (accepted 2026-12-24, PR #43).
    - Done when: no file on main holds the number, and the sanitising rule names it.
    - Handover 2026-12-24: next card. Nothing started, no open branch. The new evidence of CR-0006 is already clean.
    - WIP 2026-12-24: desk session. Goal: the number removed from the 5 files, and the rule added.

## Review



## Done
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
