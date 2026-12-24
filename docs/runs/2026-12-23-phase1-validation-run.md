# Phase 1 Validation Run 2026-12-23 — records the third bench session, which tested the corrected Phase 1 configuration with real traffic.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2026-12-24 · **Owner:** Ioannis Mintzivyris

## 2. Overview

The run of 2026-09-18 found that servers could reach the management segment. The corrected configuration was applied on 2026-12-22, but no traffic had been sent through it.

This session sent that traffic. A server in the Servers segment tried to reach a live machine in the management segment, and the core switch blocked it. The hole is closed, and this is now shown by test.

26 of the 30 active tests passed. None failed. The other four need the internet link and were not run, because the session ran out of time.

## 3. Scope

### In scope

- The results of the validation plan against Device Configuration 1.2.
- The findings and deviations of the session.

### Out of scope

- The change that opened the test ports, its checks and its departures. They are in CR-0005.
- Fixing any finding. Each fix is its own card.

## 4. Dependencies

- **Validation and Handover** (Approved 1.3) — the plan. Test identifiers refer to this version.
- **Device Configuration and Bring-Up** (Approved 1.2) — the configuration under test, applied under CR-0004.
- **CR-0005 Open the test ports** — the approval and the run sheet.

## 5. Deliverables

- **Results** — one for every test in the plan, or the reason it was not run (6.3).
- **Findings** (6.4) and **deviations** (6.5).
- **End state** (6.6) and **what is left** (6.7).

## 6. Detailed content

### 6.1 Session

| Item | Time |
|---|---|
| Prerequisites checked | 13:24 to 13:52 |
| Session open, repository checked | 18:36 |
| T470s on the phone hotspot | 18:53 |
| PDU-01 on | Between 18:55 and 18:58 (not noted). The itc-uvy-oob01 clock puts its start at about 18:57. |
| Console session | About 19:10 to 21:24 |
| Gi1/0/3 open | 20:16 to 21:19 |
| Gi0/8 open | 20:31 to about 21:14 |
| T470s offline (Part B) | 20:43 to about 21:10 |
| PDU-01 off | 21:25 |

**Servers at power-on:** only itc-uvy-ms01 started by itself. itc-uvy-dc01, itc-uvy-esxi01 and itc-uvy-esxi02 stayed off (owner statement). It was the same on 2026-12-22.

**Prerequisites, checked before the session**

- WAN cable: a white Cat6 cable was found and reaches both ends. It was not plugged in during this session.
- PAW-01 was started once without a cable. Login worked and the address was still set.
- Port-scan app: PortDroid on a Poco X8s phone. Over mobile data it showed ports 80 and 443 open on 1.1.1.1, so the app works. The scan of the router was not run.
- `scanme.nmap.org` did not answer from the mobile or the home network. It is not used as a control.

**Test hosts**

- itc-uvy-ms01, Ubuntu live from USB, 10.20.0.50 on core01 Gi1/0/3.
- PAW-01, a virtual machine on the T470s, 10.10.0.10 on oob01 Gi0/8.

### 6.2 Evidence

All output is in `docs/runs/evidence/2026-12-23/`, sanitised:

- `itc-uvy-core01-console.txt`, `itc-uvy-rtr01-console.txt`, `itc-uvy-oob01-console.txt`
- `ms01-paw01-t470s-screens.txt`, typed up from photos

The core01 clock is about 20 minutes fast. Its log times are UTC plus 20 minutes.

### 6.3 Results

**Management switch**

| ID | Result |
|---|---|
| V1 | PASS |
| V2 | PASS. VLAN 10 only. |
| V3 | PASS. Gi0/1 to 0/3 and Gi0/8 in VLAN 10, shut. |
| V4 | PASS. Gi0/9 trunk, VLAN 10 only, `switchport nonegotiate`. |

**Inter-VLAN routing**

| ID | Result |
|---|---|
| V5 | PASS |
| V6 | PASS. Vlan10, Vlan20 and Vlan30 up/up. |
| V7 | PASS. All three segments connected. |
| V8 | PASS. 10.20.0.1 and 10.30.0.1 reply. 10.10.0.1 fails, and the log names MGMT-IN. |
| V9 | PASS. 5 of 5. |

**Management default-deny**

| ID | Result |
|---|---|
| V10 | PASS |
| V11 | PASS. One deny line in each list. |
| V12 | **PASS.** From 10.20.0.50, the ping to 10.10.0.10 failed: 0 of 4, `Packet filtered` from 10.20.0.1. The target was alive: core01 held its hardware address, and logged traffic from it before the test (V28, 20:54) and after it (V23, 21:05). 10.10.0.1 replied 4 of 4, as designed. |
| V13 | **PASS.** MGMT-OUT went from no matches to 4, one for each packet. The log shows `MGMT-OUT denied icmp 10.20.0.50 -> 10.10.0.10`. |
| V28 | PASS. From PAW-01, the ping to 10.10.0.1 failed: 0 of 4. MGMT-IN went from 54 to 62, and the log names the ping. |
| V29 | PASS |
| V30 | PASS on all three devices. |

**Edge inbound-deny**

| ID | Result |
|---|---|
| V14 | PASS. One zone-pair, IN-OUT. |
| V15 | PASS |
| V16 | NOT RUN — time. Needs the internet link. |
| V17 | NOT RUN — time. Needs the internet link. |
| V18 | Retired in plan version 1.2. |

**NAT scoping** (NAT: translating private addresses to the public one)

| ID | Result |
|---|---|
| V19 | PASS |
| V20 | PASS. 10.20.0.0/24 only. |
| V21 | NOT RUN — time. Needs the internet link. |
| V22 | NOT RUN — time. Needs the internet link. |
| V23 | PASS, with a limit. From PAW-01, the ping to 8.8.8.8 failed, and the log shows `MGMT-IN denied icmp 10.10.0.10 -> 8.8.8.8`. The internet link was down, so the ping would have failed in any case. The log line is the proof, not the failed ping. |

**Transit link**

| ID | Result |
|---|---|
| V24 | PASS. Static access, VLAN 30. |
| V25 | PASS. 10.30.0.1 and 10.30.0.2, both up. |
| V26 | PASS. 5 of 5 in both directions. |
| V27 | PASS. Route to 10.20.0.0/24 only. |
| V31 | PASS. Default route via 10.30.0.2. |

### 6.4 Findings

**Finding 1 — itc-uvy-ms01 lost its BIOS settings.** At power-on it reset them to factory defaults (18:58). Its clock went back to 2001-01-01. The cause is not known. A weak battery on the system board is one possible cause. The settings held through the restarts that followed. Whether they survive with the power off is not tested.

**Finding 2 — a wrong clock stopped Ubuntu from starting.** Two starts from the USB stick did not reach the desktop. Both stopped at the same line, while reading the package list (first start: photo; second start: owner statement). Then only the clock was set, and the third start worked, with the same stick, port and menu choice as the second. The likely reason is that Ubuntu checks a signature with a date on it. This was not tested.

**Finding 3 — itc-uvy-ms01 has a failed memory module.** Processor 1, DIMM 12, uncorrectable error. The server leaves it out: Ubuntu saw 220 GiB. The owner knew of the fault, but it was not recorded. The Rack Inventory Verification Run (2026-10-02) gives 256 GB.

**Finding 4 — the itc-uvy-ms01 disk holds a Windows partition that was not shut down cleanly.** Ubuntu tried to open it at start-up and fell back to read-only. The plan says the disk is not used. That is not fully true for a live system.

**Finding 5 — `terminal length 0` left a line in the running configuration of itc-uvy-core01.** `length 0` appeared under `line con 0`. CR-0005 and the Lab Asset Survey Run 2026-12-18 say the command changes no configuration. It was not saved. The command was also used on the other two devices. itc-uvy-oob01 shows no such line. itc-uvy-rtr01 was not compared.

*Added 2026-12-24: this finding is wrong. The `length 0` line came from the comparison command, not from `terminal length 0`. In the next session the comparison showed the line again, and the running configuration, read straight afterwards, did not contain it. See Phase 1 Internet Tests Run 2026-12-23, Finding 3.*

**Finding 6 — the itc-uvy-core01 clock is not synchronised.** It is about 20 minutes fast. itc-uvy-oob01 has no set time. Log lines from different devices cannot be compared directly. Time was deferred in the design.

**Finding 7 — the MGMT-OUT counter counts blocked traffic.** CR-0005 left this open. Each blocked packet was counted.

**Finding 8 — the MGMT-IN counter alone is weak proof.** PAW-01 sent 41 background packets by itself before the first test. The log line names the test packet. The counter does not.

**Confirmed:** the itc-uvy-ms01 LOM1 cable leads to core01 Gi1/0/3. Only `eno1` came up when the port was opened. The Lab Asset Register has this path "per tag".

### 6.5 Deviations

1. **Order of tests.** The core01 tests that need no host, and all itc-uvy-rtr01 and itc-uvy-oob01 tests, were run while itc-uvy-ms01 was starting. The plan starts with the management switch alone. The results do not depend on the order.
2. **Internet tests left out.** itc-uvy-ms01 took about 75 minutes to become usable. The time that was left went to V12.

Departures from the CR-0005 steps are in its Outcome.

### 6.6 State at end of session

- Gi1/0/3 and Gi0/8 are shut. No configuration was saved. The rack is off.
- The itc-uvy-rtr01 WAN cable is unplugged. It lies on the owner's bench. It was labelled "WAN" after the session (owner statement).
- The management segment is closed in both directions, shown by traffic.
- The BIOS clock of itc-uvy-ms01 is set. Its other settings are at factory defaults.

### 6.7 What is left

- V16, V17, V21 and V22, and V23 again with the internet link up. They need a new change record.
- At the start of that session: read the itc-uvy-ms01 clock before Ubuntu is started, and check that no `length 0` line is in the running configuration of itc-uvy-core01 and itc-uvy-rtr01.
- Before power-off: read `show logging` on every device used. The log is lost when the power goes.

Phase 1 is not fully validated until these tests have run.

## 7. Acceptance criteria

- Every test in the plan has a result or a reason for not being run.
- V12 states how the target was shown to be alive.
- Every result can be traced to a line in the evidence files.
- What was not tested is stated.
- No password, full serial number, MAC address or public IP address appears.

## 8. References

- **Validation and Handover** — the plan executed.
- **CR-0005 Open the test ports** — the change, its checks and its departures.
- **CR-0004 Apply Device Configuration 1.2** — the configuration change tested here.
- **Phase 1 Validation Run (2026-09-18)** — the finding this run closes.
- **Lab Asset Register** — cable paths and hardware.
- **Privileged Access Log** — entry 9.