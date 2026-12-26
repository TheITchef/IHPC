# Master Document — says how the project works and where things are.

**Status:** Approved · **Version:** 1.2 · **Last updated:** 2026-12-26 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This is the map and the rulebook of the project. It shows where things are in the repository, how work moves on the board and in Git, and which working rules apply.

The project is a hybrid lab on real hardware, run like the infrastructure of a small business. Why it exists is in the Project Charter. The project phases, their goals and their status are in the README.

**Version 1.2** is a full rewrite. It adds the working rules and corrects the repository map. The general theory, mostly about Active Directory, is removed. It stays in the Git history, in version 1.1.

## 3. Scope

Covers the repository map, the board, the Git workflow, the tools, and the working rules.

Does not cover how documents are written (see Documentation Standard), how the lab itself is changed (see Operational Change Procedure), or the design of any system (see `docs/design/`).

## 4. Dependencies

None.

## 5. Deliverables

- A map of the repository.
- The board columns and their meaning.
- The Git workflow.
- The working rules, with the test for how carefully a change is reviewed.

## 6. Detailed content

### 6.1 Where things are

| Place | What it holds |
|---|---|
| `README.md` | The front page: phases, goals, status, and what happens now. |
| `docs/kanban-board.md` | The board: every card, and where it stands. |
| `docs/asset-register.md` | Every device, disk and cable in the lab. |
| `docs/governance/` | Project Charter, Documentation Standard, Change-Management SOP. |
| `docs/procedures/` | How to do a task safely. Holds the Operational Change Procedure. |
| `docs/design/` | How the lab is designed and built. One document per phase, from Phase 2. |
| `docs/changes/` | Change records: the plan and the result of each change to the lab. |
| `docs/runs/` | Run records: tests, surveys and their evidence. Also the Privileged Access Log. |
| `docs/learning/` | Learning notes and teaching material. Not controlled. |
| `configs/` | Running configurations of the devices, without secrets. |

`CHANGELOG.md` is empty and not in use. The Git history does that job.

### 6.2 The board

A card is one piece of work. It moves from left to right:

| Column | Meaning |
|---|---|
| Backlog | Known work, with a priority. |
| Ready | Everything needed to start is in place. |
| Priority | Next to be done. |
| WIP | Being worked on now (work in progress). |
| Review | Finished, waiting for review. |
| Done | Closed, with a pointer to the result. |

A card may skip a column. One card is in WIP at a time. Two is the maximum, and only when agreed.

### 6.3 The Git workflow

Git keeps the history of every file. GitHub holds the public copy and the pull requests (PRs, proposals to merge a branch into `main`). The board is a text file in the repository.

One task is one branch, one deliverable, and one commit on `main`.

1. Move the card to WIP on `main`, and push.
2. Cut a branch from `main`, named `feature/<what-it-delivers>`.
3. Do the work on the branch. Stage files by name, never all at once.
4. Push the branch and open a PR.
5. Review it (6.4), then squash-merge it (all commits of the branch become one).
6. Delete the branch.
7. Move the card to Done and update the README on `main`.

A commit for a task has three lines:

```
Task: <task>
Status: <status>
Summary: <what it delivers>
```

A commit for the board has one line that starts with `Board:`.

Only the board and the README status are edited directly on `main`. Everything else goes through a branch.

### 6.4 Review and approval

**The merged PR is the approval.** The branch already carries the new version number, the date and the status Approved. Until the merge, the text on `main` is the one that counts.

The care follows the importance of the change. The test: **does it change a rule, a design or a decision?**

| | Yes: important | No: trivial |
|---|---|---|
| Examples | A new rule, a changed IP plan | A typo, a broken link, a serial number in the register |
| Review | The whole document is read once, on paper | The changed lines are read |
| Print | At review, and again after the merge | None |

If in doubt, it is important. Important means one careful read, not more rounds.

A plan in a change record is different. It is approved before the work starts (see Operational Change Procedure, 6.5).

### 6.5 Working rules

1. **Build first, document after.** As-built notes are written once the thing works. A change to the lab still needs its approved plan first.
2. **One document per phase, not per card.** A card is a work item.
3. **Configurations and scripts in the repository are the primary record** of how the lab is set up.
4. **The Git history and the PRs are the record of document changes.** There are no commits that only change a status.
5. **Documentation takes at most about 20% of the lab time.**
6. **Approved documents are fixed when their area is touched,** not before.
7. **Learning notes stay informal.**
8. **If two decisions conflict, stop and discuss it first.** The newer one usually applies, but check the reasons for both. The result is recorded as in rule 9.
9. **A decision is recorded in its change record or in the phase document.** There is no separate decision log.
10. **The Now block in the README is updated every time a card closes.**

## 7. Acceptance criteria

- Every folder in 6.1 exists in the repository, and every tracked folder under `docs/` is in the map.
- The board columns in 6.2 match the board.
- The Git workflow states what may be edited directly on `main`.
- The review test can be answered with yes or no.
- Every rule in 6.5 that asks for a record names where the record is kept.
- The document holds no phase status and no system design.

## 8. References

- **README** — the phases, their goals and their status.
- **Project Charter** — why the project exists.
- **Documentation Standard** — how documents are written.
- **Change-Management SOP** — status values and version numbers of documents.
- **Operational Change Procedure** — how the lab itself is changed.
