# Phase 1 Internet Tests Run 2026-12-23 — records the fourth bench session, which ran the last Phase 1 validation tests with the internet link connected.

**Status:** Approved · **Version:** 1.0 · **Last updated:** 2026-12-24 · **Owner:** Ioannis Mintzivyris

## 2. Overview

Four tests of the validation plan had not been run, because they need the internet link. A fifth had passed with a limit, because the link was down.

This session connected the router to the internet for 42 minutes and ran all five. All passed. Servers reach the internet. Management does not. No open port was found on the router from outside.

Together with the run of the same evening, all 30 active tests in the plan have now passed.

## 3. Scope

### In scope

- The results of V16, V17, V21, V22 and V23.
- The findings and deviations of the session.

### Out of scope

- The change that connected the link and opened the ports, its checks and its departures. They are in CR-0006.
- The other 25 results. They are in the Phase 1 Validation Run 2026-12-23.
- Fixing any finding. Each fix is its own card.

## 4. Dependencies

- **Validation and Handover** (Approved 1.3) — the plan. Test identifiers refer to this version.
- **Device Configuration and Bring-Up** (Approved 1.2) — the configuration under test.
- **CR-0006 Internet tests** — the approval and the run sheet.

## 5. Deliverables

- **Results** for the five tests (6.3).
- **Findings** (6.4) and **deviations** (6.5).
- **End state** (6.6) and **what is left** (6.7).

## 6. Detailed content

### 6.1 Session

The session ran past midnight. It is filed under the date it started.

| Item | Time |
|---|---|
| Session open, repository checked | 22:43 to 22:45 |
| Preparation (P1 to P7) | 22:46 to 22:55 |
| PDU-01 on | About 22:57 (from the itc-uvy-oob01 clock) |
| Ubuntu running on itc-uvy-ms01 | 23:08 |
| Console session | About 23:09 to 00:40 |
| Gi1/0/3 open | About 23:12 to 00:21 |
| Gi0/8 open | 23:23 to about 00:36 |
| Internet link connected | 23:33 to 00:15 |
| T470s Wi-Fi off | 23:58 to about 00:27 |
| T470s connected to Gi0/8 | About 00:00 to 00:17 |
| PDU-01 off | 00:44 |

**Test hosts**

- itc-uvy-ms01, Ubuntu live from USB, 10.20.0.50 on core01 Gi1/0/3.
- PAW-01, a virtual machine on the T470s, 10.10.0.10 on oob01 Gi0/8.
- A phone on mobile data (Poco X8s, PortDroid app), as the view from outside.

### 6.2 Evidence

All output is in `docs/runs/evidence/2026-12-23-internet-tests/`, sanitised:

- `itc-uvy-core01-console.txt`, `itc-uvy-rtr01-console.txt`, `itc-uvy-oob01-console.txt`
- `ms01-paw01-t470s-screens.txt`, typed up from photos and owner statements

The router output for V22 and the first core01 output for V23 were also typed up from photos.

Device clocks are not synchronised. itc-uvy-core01 is about 20 minutes fast. itc-uvy-rtr01 is about 19 minutes slow.

### 6.3 Results

| ID | Result |
|---|---|
| V16 | **PASS.** From 10.20.0.50, the ping to 8.8.8.8 got 4 of 4 replies, and `https://www.kernel.org` opened in Firefox. |
| V17 | **PASS** (owner statement). From a phone on mobile data, the router's address did not answer by http or https. No open TCP port in 1–2000, 2001–2003, 4001–4003 and 6001–6003. The app had found open ports on 1.1.1.1 before the session. |
| V21 | **PASS.** The translation table lists 10.20.0.50 behind the public address. |
| V22 | **PASS.** While both hosts were sending, the table listed 10.20.0.50 and no address from 10.10.0.0/24. |
| V23 | **PASS, without the earlier limit.** PAW-01 sent 210 packets to 8.8.8.8 and got none back. In the same minutes, itc-uvy-ms01 sent 257 and got 257 back, so the link was up. The log names the rule: `MGMT-IN denied icmp 10.10.0.10 -> 8.8.8.8`. |

**What V17 does not show.** Only TCP ports were scanned, and not all of them. It shows that no service answered. It does not show that the firewall blocked anything, because no policy covers traffic to the router itself (CR-0006, 6.3).

### 6.4 Findings

**Finding 1 — itc-uvy-ms01 lost its BIOS settings again.** The power was off for about an hour and a half. At power-on, the "default configured" message appeared and the clock showed 2001-01-01. The clock does not survive a power-off. After it was set by hand, Ubuntu started at the first try, about 11 minutes after power-on. This supports the earlier conclusion that the wrong clock stopped Ubuntu.

**Finding 2 — Ubuntu ran one hour fast until the internet link was up.** The BIOS showed 22:09 at 23:06 Swedish time, which is correct in UTC to within 3 minutes. Ubuntu, which uses UTC, showed 23:19 at 23:16. With the link up, it corrected itself from an internet time server. The cause of the extra hour is not known. No result depends on it.

**Finding 3 — the comparison command adds a `length 0` line that is not in the configuration.** `show archive config differences` listed it on itc-uvy-core01 and itc-uvy-rtr01. The running configuration, read straight afterwards, does not contain it on either device. `terminal length 0` was not used in this session (owner statement). It did not happen on itc-uvy-oob01, which runs older software. This corrects Finding 5 of the Phase 1 Validation Run 2026-12-23 and departure 6 of CR-0005: the line came from the comparison, and there is no evidence that `terminal length 0` changed the configuration.

**Finding 4 — MGMT-IN counts each ping twice.** The log counted 420 packets for the 210 that PAW-01 sent. V28 showed the same earlier that evening: 8 for 4. The block is not affected. The cause is not known.

**Finding 5 — itc-uvy-rtr01 lists telnet (port 23) as listening, but it is not open from outside.** The configuration refuses remote logins on those lines (`transport input none`).

**Finding 6 — the provider's lease changed no settings this time.** The hostname, the time server setting and the static route were the same before and after. On 2026-09-11 the lease set a hostname and a time server on the erased router.

### 6.5 Deviations

1. **V17 scanned more ports than planned.** The ports used by reverse telnet (remote access to a serial line through the router) were added. The addition was approved on PR #43 before the start.

Departures from the CR-0006 steps are in its Outcome.

### 6.6 State at end of session

- Gi1/0/3 and Gi0/8 are shut. No configuration was saved. The rack is off.
- The itc-uvy-rtr01 WAN cable is unplugged at both ends.
- No cable connects the T470s to the lab.
- The itc-uvy-ms01 clock will be wrong again at the next power-on (Finding 1).

### 6.7 What is left

- No active test is left to run.
- The Phase 1 documents still differ from the lab (board card "Phase 1 Document Corrections").
- Findings 1 to 4 go to their board cards.

## 7. Acceptance criteria

- V16, V17, V21, V22 and V23 each have a result.
- V23 states how the internet link was shown to be up during the test.
- Every result can be traced to a line in the evidence files, or is marked as an owner statement.
- What was not tested is stated.
- No password, full serial number, MAC address or public IP address appears.

## 8. References

- **Validation and Handover** — the plan executed.
- **CR-0006 Internet tests** — the change, its checks and its departures.
- **Phase 1 Validation Run 2026-12-23** — the other 25 results, and the finding corrected here.
- **CR-0005 Open the test ports** — the departure corrected here.
- **Phase 1 Network Fabric Bring-Up (2026-09-11)** — the earlier effect of the provider's lease.
- **Privileged Access Log** — entry 10.
