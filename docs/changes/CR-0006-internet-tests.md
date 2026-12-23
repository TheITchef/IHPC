# CR-0006 Internet tests — plans and records the temporary connections needed for the last Phase 1 validation tests.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2026-12-24 · **Owner:** Ioannis Mintzivyris

## 2. Overview

On 2026-12-23, 26 of the 30 active validation tests passed. The other four need the internet link and were not run. A fifth passed with a limit, because the link was down.

This change connects the router to the internet and opens two switch ports, for one session. It shows three things with real traffic: servers can reach the internet, management cannot, and the internet cannot open a connection to the router. At the end, everything is returned to how it was. Nothing is saved on the devices.

## 3. Scope

### In scope

- Tests V16, V17, V21 and V22, and V23 again with the internet link up.
- Connecting and disconnecting the itc-uvy-rtr01 WAN cable (WAN: the link to the internet provider).
- Opening and shutting itc-uvy-core01 Gi1/0/3 and itc-uvy-oob01 Gi0/8, and connecting the itc-uvy-oob01 port 8 cable to the T470s.
- Setting the itc-uvy-ms01 clock, only if it is wrong.

### Out of scope

- Test results. They go in a run record in `docs/runs/`.
- Fixing anything a test finds. A fix is its own change.
- The itc-uvy-ms01 hardware faults (board card "ms01 hardware health").
- Any change to the WAN switch (D-Link) other than using one empty port.

## 4. Dependencies

- **Validation and Handover** (Approved 1.3) — the tests, their expected results and the session rules in 6.1.
- **Operational Change Procedure** (Approved 1.1) — the process this change follows.
- **Lab Asset Register** (Draft 0.7) — cable paths and ports.
- **Privileged Access Log** (Approved 1.0) — holds the session entry.
- **Running configs of 2026-12-22** (`configs/network/`) — the before state.

## 5. Deliverables

- The router on the internet and two test hosts connected, for one session.
- A run sheet (6.5) that works without internet access.
- The before state restored, with proof from all three network devices.
- A completed Outcome and Post-implementation review in this record.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0006 |
| Type | Normal. Opening Gi0/8 (SC-01) is not yet an active standard change, so it is covered here. |
| Priority | P3. Impact high: the internet edge and the management segment (Tier 0) are involved. Urgency low: the router is not connected and the rack is off between sessions. |
| Devices affected | itc-uvy-core01, itc-uvy-oob01, itc-uvy-rtr01, itc-uvy-ms01 (clock only, if wrong) |
| Date raised | 2026-12-23 |
| Planned date | The first session after plan approval. The owner decides the time. The actual date goes in the Outcome. |
| Privileged Access Log entry | 10 (added after the session) |

### 6.2 Reason

- Phase 1 is not fully validated until these tests have run (Phase 1 Validation Run 2026-12-23, 6.7).
- Test ports are opened only under an approved change record (Validation and Handover, 6.1).
- Board card: "Apply Device Configuration 1.2 and re-run validation".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| The router answers connections from the internet | Low | The router's firewall policy covers traffic passing through it. No policy covers traffic to the router itself, and Cisco's default allows that traffic. The protection is that no service listens. This is checked before the cable goes in (B1) and from outside (B8). The cable is in for the tests only, and it comes out first. |
| The T470s joins the management segment and the internet together | Low | Tier 0 is exposed. Wi-Fi and Bluetooth are off before the cable goes in (C1, C2). |
| The home internet connection is cut | Low | Only port 3 of the WAN switch is used. Ports 1 and 2 carry the home connection and are not touched. |
| The router gets no address from the provider | Low | It got one on 2026-09-18. If not, the tests cannot run: STOP. The WAN switch is at factory default (owner statement, not checked). |
| The provider's address lease changes the router's settings | Medium | On 2026-09-11 it set a hostname and a time server on the erased router. Checked in B4. Not saved, so a power-off clears it. |
| itc-uvy-ms01 does not become usable | Medium | It took about 75 minutes last time, because of a wrong clock. The clock is read first (A2), and there is a time limit (A4). |
| itc-uvy-ms01 starts Windows from its own disk | Medium | It starts by itself when PDU-01 goes on. The owner is at its screen before that. Its network ports are shut. If Windows starts: restart and try the key again. |
| The router's public address is published | Medium | It is written on paper only, and replaced with `PUBLIC-IP` before anything is pasted. |
| The T470s fails during the session | Low | There is no second workstation. Use the backout in 6.6. Accepted for this change. |

No service stops working. No lab host is in use.

### 6.4 Before state

- Port configuration: `configs/network/`, read on 2026-12-22. Both test ports are shut. Read again in A5 to A7.
- WAN cable: white Cat6, labelled "WAN", on the owner's bench. Never plugged in.
- itc-uvy-oob01 port 8 cable: plugged in at the switch, loose at the other end.
- PAW-01 (the virtual machine on the T470s): off.
- The itc-uvy-ms01 clock was set on 2026-12-23. Whether it survives with the power off is not known. A2 is the first check.

### 6.5 Steps

This section is the run sheet. Print it: the T470s is offline during Part C.

**How to use it**

- V numbers are tests in the validation plan. If an expected result differs, the plan wins.
- **A failed test is a result, not a stop.** Write it down and go on. Do not fix anything.
- **STOP means: go to Close, and do every step there that applies.** Discuss it after that. A changed plan is run in a new session.
- **Do not type `terminal length 0`.** It changes the running configuration. Press the space bar when the output pauses at `--More--`.
- Make the PuTTY window as wide as the screen, so log lines are not cut.
- After a port is opened, wait 40 seconds before the first ping.
- Before the console cable is moved, copy the whole PuTTY window into a text file and check it.
- **Public address:** on paper only. In text, replace it with `PUBLIC-IP` before pasting. Send no photo that shows it.

**Preparation (before the rack is switched on)**

| # | Do | Expect | If not |
|---|---|---|---|
| P1 | Lay the WAN cable from the WAN switch on the desk to itc-uvy-rtr01. Plug in neither end. | It reaches both ends. | STOP |
| P2 | On the T470s, open the PAW-01 window in Hyper-V. Do not start the machine. | State Off. | STOP |
| P3 | On the phone, Wi-Fi off: scan 1.1.1.1, ports 80 and 443, in PortDroid. | Both open. The app works. | V17 has no scan. Note it. |
| P4 | Look at the cords behind the rack. Touch nothing. | No cord is taut. | STOP |
| P5 | Lay the itc-uvy-oob01 port 8 cable and the black console cable to the T470s. Leave the port 8 cable loose. | Both reach without pulling. The console cable reaches all three devices. | STOP |
| P6 | Put the Ubuntu stick in the rear USB port of itc-uvy-ms01 that worked last time. | — | — |
| P7 | Move the T470s to the phone hotspot. Open this file on it. Note the start time. | It is off the home network. | STOP |

#### Part A — Power-on, test host and switch ports

| # | Do | Expect | If not |
|---|---|---|---|
| A1 | Sit at the itc-uvy-ms01 screen and keyboard first (KVM port PC2). Then switch on PDU-01 (upper PDU, left side of the rack). Note the time: ________ Switch off every other server that starts. | itc-uvy-ms01 starts by itself. | Press its power button. |
| A2 | Press F9 during start-up. Open RBSU (the BIOS setup), Date and Time. Read the clock before changing anything. Write it: ____________ Note if a "default configured" message appeared. | Today's date, and UTC (Swedish time minus 1 hour) within 5 minutes. | Do A3. |
| A3 | **Only if the clock is wrong:** set the date and the UTC time. Change nothing else. Save. | The correct time is shown. | STOP |
| A4 | Restart, press F11, choose the USB stick. Then choose the keyboard and **"Try Ubuntu"**, not "Install Ubuntu". | The Ubuntu desktop, within 30 minutes of A1. | Later than 30 minutes: STOP |
| A5 | While Ubuntu starts. Console to **itc-uvy-core01**:<br>`show running-config \| include length`<br>`show running-config interface Gi1/0/3`<br>`show running-config interface Gi1/0/4`<br>`ping 10.30.0.2` | No `length` line. Both ports: VLAN 20, `shutdown`. The ping replies. | A `length` line: note it and go on. Anything else: STOP |
| A6 | After A4, on itc-uvy-core01, open Gi1/0/3 (commands below). Wait 40 seconds. On itc-uvy-ms01, set the address (commands below). Then:<br>`ip -br addr`<br>`ping -c 4 10.20.0.1` | eno1 has 10.20.0.50/24, and 4 replies. | Check the port name and address once. Then STOP |
| A7 | Console to **itc-uvy-oob01**, RJ45 port:<br>`show running-config \| include length`<br>`show running-config interface Gi0/8`<br>`show running-config interface Gi0/3`<br>Then open Gi0/8 (commands below). The T470s end of the cable is still loose.<br>`show interfaces Gi0/8 status` | No `length` line. Both ports: VLAN 10, `shutdown`. After opening: `notconnect`, VLAN 10. | A `length` line: note it and go on. Anything else: STOP |

A6, on itc-uvy-core01:

```
configure terminal
interface GigabitEthernet1/0/3
 no shutdown
end
```

A6, on itc-uvy-ms01, in Terminal. The port was `eno1` last time:

```
sudo nmcli connection add type ethernet ifname eno1 con-name v20 \
  ipv4.method manual ipv4.addresses 10.20.0.50/24 \
  ipv4.gateway 10.20.0.1 ipv4.dns 8.8.8.8 ipv6.method disabled
sudo nmcli connection up v20
```

A7, on itc-uvy-oob01:

```
configure terminal
interface GigabitEthernet0/8
 no shutdown
end
```

#### Part B — Internet link, T470s on the phone hotspot

Move the console cable to **itc-uvy-rtr01**. It stays there until C7.

| # | Do | Expect | If not |
|---|---|---|---|
| B1 | WAN cable still out:<br>`show running-config \| include length`<br>`show running-config \| include hostname\|ntp\|^ip route`<br>`show control-plane host open-ports` | No `length` line. The hostname, one route, no `ntp`. In the port list, no TCP service in state LISTEN. | A `length` line: note it. Port 23 (telnet) can be listed although it is closed: note it, and B8 decides. Any other TCP service: STOP. Command not accepted: use `show tcp brief all` and `show ip sockets`. |
| B2 | Plug the WAN cable into itc-uvy-rtr01 port 8. Then plug the other end into **port 3** of the WAN switch. Do not touch ports 1 and 2. Note the time: ________ | The home internet still works, on a device that is not the T470s. | Unplug it at the WAN switch. STOP |
| B3 | `show ip interface brief`<br>Write the Gi8 address **on paper only**. | Gi8 up/up with an address, within 2 minutes. It does **not** start with 10., 192.168., 172.16. to 172.31., or 100.64. to 100.127. | No address, or an address in those ranges: STOP |
| B4 | `show running-config \| include hostname\|ntp\|^ip route` | The same as in B1. | Note the difference and go on. |
| B5 | `ping 8.8.8.8` | Replies. | STOP |
| B6 | **V16.** On itc-uvy-ms01: `ping -c 4 8.8.8.8`. Then open `https://www.kernel.org` in Firefox. | 4 replies, and the page opens. | Note it and go on. |
| B7 | **V21.** On itc-uvy-ms01, start `ping 8.8.8.8` and leave it running. On itc-uvy-rtr01: `show ip nat translations` | Entries for 10.20.0.50. Stop the ping with Ctrl+C. | Note it and go on. |
| B8 | **V17.** On the phone, Wi-Fi off. Open any website, to prove the phone is online. Then open `http://` and `https://` with the Gi8 address. Then scan its ports 1 to 2000 in PortDroid, and any higher TCP port listed in B1. | The website opens. The router's address does not. No port is open. "Closed" and "blocked" both count as not open. | A page or an open port: unplug the WAN cable at once. Note it. STOP |
| B9 | Paste all output so far into the chat, with `PUBLIC-IP`. | Nothing is missing. | Read the missing part again. |

**What V17 proves:** no service answers at the router's own address. It does not prove that the firewall blocked anything (6.3).

#### Part C — T470s offline

From C1 to D3, the T470s is on no other network. The console cable is allowed. The phone can be used for the chat, but is never connected to the T470s.

**Why this part:** a server and a management machine send the same ping at the same time. The server gets replies, so the internet link works. Management gets none, so it is blocked, and not only offline.

| # | Do | Expect | If not |
|---|---|---|---|
| C1 | Close the browser and other programs. In PowerShell as administrator: `wsl --shutdown`. Turn off Wi-Fi and Bluetooth in Windows. Then: `Get-NetAdapter` | Wi-Fi is not `Up`. | Do not go on until it is off. |
| C2 | Plug the itc-uvy-oob01 port 8 cable into the T470s network port. | The port light comes on. | Check both ends once. Then STOP |
| C3 | `Start-VM PAW-01`<br>`vmconnect localhost PAW-01`<br>In PAW-01, after 40 seconds: `ip -br addr` and `ip route` | eth0 UP, 10.10.0.10/24, default route via 10.10.0.1. | STOP |
| C4 | On itc-uvy-ms01, start `ping 8.8.8.8` and leave it running. | Replies. | V22 and V23 have no control. Note it and go on. |
| C5 | **V23.** In PAW-01, start `ping 8.8.8.8` and leave it running. Note the time: ________ | No replies. | PAW-01 gets replies: unplug the port 8 cable at the T470s at once. Note it. STOP |
| C6 | **V22.** Both pings still running. On itc-uvy-rtr01: `show ip nat translations` | 10.20.0.50 is listed. No address starting with 10.10.0. | Note it and go on. |
| C7 | Stop both pings with Ctrl+C. Photograph both results. Move the console cable to **itc-uvy-core01**:<br>`show logging \| include 8.8.8.8` | `MGMT-IN denied icmp 10.10.0.10 -> 8.8.8.8`. This line is the proof for V23. | Repeat C5 for one minute and read again. Still nothing: V23 is "not proven". |

#### Close — always done, also after a STOP

| # | Do | Expect |
|---|---|---|
| D1 | Unplug the WAN cable, first at the WAN switch, then at itc-uvy-rtr01. Note the time: ________ | The home internet still works. |
| D2 | In PAW-01, shut down Ubuntu. Then in PowerShell: `Get-VM PAW-01` | State Off. |
| D3 | Unplug the port 8 cable from the T470s. Leave it plugged in at the switch. Only now turn Wi-Fi on, to the phone hotspot. | No network cable is in the T470s. |
| D4 | On itc-uvy-ms01, shut down Ubuntu and take out the stick. | The server is off. |
| D5 | Console to **itc-uvy-core01**. Shut Gi1/0/3 (commands below). Run checks 1 and 2 in 6.7. Then `show logging`. | Both pass. |
| D6 | Console to **itc-uvy-rtr01**. Run check 3 in 6.7. Then `show logging`. | It passes. |
| D7 | Console to **itc-uvy-oob01**. Shut Gi0/8 (commands below). Run checks 4 and 5 in 6.7. Then `show logging`. | Both pass. |
| D8 | Paste all remaining output, with `PUBLIC-IP`. Wait for Claude to confirm that nothing is missing: the logs are lost at power-off. | Confirmed. |
| D9 | Unplug the console cable from the T470s. Note the end time: ________ | No cable connects the T470s to the lab. |
| D10 | Switch off PDU-01. | The rack is off. |
| D11 | Move the T470s back to the home network. | The access log baseline is restored. |

D5, on itc-uvy-core01. D7 is the same on itc-uvy-oob01, with `GigabitEthernet0/8`:

```
configure terminal
interface GigabitEthernet1/0/3
 shutdown
end
```

**Do not save the configuration on any device.**

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5, a command with an unexpected result, or any doubt about what is connected to what.

| Situation | Backout |
|---|---|
| Normal | Do every step in Close that applies. |
| The console or the T470s does not work | Unplug the WAN cable at the WAN switch and the port 8 cable at the T470s. Switch off PDU-01. At the next start both ports are shut, because nothing was saved. |
| The configuration was saved by mistake | Shut the port, then save again. Record it as a departure. |

There is no point of no return. Every step can be undone. A clock set in A3 is not set back: a correct clock is the wanted state.

### 6.7 Verification

These checks prove that the change was undone. The test results are not part of this change.

The comparison command is `show archive config differences nvram:startup-config system:running-config`. It compares the saved configuration with the one in use.

| # | Device | Check | Expected |
|---|---|---|---|
| 1 | core01 | `show interfaces Gi1/0/3 status` | `disabled` |
| 2 | core01 | Comparison command | Certificate lines only. |
| 3 | rtr01 | Comparison command | No differences, or only the lines noted in B4. This device has no certificate. |
| 4 | oob01 | `show interfaces Gi0/8 status` | `disabled` |
| 5 | oob01 | Comparison command | Certificate lines only. |
| 6 | rtr01 and WAN switch | Look at itc-uvy-rtr01 port 8 and WAN switch port 3 | No cable in either. |
| 7 | T470s | Look at the network port, and `Get-VM PAW-01` | No cable. State Off. |

The comparison command has not been tried on itc-uvy-rtr01. If it is not accepted, read `show running-config` and compare it with `configs/network/`.

### 6.8 Outcome

Added 2026-12-24.

**Result: completed.** The router was connected to the internet for 42 minutes, both test ports were opened, and everything was returned to how it was. Nothing was saved. All five tests ran and passed.

| Item | Time |
|---|---|
| Plan addition to B8 approved (PR #43) | By 22:46 |
| PDU-01 on | About 22:57 |
| Console session | About 23:09 to 00:40 |
| Gi1/0/3 open | About 23:12 to 00:21 |
| Gi0/8 open | 23:23 to about 00:36 |
| WAN cable connected | 23:33 to 00:15 |
| T470s connected to Gi0/8 | About 00:00 to 00:17 |
| PDU-01 off | 00:44 |

The work ran from 2026-12-23 into 2026-12-24.

**Verification results**

| # | Device | Result |
|---|---|---|
| 1 | core01 | PASS. `disabled`. |
| 2 | core01 | PASS, with a note. Besides the certificate lines, the comparison lists `length 0`. The running configuration does not contain it. The command adds the line itself (Phase 1 Internet Tests Run 2026-12-23, Finding 3). |
| 3 | rtr01 | PASS, with the same note. The command is accepted on this device. |
| 4 | oob01 | PASS. `disabled`. |
| 5 | oob01 | PASS. Certificate lines only. |
| 6 | rtr01 and WAN switch | PASS. No cable in either (owner statement). |
| 7 | T470s | PASS. No cable. State Off (owner statement). |

**Departures from the steps**

1. B8: extra ports were scanned (2001–2003, 4001–4003, 6001–6003). Approved on PR #43 before the start.
2. A1: the power-on time was not noted. It is taken from the itc-uvy-oob01 clock.
3. B3, B7, C1, C7, D6: the public address was pasted into the chat, or was visible in photos sent there, more than once. The rule says to replace it first. It is not in the repository.
4. D5: the comparison was run without the two file names, so it lists the differences the other way round. The saved and the running configuration were also shown in full. All of it only reads.
5. D7: the first commands were typed in user mode and rejected. They were repeated in the right mode. No effect.

**Rule kept:** the T470s was on no other network while it was connected to Gi0/8. A photo at 23:59 shows Wi-Fi and Bluetooth off. The itc-uvy-oob01 log shows the port up at about 00:00 and down at about 00:17. Wi-Fi was turned on after that (owner statement).

**Evidence:** Phase 1 Internet Tests Run 2026-12-23, `docs/runs/evidence/2026-12-23-internet-tests/` and Privileged Access Log entry 10.

### 6.9 Post-implementation review

Added 2026-12-24.

- **Did it achieve its reason?** Yes. The last tests have run and passed. No active test in the validation plan is left.
- **What went well:**
  - Reading the itc-uvy-ms01 clock first. The server was usable about 11 minutes after power-on, against about 75 minutes last time.
  - The control ping. Two hosts sent the same ping at the same time, so the result shows a block and not a dead link.
  - Reading the running configuration after the comparison. It showed that an earlier finding was wrong.
- **What changes next time:**
  - The run sheet gives one small step at a time, with one confirmation each.
  - Output that can hold the public address is cleaned in a text file before it is pasted. The PuTTY window is cleared when the console cable moves to another device.
  - A `length 0` line in the comparison is checked against the running configuration before it is called a difference.
- **SC-01:** opening Gi0/8 has now worked twice as a normal change.

## 7. Acceptance criteria

- No work started before the plan was approved.
- The T470s was on no other network while it was connected to Gi0/8.
- Every check in 6.7 has a result.
- V16, V17, V21, V22 and V23 each have a result, or a reason for not being run, in the run record.
- The session has an entry in the Privileged Access Log. It states that the hotspot was used outside Part C, which departs from the log's Wi-Fi rule.
- No public address appears in the repository.
- The Outcome states completed, backed out or failed, and names every departure from the steps.

## 8. References

- **Validation and Handover** — the tests and the session rules.
- **Phase 1 Validation Run (2026-12-23)** — the results so far, and what is left.
- **CR-0005 Open the test ports** — the run sheet this one is built on, and its lessons.
- **Phase 1 Network Fabric Bring-Up (2026-09-11)** — what the provider's lease changed on the router.
- **Phase 1 Validation Run (2026-09-18)** — the earlier results of the same tests.
- **Lab Asset Register** — 6.9 and 6.11 for the cables, 6.12 for the WAN switch and PAW-01.
- **Operational Change Procedure** — the change process, and SC-01 in 6.6.
- **Privileged Access Log** — the session entry.
- **Cisco Zone-Based Policy Firewall design guide** (cisco.com, document 98628) — the default for traffic to the router itself.
