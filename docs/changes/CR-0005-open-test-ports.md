# CR-0005 Open the test ports — plans and records the temporary connections needed to re-run the Phase 1 validation.

**Status:** Approved · **Version:** 1.2 · **Last updated:** 2026-12-24 · **Owner:** Ioannis Mintzivyris

## 2. Overview

The Phase 1 network has its corrected configuration since 2026-12-22 (CR-0004), but no traffic has been sent through it. The validation re-run needs one machine in the Servers segment and one in the management segment.

This change opens two switch ports and connects two cables for one session. At the end, everything is returned to how it was. Nothing is saved on the devices.

## 3. Scope

### In scope

- Opening and shutting itc-uvy-core01 Gi1/0/3 and itc-uvy-oob01 Gi0/8.
- Connecting and disconnecting the itc-uvy-rtr01 WAN cable, and the itc-uvy-oob01 port 8 cable to the T470s.
- The order of the session: which test runs when, and from where.

### Out of scope

- Test results. They go in a run record in `docs/runs/`.
- Fixing anything a test finds. A fix is its own change.
- Any change to the WAN switch (D-Link) other than using one empty port.

## 4. Dependencies

- **Validation and Handover** (Approved 1.3) — the tests, their expected results and the four session rules in 6.1.
- **Operational Change Procedure** (Approved 1.1) — the process this change follows.
- **Lab Asset Register** (Draft 0.7) — cable paths and ports.
- **Privileged Access Log** (Approved 1.0) — holds the session entry.
- **Running configs of 2026-12-22** (`configs/network/`) — the before state.

## 5. Deliverables

- A fabric ready for the host-sourced tests, for one session.
- A run sheet (6.5) that works without internet access.
- The before state restored, with proof.
- A completed Outcome and Post-implementation review in this record.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0005 |
| Type | Normal. SC-01 (open Gi0/8) is a candidate until it has worked once as a normal change. |
| Priority | P3. Impact high: the protection of the management segment (Tier 0) is not proven. Urgency low: no host is connected and the rack is off between sessions. |
| Devices affected | itc-uvy-core01, itc-uvy-oob01, itc-uvy-rtr01 (cable only) |
| Date raised | 2026-12-23 |
| Planned date | 2026-12-23, evening, after plan approval |
| Privileged Access Log entry | 9 (added after the session) |

### 6.2 Reason

- The validation plan is to be re-run against Device Configuration 1.2 (Validation and Handover, 6.8).
- The plan allows the test ports to be opened only under an approved change record (6.1).
- Board card: "Apply Device Configuration 1.2 and re-run validation".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| The T470s joins the management segment and the internet together | Low | Tier 0 is exposed to the internet. Wi-Fi and Bluetooth are off before the cable goes in (B1, B2). |
| The home internet connection is cut | Low | Only port 3 of the WAN switch is used. Ports 1 and 2 carry the home connection and are not touched. |
| The router is reachable from the internet while the WAN cable is in | Certain | The firewall is part of the saved configuration, and no management service runs. The cable is in for the session only. |
| The router gets no address from the provider | Low | The WAN switch is at factory default and its ports work (owner statement, 2026-12-23, not checked). If there is no address, the internet tests are not run. The other tests continue. |
| ms01 does not start from the USB stick | Medium | Not tested yet. Gi1/0/3 stays shut and the session stops. |
| Ubuntu is installed over the ms01 disk by mistake | Low | "Install Ubuntu" is selected when the window opens. Choose "Try Ubuntu" (A2). |
| The ms01 cable is not the one on its tag | Low | The port does not come up, and the session stops at A5. |
| The T470s fails during the session | Low | There is no second workstation. Switching off PDU-01 shuts both ports, because nothing is saved. Accepted for this change. |

No service stops working. No lab host is in use.

### 6.4 Before state

- Port configuration: `configs/network/`, read on 2026-12-22. Both ports are shut. They are read again before they are opened (A1, A15).
- WAN cable: unplugged at both ends.
- itc-uvy-oob01 port 8 cable: plugged in at the switch, loose at the other end.
- PAW-01 (the virtual machine on the T470s): off.

### 6.5 Steps

This section is the run sheet. Print it: the T470s is offline during Part B.

**How to use it**

- V numbers are tests in the validation plan. Expected results are shortened here. If they differ, the plan wins.
- **A failed test is a result, not a stop.** Write it down and go on. Do not fix anything.
- **A line marked STOP ends the work.** Go to Close and do every step there that applies.
- After a port is opened, wait 40 seconds before the first ping. The switch holds a new port back for about 30 seconds.
- Type `terminal length 0` first on each device. It shows long output without pauses and changes no configuration.
- Before the console cable is moved, copy the whole PuTTY window into a text file and check it is complete.
- The router's public address is written on paper only. It never goes in the repository.

**Preparation (before the rack is switched on)**

| # | Do | Expect | If not |
|---|---|---|---|
| P1 | Find a working network cable of about 3 m for the WAN link. Lay it from the WAN switch to itc-uvy-rtr01. Plug in neither end. | It reaches both ends. | No cable: skip A7 to A9 and A11 to A14. Mark V16, V17, V21 and V22 "not run". |
| P2 | On the T470s, open the PAW-01 window once in Hyper-V. Do not start the machine. | PAW-01 is listed, state Off. | STOP |
| P3 | Check that a port-scan app is on the phone. If not, install one. | The app opens. | Mark step A14 "not run". |
| P4 | Look at the cords behind the rack. Touch nothing. | No cord is taut. | STOP |
| P5 | Place the T470s where the ms01 screen can be seen. Lay the itc-uvy-oob01 port 8 cable and the black console cable to it. Plug in neither at the T470s. | Both reach without pulling. The console cable reaches itc-uvy-core01, itc-uvy-oob01 and itc-uvy-rtr01. | STOP |
| P6 | Move the T470s to the phone hotspot. Note the start time. | It is off the home network. | STOP |
| P7 | Put the Ubuntu stick in a USB port of itc-uvy-ms01. | — | — |
| P8 | Switch on PDU-01 (upper PDU, left side of the rack). Switch off every server that starts, except itc-uvy-ms01. | The three network devices have power. | STOP |

#### Part A — T470s on the phone hotspot

**Core switch and test host.** Console cable (black, USB to RJ45) in itc-uvy-core01.

| # | Do | Expect | If not |
|---|---|---|---|
| A1 | `show running-config interface Gi1/0/3`<br>`show running-config interface Gi1/0/4` | Both: VLAN 20, `shutdown`. | STOP |
| A2 | On itc-uvy-ms01 (KVM port PC2): switch on, press F11, choose the USB stick. Then choose the keyboard and **"Try Ubuntu"**. | The Ubuntu desktop. | Windows or an error: restart and try F11 once more. Then STOP. |
| A3 | On ms01, in Terminal: `ip -br link` | No network port shows UP. | Note which one is UP, and go on. |
| A4 | On core01, open the port with the commands below the table. Wait 40 seconds. | No error message. | STOP |
| A5 | On core01: `show interfaces Gi1/0/3 status`<br>On ms01: `ip -br link` | `connected`, VLAN 20. On ms01, one port is now UP. Write its name: ______________ | Shut Gi1/0/3. STOP. |
| A6 | On ms01, set the address with the commands below the table. Then:<br>`ip -br addr`<br>`ping -c 4 10.20.0.1` | 10.20.0.50/24, and 4 replies. | Check the port name and address once. Then STOP. |

A4, on core01:

```
configure terminal
interface GigabitEthernet1/0/3
 no shutdown
end
```

A6, on ms01. Replace NAME with the port name from A5:

```
sudo nmcli connection add type ethernet ifname NAME con-name v20 \
  ipv4.method manual ipv4.addresses 10.20.0.50/24 \
  ipv4.gateway 10.20.0.1 ipv4.dns 8.8.8.8 ipv6.method disabled
sudo nmcli connection up v20
```

Core switch tests, in the same console session:

| Test | Command | Expect |
|---|---|---|
| V5 | `show running-config \| include ip routing` | `ip routing` |
| V6, V25 | `show ip interface brief \| include Vlan` | Vlan10, Vlan20, Vlan30 up/up. Vlan30 is 10.30.0.1. |
| V7 | `show ip route connected` | 10.10.0.0/24, 10.20.0.0/24, 10.30.0.0/30 |
| V8 | `ping 10.20.0.1`<br>`ping 10.30.0.1`<br>`ping 10.10.0.1` | The first two reply. The third fails, and a MGMT-IN log line appears. |
| V9, V26 | `ping 10.30.0.2` | Replies. |
| V10 | `show ip interface Vlan10 \| include access list` | Outgoing MGMT-OUT, inbound MGMT-IN. |
| V11 | `show ip access-lists` | One line in each list: `deny ip any any log`. |
| V29 | `show running-config interface Vlan1` | `shutdown` |
| V30 | `show running-config \| include ip http\|transport input` | HTTP and HTTPS off. `transport input none` on every line. |
| V31 | `show ip route static` | 0.0.0.0/0 via 10.30.0.2 |

**Edge router.** Move the console cable to itc-uvy-rtr01.

| # | Do | Expect | If not |
|---|---|---|---|
| A7 | Plug the WAN cable into itc-uvy-rtr01 port 8. Then plug the other end into **port 3** of the WAN switch. Do not touch ports 1 and 2. | The home internet still works. | Unplug the cable at the WAN switch. Go on without WAN. |
| A8 | `show ip interface brief` | Gi8 is up/up with an address, within 2 minutes. | Unplug the cable. Go on without WAN. |
| A9 | `ping 8.8.8.8` | Replies. | Note it and go on. |
| A10 | Run the edge router tests below. | See the table. | Note it and go on. |
| A11 | **V16.** On ms01: `ping -c 4 8.8.8.8`. Then open an HTTPS site by name in Firefox. | Replies, and the page opens. | Note it and go on. |
| A12 | **V21.** On ms01, start `ping 8.8.8.8` and leave it running. On rtr01: `show ip nat translations` | Entries for 10.20.0.50. Stop the ping with Ctrl+C. | Note it and go on. |
| A13 | **V17.** On the phone, Wi-Fi off: first open any website, to prove the phone is online. Then open `http://` and `https://` with the Gi8 address. | The website opens. The router's address does not. | The router answers: unplug the WAN cable at once. Note it. |
| A14 | With the port-scan app on the phone, Wi-Fi off, scan ports 1 to 2000 of the same address. | No open port. | An open port: unplug the WAN cable at once. Note it. |

Edge router tests. Run them also without WAN. Gi8 is then down:

| Test | Command | Expect |
|---|---|---|
| V14 | `show zone security`<br>`show zone-pair security` | Vlan30 in INSIDE, Gi8 in OUTSIDE. One pair only: IN-OUT. |
| V15 | `show policy-map type inspect zone-pair` | tcp, udp, icmp inspected. class-default drops. |
| V19 | `show ip nat statistics` | Outside: Gi8. Inside: Vlan30. |
| V20 | `show ip access-lists NAT-SRV` | 10.20.0.0/24 only. |
| V24 | `show running-config interface Gi7`<br>`show interfaces Gi7 switchport` | Static access, VLAN 30. |
| V25 | `show ip interface brief \| include Vlan30` | 10.30.0.2, up. |
| V26 | `ping 10.30.0.1` | Replies. |
| V27 | `show ip route static` | 10.20.0.0/24 via 10.30.0.1. No route to 10.10.0.0/24. |
| V30 | `show running-config \| include ip http\|transport input` | HTTP and HTTPS off. `transport input none`. |

**Management switch.** Move the console cable to itc-uvy-oob01, RJ45 port.

| Test | Command | Expect |
|---|---|---|
| V1 | `show running-config \| include hostname` | `hostname itc-uvy-oob01` |
| V2 | `show vlan brief` | VLAN 10 (mgmt), and no other user VLAN. |
| V3, V4 | `show running-config \| begin interface GigabitEthernet0/1` | Gi0/1 to 3 and Gi0/8: access, VLAN 10, shut. Gi0/9: trunk, VLAN 10 only, `switchport nonegotiate`. |
| V4 | `show interfaces trunk` | Gi0/9 trunking, VLAN 10 only. |
| V30 | `show running-config \| include ip http\|transport input` | HTTP and HTTPS off. `transport input none` on every line. |

| # | Do | Expect | If not |
|---|---|---|---|
| A15 | Check in the V3 output that Gi0/8 and Gi0/3 are shut. Then open Gi0/8 with the commands below. The T470s end of the cable is still loose. | `show interfaces Gi0/8 status`: `notconnect`, VLAN 10. | STOP |
| A16 | Paste all Part A output into the chat, and check that it is saved. | Nothing is missing. | Read the missing part again. |
| A17 | Ask Claude for the Part B briefing: context, commands, expected results, and what to do on failure. Read it and ask questions. Open this file on the T470s, to copy commands from it offline. | The briefing is on the phone, and this file is open on the T470s. | Do not start Part B. |

A15, on oob01:

```
configure terminal
interface GigabitEthernet0/8
 no shutdown
end
```

#### Part B — T470s offline

From B1 to C2, the T470s is on no other network. The phone can still be used for the chat and for photos of the screens. It is never connected to the T470s.

| # | Do | Expect | If not |
|---|---|---|---|
| B1 | Close the browser and other programs. Turn off Wi-Fi and Bluetooth in Windows. Then, in PowerShell: `Get-NetAdapter` | Wi-Fi is not `Up`. | Do not go on until it is off. |
| B2 | Plug the itc-uvy-oob01 port 8 cable into the T470s network port. | The port light comes on. | Check both ends once. Then STOP. |
| B3 | In PowerShell as administrator:<br>`Start-VM PAW-01`<br>`vmconnect localhost PAW-01` | Ubuntu starts. | STOP |
| B4 | In PAW-01, after 40 seconds:<br>`ip -br addr`<br>`ip route` | eth0 UP, 10.10.0.10/24, no address starting with `fe80`. Default route via 10.10.0.1. | No address: STOP. An `fe80` address: note it and go on. |
| B5 | Move the console cable to **itc-uvy-core01**.<br>`show ip access-lists` | Write the matches. MGMT-IN: ________ MGMT-OUT: ________ | — |
| B6 | **V28.** In PAW-01: `ping -c 4 10.10.0.1`<br>On core01: `show ip access-lists MGMT-IN` | The ping fails. The MGMT-IN count is higher. | Note it and go on. |
| B7 | On core01: `show ip arp 10.10.0.10` | A hardware address is listed: PAW-01 is alive. | Repeat B6 once. Still nothing: V12 is not valid. Note it and go to B10. |
| B8 | **V12.** On ms01:<br>`ping -c 4 10.10.0.10`<br>`ping -c 4 10.10.0.1` | The first **fails**. The second replies, as designed. | PAW-01 replies: unplug the port 8 cable at the T470s at once. Note it and go to Close. |
| B9 | **V13.** On core01: `show ip access-lists MGMT-OUT` | The MGMT-OUT count is higher than in B5. | Use the second proof, below. |
| B10 | Move the console cable to **itc-uvy-rtr01**. Start `ping 8.8.8.8` on **both** ms01 and PAW-01, and leave them running. | ms01 gets replies. | No WAN: run B11 only, and note that it proves little. |
| B11 | **V23.** Look at the ping in PAW-01. | No replies. | Note it and go on. |
| B12 | **V22.** On rtr01: `show ip nat translations` | 10.20.0.50 is listed. No address starting with 10.10.0. Stop both pings with Ctrl+C. | Note it and go on. |

**Second proof for B9.** MGMT-OUT has never blocked real traffic, so it is not known whether its counter moves for packets the switch drops in hardware. If the count stays the same, collect both of these before deciding:

- The ms01 ping text. `Packet filtered` from 10.20.0.1 means that an access list dropped the packet.
- On core01: `show platform software fed switch active acl counters hardware`. Look for the egress IPv4 drop lines. Run B8 again and compare. This command has not been tried on this switch.

If the ping fails and neither proof shows a drop, V12 is recorded as "not proven", not as passed.

#### Close — always done, also after a STOP

| # | Do | Expect |
|---|---|---|
| C1 | In PAW-01, shut down Ubuntu. Then in PowerShell: `Get-VM PAW-01` | State: Off. |
| C2 | Unplug the port 8 cable from the T470s. Leave it plugged in at the switch. Only now turn the phone hotspot connection back on. | No network cable is in the T470s. |
| C3 | Console to itc-uvy-oob01. Shut Gi0/8 with the commands below. Then run checks 1 and 2 in 6.7. | Both pass. |
| C4 | On ms01, shut down Ubuntu and take out the stick. | The server is off. |
| C5 | Console to itc-uvy-core01. Shut Gi1/0/3 with the commands below. Then run checks 3 and 4 in 6.7. | Both pass. |
| C6 | Unplug the WAN cable, first at the WAN switch, then at itc-uvy-rtr01. Label it "rtr01 WAN". | The home internet still works. |
| C7 | Save and paste all remaining console output and photos. | Nothing is missing. |
| C8 | Unplug the console cable from the T470s. Note the end time. | No cable connects the T470s to the lab. |
| C9 | Switch off PDU-01. | The rack is off. |
| C10 | Move the T470s back to the home network. | The access log baseline is restored. |

C3, on oob01. C5 is the same on core01, with `GigabitEthernet1/0/3`:

```
configure terminal
interface GigabitEthernet0/8
 shutdown
end
```

**Do not save the configuration on any device.**

#### Plan addition — added 2026-12-23, approved before the work

itc-uvy-ms01 reset its BIOS settings to defaults at power-on, and its clock showed 2001-01-01. Ubuntu did not start in two tries (A2). The work was held, and one step was added. The approval is a comment on PR #42, posted by 20:04.

| # | Do | Expect | If not |
|---|---|---|---|
| A2a | In the itc-uvy-ms01 BIOS (RBSU, Date and Time), set the date and the current UTC time. Change nothing else. Save. Repeat A2 once, with 12 minutes as the limit. | The Ubuntu desktop. | STOP |

Risk: low. No network port was open. Backout: none needed, a correct clock is the wanted state.

### 6.6 Backout plan

**Trigger:** a STOP line in 6.5, a command with an unexpected result, or any doubt about what is connected to what.

| Situation | Backout |
|---|---|
| Normal | Do every step in Close that applies. |
| The console or the T470s does not work | Unplug the port 8 cable at the T470s and the WAN cable at the WAN switch. Switch off PDU-01. At the next start, both ports are shut, because nothing was saved. |
| The configuration was saved by mistake | Shut the port, then save again. Record it as a departure. |

There is no point of no return. Every step can be undone.

### 6.7 Verification

These checks prove that the change was undone. The test results are not part of this change.

| # | Device | Check | Expected |
|---|---|---|---|
| 1 | oob01 | `show interfaces Gi0/8 status` | `disabled` |
| 2 | oob01 | `show archive config differences nvram:startup-config system:running-config` | No differences. |
| 3 | core01 | `show interfaces Gi1/0/3 status` | `disabled` |
| 4 | core01 | `show archive config differences nvram:startup-config system:running-config` | No differences. |
| 5 | rtr01 | Look at port 8 | No cable. |
| 6 | T470s | Look at the network port, and `Get-VM PAW-01` | No cable. State Off. |

If the command in checks 2 and 4 is not accepted, read `show running-config interface` for the port and compare it with `configs/network/`.

### 6.8 Outcome

Added 2026-12-23.

**Result: completed.** Both test ports were opened, used and shut again. Nothing was saved. The internet part (A7 to A9, A11 to A14, B10, B12) was not done, because of time.

| Item | Time |
|---|---|
| Plan approved (PR #42) | 01:34 |
| PDU-01 on | Between 18:55 and 18:58 (not noted). The itc-uvy-oob01 clock puts its start at about 18:57. |
| Console session | About 19:10 to 21:24 |
| Hold: itc-uvy-ms01 did not start | 19:58 to 20:04 |
| Plan addition A2a approved | By 20:04 |
| Gi1/0/3 open | 20:16 to 21:19 |
| Gi0/8 open | 20:31 to about 21:14 |
| PDU-01 off | 21:25 |

**Verification results**

| # | Device | Result |
|---|---|---|
| 1 | oob01 | PASS. `disabled`. |
| 2 | oob01 | PASS, with a note. The only difference is how the built-in certificate is shown: in full, or as a file name. |
| 3 | core01 | PASS. `disabled`. |
| 4 | core01 | DEVIATION. Certificate lines as in check 2, and one real difference: `length 0` under `line con 0` (departure 6). Response: Continue. The line only changes how the console shows long output. The choice was written down at the review, not at the time. |
| 5 | rtr01 | PASS. No cable. |
| 6 | T470s | PASS. No cable. State Off. |

**Departures from the steps**

1. P2: PAW-01 was started once without a cable. The step says not to start it. No effect.
2. The itc-uvy-ms01 BIOS reset at power-on was not planned. The owner chose to continue (19:06): the server's own disk was not used and no port was open.
3. A2: the retry used a rear USB port. A third start followed under step A2a, and it worked.
4. Tests that need no host were run before A2 was finished. This saved time and affects no result.
5. B1: `wsl --shutdown` was added, to free memory for PAW-01. WSL is the Linux environment used for a course.
6. `terminal length 0` changed the running configuration of itc-uvy-core01. The run sheet says it does not. It was not removed by hand. It was not saved, so the power-off should have cleared it. The command was also used on itc-uvy-rtr01, and the plan had no check for that device. Both are to be checked at the next session. *Added 2026-12-24: this is wrong. The line came from the comparison command. See Phase 1 Internet Tests Run 2026-12-23, Finding 3.*
7. C6: the WAN cable was never plugged in. It was labelled after the session, with "WAN" and not "rtr01 WAN" (owner statement).
8. A2: the step says STOP after the second failed start, and STOP means go to Close. The Operational Change Procedure (6.5) says that a hold ends the session. The work was held instead, A2a was approved, and the session continued the same evening. No port was open during the hold.

**Rule kept:** the T470s was on no other network while it was connected to Gi0/8. Wi-Fi was off at 20:43. The switch logged the port coming up at about 20:44. The cable was out before Wi-Fi was turned on again (owner statement). No log line shows the cable coming out: that part of the itc-uvy-oob01 output was not kept.

**Evidence:** Phase 1 Validation Run 2026-12-23, `docs/runs/evidence/2026-12-23/` and Privileged Access Log entry 9.

### 6.9 Post-implementation review

Added 2026-12-23.

- **Did it achieve its reason?** Yes, for the management segment: the block is shown by traffic (V12, V13). Partly for the whole plan: V16, V17, V21 and V22 were not run. They need a new change record.
- **What went well:** the hold. The cause was found by reading the clock, the plan was changed and approved, and only then was the setting changed.
- **What changes next time:**
  - The test host is started and checked before the session, clock included.
  - `terminal length 0` is treated as a change to the running configuration. *Added 2026-12-24: no longer needed. See departure 6.*
  - The checks for "no differences" name the certificate lines as expected, and cover every device used.
  - `show logging` is read on every device before power-off.
  - If a STOP line is reached, Close is done. A changed plan is run in a new session.
- **SC-01:** opening Gi0/8 has now worked once as a normal change. It can become an active standard change at the next revision of the Operational Change Procedure.

## 7. Acceptance criteria

- No work started before the plan was approved.
- The T470s was on no other network while it was connected to Gi0/8.
- Every check in 6.7 has a result.
- Every test in the validation plan has a result, or a reason for not being run, in the run record.
- The session has an entry in the Privileged Access Log. It states that the hotspot was used in Part A, which departs from the log's Wi-Fi rule.
- No public address appears in the repository.
- The Outcome states completed, backed out or failed, and names every departure from the steps.

## 8. References

- **Validation and Handover** — the tests and the session rules.
- **CR-0004 Apply Device Configuration 1.2** — the change being validated.
- **Phase 1 Validation Run (2026-09-18)** — the last run, and why the target must be alive in V12.
- **Lab Asset Register** — 6.9 and 6.11 for the cables, 6.12 for the WAN switch, PAW-01 and the stick.
- **Operational Change Procedure** — the change process, and SC-01 in 6.6.
- **Privileged Access Log** — the session entry.