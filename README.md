# Itchef Hybrid Project (IHPC)

*A hybrid-infrastructure lab on real hardware, built and run like real business infrastructure.*

## Status

**Now** (updated 2026-12-25)\
Preparing Phase 2: servers reset to a known baseline, 1 of 4 done (dc01), esxi02 cabling corrected · Next: repair itc-uvy-ms01, reset the other three, clean up the Backlog\
Open: itc-uvy-ms01 hardware health, no break-glass workstation

| Phase | Progress | Status |
|---|---|---|
| 0 Governance | `████████ 100%` | Closed 2026-11-06 |
| 1 Network | `████████ 100%` | Closed 2026-12-24 |
| 2 Identity | `░░░░░░░░   0%` | Next |
| 3 Compute | `░░░░░░░░   0%` | Not started |
| 4 Security & Monitoring | `░░░░░░░░   0%` | Not started |
| 5 Disaster Recovery | `░░░░░░░░   0%` | Not started |
| 6 Automation | `░░░░░░░░   0%` | Not started |
| 7 Containers | `░░░░░░░░   0%` | Not started |

<details>
<summary><b>Phase 1 Network</b> — closed, 5/5</summary>

Delivered: a network where the right machines talk to each other and the wrong ones get ignored. (VLANs, routing, ACLs, firewall, validated with real traffic.)

- ✅ [Fabric built and configured](docs/runs/2026-09-11-network-fabric-bringup.md)
- ✅ [Assets and running configs in the repo](configs/network/)
- ✅ [Device Configuration 1.2 applied](docs/changes/CR-0004-apply-device-configuration-1-2.md) (CR-0004, ACL fix)
- ✅ [Validation passed](docs/runs/2026-12-23-phase1-validation-run.md) (30 of 30 active tests, with the [internet tests](docs/runs/2026-12-23-phase1-internet-tests-run.md))
- ✅ [Phase 1 docs match reality](docs/design/validation-and-handover.md) (PR #45, with the open items handed to Phase 2)

</details>

<details>
<summary><b>Phase 0 Governance</b> — closed</summary>

Delivered: rules written before anything got plugged in. (Charter, Documentation Standard, Change Procedure.)\
Known drift: the Master Document. Fixed by the board card "Repo structure and navigation".

</details>

<details open>
<summary><b>Phase 2 Identity</b> — next</summary>

Goal: dc01 is a working domain controller with DNS and DHCP, and hybrid identity syncs.

</details>

<details>
<summary><b>Phase 3 Compute</b></summary>

Goal: hosts built to a documented standard, VMs placed by design, a hardened privileged access workstation.

</details>

<details>
<summary><b>Phase 4 Security & Monitoring</b></summary>

Goal: every tier boundary is enforced and watched; a failure raises an alert someone would see.

</details>

<details>
<summary><b>Phase 5 Disaster Recovery</b></summary>

Goal: a real recovery carried out and recorded.

</details>

<details>
<summary><b>Phase 6 Automation</b></summary>

Goal: approved changes applied by code; the console is the emergency path.

</details>

<details>
<summary><b>Phase 7 Containers</b></summary>

Goal: the cluster's state comes from Git; a merged PR alone deploys a change.

</details>

Sources of truth: [Board](docs/kanban-board.md) · [Asset register](docs/asset-register.md) · [Configs](configs/network/) · [Run records](docs/runs/)

## About

This is not a tutorial lab. It is a hybrid environment on real hardware: network first, then identity, compute, security and recovery. It is built to the standards of a production estate.

Things break here. Configurations go wrong and designs get revised. Every change goes through a written change process, and the breakage is recorded, not hidden.

## Start here

- **Why** → [Project Charter](docs/governance/project-charter.md)
- **The map** → [Master Document](docs/master-document.md) (known drift, see Phase 0)
- **The rules** → [Documentation Standard](docs/governance/documentation-standard.md) · [Operational Change Procedure](docs/procedures/operational-change-procedure.md)
- **Learning in the open** → [docs/learning/](docs/learning/)