# CR-0013 WAN protection — plans and records the protection of the router and the WAN switch against the internet.

**Status:** Approved · **Version:** 1.2 · **Last updated:** 2026-12-26 · **Owner:** Ioannis Mintzivyris

## 2. Overview

itc-uvy-dc01 must go online soon after Windows is installed. Before that, the two devices at the internet edge are protected.

- **The WAN switch** (D-Link, on the owner's desk) still has its factory settings. It gets new firmware, a new password, and what is not needed is turned off.
- **The router** (itc-uvy-rtr01) has a firewall for traffic through it, but no rule for traffic to the router itself. It gets one policy in each direction.

The work is done in two parts: the WAN switch first, then the router. The WAN cable is connected once, for a test of at most 30 minutes.

## 3. Scope

### In scope

- WAN switch: firmware, password, IP address mode, SNMP (remote monitoring), D-Link Discovery Protocol (the switch announces itself), and ports 4 to 7.
- itc-uvy-rtr01: firewall policies between the internet and the router itself.
- Unplugging and reconnecting the two home internet cables at the WAN switch.
- One WAN cable window for the tests.

### Out of scope

- VLANs on the WAN switch (6.3, decision 5).
- Other hardening of the network devices (board card "Network device hardening").
- A server reaching the internet through the router. It is checked in the dc01 build (6.4).
- Traffic from the lab side to the router.

## 4. Dependencies

- **Operational Change Procedure** (Approved 1.4) — the process this change follows.
- **Routing and ACL Design** (Approved 1.2), 6.4 — the edge denies everything inbound.
- **Device Configuration and Bring-Up** (Approved 1.4) — the firewall this change adds to.
- **Lab Asset Register** (Approved 1.6), 6.11, 6.12 and 6.14 — the WAN cable, the WAN switch and the network adapter.
- **Privileged Access Log** (Approved 1.0) — holds the session entries.

## 5. Deliverables

- The WAN switch and the router in the state described in 6.6 and 6.7, with test results.
- The new running configuration of itc-uvy-rtr01 in `configs/network/`.
- Corrected documents, before the card closes: Routing and ACL Design 6.4, Device Configuration and Bring-Up, Segmentation Design 6.4, Physical Port Map 6.6 and the Lab Asset Register.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0013 |
| Type | Normal |
| Priority | P3. Impact high: the internet edge. Urgency low: the router's WAN cable is out until this is done. |
| Devices affected | WAN switch (D-Link DGS-1100-08V2), itc-uvy-rtr01 |
| Date raised | 2026-12-26 |
| Planned date | Not set. After plan approval. Part A and Part B can be separate sessions. |
| Privileged Access Log entry | One per session, added after it |

### 6.2 Reason

- Windows on itc-uvy-dc01 must activate over the internet within 10 days of the install (CR-0012).
- Traffic to the router itself is allowed by default. Today the protection is only that no service accepts a login (CR-0006, 6.3).
- The factory password of the WAN switch is printed in its public manual.
- Board card: "WAN protection - rtr01 and the D-Link switch".

### 6.3 Decisions

All were made by the owner on 2026-12-26.

| # | Question | Decision |
|---|---|---|
| 1 | Does the WAN switch fall under the change procedure? | Yes: its settings, firmware, password and lab cabling. A restart, or work on the home router's own cable, does not. The lab still does not trust the switch for protection. |
| 2 | How is its settings page reached? | From Windows on the T470s, with the USB-C network adapter. The switch is isolated first. This is an exception to the rule that Windows uses console cable only. It covers this switch and this change only. The switch is managed by web page, so the console rule cannot be followed. |
| 3 | When may the WAN cable go in? | Once, after Part A is finished, for at most 30 minutes. The router's rule is saved only if every test passes. |
| 4 | What may reach the router from the internet? | DHCP answers, and replies to traffic the router started. Nothing else. This follows Cisco's design. |
| 5 | What changes on the WAN switch? | A new password, a static address, SNMP and Discovery Protocol off, ports 4 to 7 off. No VLAN: the extra complexity is not worth it here. |
| 6 | Is the firmware upgraded? | Yes, if D-Link has a newer version. It is the first job, before any setting is changed. |

### 6.4 Risk and impact

**Impact:** the home internet is down during Part A. No lab service stops.

| Risk | Likelihood | Effect and control |
|---|---|---|
| The firmware upgrade fails | Low | The WAN switch can be dead, and the home internet with it. Its power is not touched during the upgrade. Fallback: the home router goes straight to the provider's cable. |
| The home internet does not come back | Low | The cables go back in the same ports (photo in A1). The home router is restarted once. Then the same fallback. |
| The settings page does not answer | Medium | Its real address is not known. The Reset button restores the factory settings. |
| The new password is lost | Low | The Reset button, and Part A again. |
| The router gets no public address | Medium | The policy blocks DHCP. Seen in B6 and B7, before anything is saved. |
| The new rule blocks replies to the servers | Low | These replies also arrive at the router's public address. The router should translate them before the rule is used. **Not tested in this change.** It is checked when itc-uvy-dc01 first goes online. |
| The provider's address lease changes the router's settings | Low | It happened on 2026-09-11, but not on 2026-12-23. B10 compares before anything is saved. |
| The router's public address is published | Medium | It is written on paper only, and replaced with `PUBLIC-IP` before anything is pasted. |

**Accepted by the owner on 2026-12-26:** the settings page of the WAN switch still answers on port 1, the provider's side. Its address is private (10.x) and is not routed over the internet. Only the provider's local network could possibly reach it, and the password is then the only protection.

### 6.5 Before state

- **WAN switch:** factory settings, by owner statement, not checked. Firmware 1.00.003 on the label. Photographed in A5.
- **WAN switch ports:** port 1 provider, port 2 home router, ports 3 to 8 empty.
- **itc-uvy-rtr01:** `configs/network/itc-uvy-rtr01-running-config.txt`, read on 2026-12-22. Compared again in B2.
- **WAN cable:** on the owner's bench, not connected.

### 6.6 Steps, Part A — the WAN switch

The rack stays off. The T470s is offline from A2 to A12, so this plan is read on paper or on the phone. The phone uses mobile data.

**STOP means:** change nothing more, note what you see, and go to 6.8.

**Preparation, while the home internet works**

| # | Do | Expect | If not |
|---|---|---|---|
| P1 | On D-Link's support site, open the page for DGS-1100-08V2, hardware A1. Download the newest firmware. Note its version: ________ and its SHA256 (a fingerprint of the file, `Get-FileHash`). | 1.00.015 or newer. | No newer version than on the switch: skip A6. |
| P2 | Choose the new password: 16 to 20 characters, letters and digits only. Store it where you keep the lab passwords. | It is stored. | — |
| P3 | Plug the USB-C adapter into the T470s, with no network cable in it. In PowerShell: `Get-NetAdapter`. Write its name: ____________ | A new adapter, state `Disconnected`. | STOP. Nothing has been unplugged. |

**The work**

| # | Do | Expect | If not |
|---|---|---|---|
| A1 | Photograph the WAN switch with its cables. | The port numbers can be read. | Take it again. |
| A2 | Turn off Wi-Fi and Bluetooth on the T470s. | Wi-Fi is not `Up`. | Do not go on. |
| A3 | Unplug port 1, then port 2, at the WAN switch. Time: ________ | No cable is left in the switch, except power. | — |
| A4 | Connect the adapter to **port 8**. In PowerShell as administrator, run the A4 commands below. | The ping replies. | Hold Reset for 6 to 10 seconds, wait 2 minutes, try once more. Then STOP |
| A5 | Open `http://10.90.90.90`. Log in with the factory password (manual, page 11). Photograph these pages: Device Information, IPv4 Interface, Port Settings, SNMP Global Settings, D-Link Discovery Protocol. Write the firmware version: ________ | The pages open. | Login refused: Reset as in A4, once. Then STOP |
| A6 | **Only if P1 has a newer version.** Tool menu, Firmware Backup and Upgrade. First **Backup**: save the present firmware. Then **Upgrade**, choose the file from P1. **Point of no return. Do not touch the power.** Wait until the page says it is finished and the switch has restarted. Log in and read the version. | The version from P1. | The page does not accept the file: note it, go on without the upgrade. The switch does not come back in 10 minutes: STOP |
| A7 | Management, Password Access Control. Set the new password. Log in again with it. | The new password works. | STOP |
| A8 | System, System Information Settings, IPv4 Interface. Set **Static**, with address 10.90.90.90 and mask 255.0.0.0. | Static. | STOP |
| A9 | Management, SNMP Global Settings: **Disabled**. Management, D-Link Discovery Protocol: **Disabled**. | Both Disabled. | Note it and go on. |
| A10 | System, Port Configuration, Port Settings. Ports **4 to 7**: State **Disabled**. Do not change 1, 2, 3 or 8. | Only 4 to 7 are Disabled. | Correct it before A11. |
| A11 | Save menu, **Save Configuration**, Apply. Then Tool menu, Reboot System. Log in again, and do checks 1 to 5 in 6.9. | All pass. | STOP |
| A12 | Run the A12 commands below. Unplug the adapter. Put the provider's cable back in **port 1** and the home router's in **port 2**. Compare with the photo. Then turn Wi-Fi on. Time: ________ | The home internet works within 5 minutes. | Restart the home router once. Then 6.8 |

A4, with the adapter name from P3:

```
New-NetIPAddress -InterfaceAlias "<NAME>" -IPAddress 10.90.90.100 -PrefixLength 24
ping 10.90.90.90
```

A12:

```
Remove-NetIPAddress -InterfaceAlias "<NAME>" -IPAddress 10.90.90.100 -Confirm:$false
Set-NetIPInterface -InterfaceAlias "<NAME>" -Dhcp Enabled
```

### 6.7 Steps, Part B — the router

Part B starts only when Part A is finished. The T470s uses the phone hotspot and the console cable. **Before pasting, replace the public address with `PUBLIC-IP`.**

| # | Do | Expect | If not |
|---|---|---|---|
| B1 | Switch on PDU-01, the upper power unit on the left side of the rack. Time: ________ Switch off every server that starts. Connect the console cable to itc-uvy-rtr01. | The router answers. | STOP |
| B2 | WAN cable still out:<br>`show archive config differences nvram:startup-config system:running-config`<br>`show ip interface brief` | No differences, or only `length 0`. Gi8 has no address. | STOP |
| B3 | Enter the configuration below. **Do not save.** | No error message. | Restart the router. STOP |
| B4 | `show zone-pair security` | Three pairs: IN-OUT, OUT-SELF and SELF-OUT, each with its policy. | Restart the router. STOP |
| B5 | Plug the WAN cable into itc-uvy-rtr01 port 8, then into **port 3** of the WAN switch. **The 30 minutes start.** Time: ________ | The home internet still works. | Cable out. STOP |
| B6 | `show ip interface brief`. Write the Gi8 address on paper only. | Gi8 up/up with an address, within 2 minutes. | Cable out. STOP |
| B7 | `release dhcp GigabitEthernet8`<br>`renew dhcp GigabitEthernet8`<br>After 1 minute: `show ip interface brief` | Gi8 has an address again. | Cable out. STOP |
| B8 | `ping 8.8.8.8` | Replies. | Cable out. STOP |
| B9 | `show policy-map type inspect zone-pair OUT-SELF`. Write the packets dropped in class-default: ________<br>On the phone, Wi-Fi off: open any website. Then scan the Gi8 address, ports 1 to 2000, in PortDroid.<br>Run the command again. Packets dropped: ________ | The website opens. No port is open. The number is at least 1,000 higher. | An open port: cable out. STOP. The number does not rise: the rule is not proven, cable out, STOP |
| B10 | Unplug the WAN cable, first at the WAN switch, then at the router. Time: ________ Then run the comparison from B2 again. | At most 30 minutes since B5. Only the lines from B3 differ, and `length 0`. | Other lines differ: restart the router, do B3 and B4 again with the cable out, and compare again. |
| B11 | `copy running-config startup-config`<br>Then the comparison again, and `show running-config` in full. | `[OK]`. No differences, or only `length 0`. | STOP |
| B12 | Paste all output. Wait for the confirmation that nothing is missing. Then unplug the console cable and switch off PDU-01. Time: ________ | The rack is off. | — |

B3:

```
configure terminal
ip access-list extended DHCP-IN
 permit udp any eq bootps any eq bootpc
ip access-list extended DHCP-OUT
 permit udp any eq bootpc any eq bootps
!
class-map type inspect match-all DHCP-REPLY
 match access-group name DHCP-IN
class-map type inspect match-all DHCP-REQUEST
 match access-group name DHCP-OUT
class-map type inspect match-any ROUTER-OUT
 match protocol tcp
 match protocol udp
 match protocol icmp
!
policy-map type inspect OUTSIDE-TO-ROUTER
 class type inspect DHCP-REPLY
  pass
 class class-default
  drop
policy-map type inspect ROUTER-TO-OUTSIDE
 class type inspect DHCP-REQUEST
  pass
 class type inspect ROUTER-OUT
  inspect
 class class-default
  drop
!
zone-pair security OUT-SELF source OUTSIDE destination self
 service-policy type inspect OUTSIDE-TO-ROUTER
zone-pair security SELF-OUT source self destination OUTSIDE
 service-policy type inspect ROUTER-TO-OUTSIDE
end
```

**What it does**

- **pass** lets traffic through without tracking it. Cisco advises it for DHCP, because tracking can make the address request fail.
- **inspect** tracks what the router starts, so only the replies to it come back.
- **drop** stops the rest and counts it.
- Cisco's example passes all UDP. This one passes only the two DHCP ports, so no other UDP traffic gets in.

### 6.8 Backout plan

**Trigger:** a STOP line, a result that is not expected, or doubt about which cable is which.

| Situation | Backout |
|---|---|
| WAN switch, settings | Hold Reset for 6 to 10 seconds: factory settings, which is the before state. Then A12. The factory password is then active again. |
| WAN switch, new firmware works badly | Load the old firmware saved in A6. |
| WAN switch is dead | **After the point of no return in A6.** Connect the home router straight to the provider's cable. The lab has no internet until the switch is replaced. |
| Router, before B11 | WAN cable out. Restart the router: the rule was not saved. |
| Router, after B11 | WAN cable out. `no zone-pair security OUT-SELF` and `no zone-pair security SELF-OUT`, then save. |

### 6.9 Verification

| # | Device | Check | Expected |
|---|---|---|---|
| 1 | WAN switch | Log in with the factory password | Refused |
| 2 | WAN switch | Device Information | The firmware version from P1 |
| 3 | WAN switch | IPv4 Interface | Static, 10.90.90.90 |
| 4 | WAN switch | SNMP and D-Link Discovery Protocol | Both Disabled |
| 5 | WAN switch | Move the adapter to port 4, then back to port 8 | No link on port 4. Link on port 8 |
| 6 | WAN switch | Open a website from a device on the home network | It opens |
| 7 | itc-uvy-rtr01 | Address by DHCP, and again after a renewal (B6, B7) | An address both times |
| 8 | itc-uvy-rtr01 | The router's own ping (B8) | Replies |
| 9 | itc-uvy-rtr01 | Scan from the internet, with the drop counter (B9) | No open port, and the counter rises by at least 1,000 |
| 10 | itc-uvy-rtr01 | Saved and running configuration (B11) | The same |
| 11 | WAN cable | Look at itc-uvy-rtr01 port 8 and WAN switch port 3 | No cable in either |

### 6.10 Outcome

**Result: completed.** The WAN switch and the router are protected as planned. All 11 checks passed. The documents in part 5 are corrected before the card closes.

**Part A — the WAN switch.** Added 2026-12-26.

**Result of Part A: completed.** The WAN switch has new firmware and a new password, and what is not needed is off. Checks 1 to 6 passed. The home internet works.

| Item | Time (2026-12-26) |
|---|---|
| Firmware downloaded | 20:09 |
| T470s offline | 20:28 |
| Both home internet cables out of the WAN switch | 20:29 |
| T470s connected to port 8 | 20:32 |
| First login, before state photographed | 20:41 to 20:46 |
| Owner's go for the upgrade | 20:46 |
| Old firmware saved | 20:47 |
| Upgrade started (point of no return) | 20:53 |
| New firmware running | 20:54 |
| New password in use | By 20:57 |
| Ports 4 to 7 off | 21:00 |
| Saved, restarted, and checks 1 to 5 read | By 21:07 |
| USB-C adapter unplugged | 21:08 |
| Both home internet cables back | By 21:10 |
| Wi-Fi on | 21:12 |
| Check 6 | 21:13 |
| Port 1 at 1000M, see "Port 1 speed" | By 21:27 |

**Verification results.** Checks 1 to 5 were read after a restart.

| # | Result |
|---|---|
| 1 | PASS. "Wrong password". The new password works. |
| 2 | PASS. 1.00.015. |
| 3 | PASS. Static, 10.90.90.90, mask 255.0.0.0. |
| 4 | PASS. Both Disabled. |
| 5 | PASS. No light on port 4. Green light on port 8. |
| 6 | PASS. `curl` to github.com from the T470s on the home Wi-Fi: `200 OK`. |

**What was read**

| Item | Before | After |
|---|---|---|
| Firmware | 1.00.003 | 1.00.015 |
| Boot PROM (start-up program) | 1.0.0 | 1.0.0 |
| Password | Factory | New |
| Address | Static, 10.90.90.90 | The same |
| SNMP | Disabled | Disabled |
| D-Link Discovery Protocol | Enabled | Disabled |
| Ports 4 to 7 | Enabled | Disabled |
| Ports 1, 2, 3 and 8 | Enabled | Enabled |
| Link lights | Port 1 amber (10/100M), port 2 green (1000M) | The same at 21:10. Port 1 green (1000M) by 21:27, see "Port 1 speed" |

- **The factory settings are confirmed.** The first login used the factory password. Before this, it was only an owner statement.
- **The settings page does not need Java.** The release notes ask for it.
- **The Boot PROM did not change.** The release notes list 1.0.1 with this firmware. It has no known effect here.

**Firmware file**

- Source: support.dlink.com, `DGS-1100-05V2_08V2_REVA_FIRMWARE_v1.00.015_HOTFIX.zip`. No hash from D-Link was found to compare with.
- SHA256 of the zip: `5B60F41936248C4BF802D6FD3422468DE1D422ECB22687998466455B276055CB`
- SHA256 of the `.bin` inside it: `07EAD6C9BF1975D4130ED2EC34F01F03340AA6731C6D7FC68C4A862E91F37B59`
- The way back: `DGS-1100-08V2_REVA_FIRMWARE_v1.00.003.zip`, also from support.dlink.com. It is kept outside the repository until this change is closed. SHA256: `9B886D57D0B66E7921CB2E027592A339CF11161ED9D941D0A767105EB65F02A9`

**Departures from the steps**

1. P1: the firmware is not in D-Link's folder for the 08V2. It is in the folder for the 05V2, and covers both models. Response: continue.
2. A2: Wi-Fi was judged to be off from the taskbar, and the adapter list was not read. At A4, two ping answers came from the laptop's old Wi-Fi address. Work stopped until the list showed Wi-Fi `Disconnected`, at 20:40. That was before the first login. Response: continue.
3. A6: the zip had been unpacked twice, into two folders. The upgrade page shows only the file name, so it cannot be proven which copy was used. Both came from the same zip. Response: continue.
4. A8: no change was needed. The address was already Static.
5. Photos sent to the project chat show the MAC address and the serial number of the WAN switch and of the USB-C adapter. They are not in the repository.
6. The old firmware saved in A6 was deleted by mistake at about 21:35, when the Downloads folder was cleared. It was replaced at 21:36 with version 1.00.003 from D-Link. The file has the same size as the backup (766 KB). It replaces "the old firmware saved in A6" in 6.8.

**Port 1 speed.** Port 1 ran at 10/100M before, for an unknown time. After the owner unplugged the provider's cable and plugged it in again, it ran at 1000M. A poor contact in the plug is likely, but not proven. This was a private test of the home line, not part of this change.

**For the Lab Asset Register:** the new state of the WAN switch, and the USB-C adapter: part number (FRU) 03X7456, serial ending 5CRS.

**Evidence:** Privileged Access Log entry 11. Photos of the switch and its pages, held outside the repository. The phone's file names are one hour behind the times in this record. The times 21:08 and 21:12, the login with the new password, and the port 1 speed at 21:27 are owner statements.

**Part B — the router.** Added 2026-12-26.

**Result of Part B: completed.** The router now drops traffic from the internet to itself, except DHCP answers and replies to its own traffic. Checks 7 to 11 passed, and the rule is saved.

| Item | Time (2026-12-26) |
|---|---|
| Part B approved, with the additions below | 22:02 |
| T470s on the phone hotspot | 22:03 |
| PDU-01 on | 22:04 |
| Console cable connected | 22:08 |
| Before state read (B2) | 22:11 |
| Rule entered, not saved (B3) | 22:12 |
| Rule checked line by line | 22:15 |
| Owner's go for the WAN cable | 22:15 |
| WAN cable connected (B5) | 22:17 |
| Address received (B6), renewed (B7), ping (B8) | 22:19, 22:22, 22:22 |
| Scan finished, counter read (B9) | 22:34 |
| WAN cable out at both ends (B10) | 22:35 |
| Rule saved (B11) | 22:36 |
| Console cable out | 22:39 |
| PDU-01 off | 22:40 |

The times are those of the owner's chat messages. The router's log gives the same length for the WAN window: 18 minutes and 10 seconds. The router's own clock is about 18 minutes slow.

**Verification results**

| # | Result |
|---|---|
| 7 | PASS. An address on the first request, 13 seconds after the link came up. A new one after the release. The lease (60 minutes) was then renewed on request. |
| 8 | PASS. 5 of 5 replies. |
| 9 | PASS. 2,000 TCP ports scanned from mobile data, 0 open. Dropped packets: 213 before the scan, 6,287 after it. |
| 10 | PASS. "No changes were found". |
| 11 | PASS. No cable in either (owner statement). |

**What check 9 shows.** The counter rose by 6,074, about three packets for each scanned port. Unasked traffic from others was about 35 packets a minute, so it explains only a small part. The rule did the blocking. Earlier tests could only show that no service answered (CR-0006).

**What is not shown.** UDP and the TCP ports above 2000 were not scanned. The rule drops them in the same way. Server traffic through the router was not tested (6.4).

**Decisions made by the owner before the start.** They change the approved steps.

1. The comparison from B2 is also run after B4, before the cable goes in.
2. If the router is restarted, the question to save is answered with no. It was not needed.
3. Output is pasted into the private project chat as it is. The public address is removed before anything goes into the repository. This replaces the rule in 6.7. The mark in the files is `<REMOVED>` (Documentation Standard, Rule 7).
4. The times are taken from the chat messages.
5. The 30 minutes, the single connection and the number 1,000 are guides, not limits. All three were met anyway.
6. A loss of the home internet in B5 is discussed first. It is not a STOP. It did not happen.

**Departures from the steps**

1. B7: the first `renew` was refused with "Not in Bound state", because the address had just been released. The router asked for a new address by itself. The command was then repeated, and the lease was read with `show dhcp lease`. Response: continue.
2. B9: no website was opened on the phone. The project chat ran through the same mobile connection. Response: continue.
3. B9: the first scan stopped at once with "Host unreachable". The app checks first if the host answers, and the rule blocks that check. The scan was repeated without it. Response: continue.
4. B12: `show logging` was also read before the power was switched off. It only reads.

**Missing from the plan.** Validation and Handover also became untrue with this change, but part 5 does not name it. Its test V14 would have failed on a correct router. It is corrected together with the others (version 1.8).

**Evidence:** `configs/network/itc-uvy-rtr01-running-config.txt`, `docs/runs/evidence/2026-12-26-wan-protection/` and Privileged Access Log entry 12.

### 6.11 Post-implementation review

**Part A.** Added 2026-12-26.

- **What went well:**
  - The old firmware was saved before the upgrade.
  - The name of the file was read on the page before the point of no return.
  - The restart proved that the settings were saved.
- **What changes next time:**
  - "Offline" is checked with the adapter list, not with the taskbar.
  - A downloaded file is unpacked once, into one folder.
  - A backup is moved to its own folder at once, and not left in Downloads.
  - The speed of each link is compared with what it should be, not only with the photo.

**Part B and the whole change.** Added 2026-12-26.

- **Did it achieve its reason?** Yes. Both devices at the internet edge are protected, so itc-uvy-dc01 can go online when its build needs it.
- **What went well:**
  - Every line of the rule was checked before the cable went in.
  - The scan and the drop counter together proved the block. One without the other would not.
  - The steps were given one at a time, with one confirmation each.
- **What changes next time:**
  - A limit in a plan says if it is technical or only chosen. Chosen limits are shown to the owner at plan review.
  - A plan that releases an address does not renew it straight away. It waits for the new address first.
  - A port scan of a protected device is run without the app's reachability check.
  - The list of documents to correct is made by searching the whole repository for the old state.
- **What is left:** traffic from a server through the router is checked when itc-uvy-dc01 first goes online (6.4). Other hardening is on the card "Network device hardening".

## 7. Acceptance criteria

- No work started before the plan was approved.
- Part A was finished before the WAN cable was connected.
- The WAN cable was connected once, for at most 30 minutes.
- Every check in 6.9 has a result.
- The router's rule was saved only after checks 7, 8 and 9 passed.
- The home internet works.
- The documents named in part 5 are corrected.
- No password, public address, full serial number or MAC address appears in this record.

## 8. References

- **CR-0006 Internet tests** — the earlier WAN cable window, and its run sheet.
- **CR-0012 dc01 build** (Draft, branch `feature/dc01-build-plan`) — why the internet is needed.
- **Lab Asset Survey Run 2026-12-11**, Finding 9 — the WAN switch.
- **D-Link DGS-1100-05V2/05PDV2/08V2/08PV2 Manual, version 1.00** (support.dlink.com) — the settings pages. Version 2.10 covers other models.
- **D-Link firmware release notes 1.00.015**, 2025-08-15 — what the upgrade repairs.
- **Cisco Zone-Based Policy Firewall design guide** (cisco.com, document 98628) — traffic to and from the router itself.
- **Cisco: router as DHCP client with the zone-based firewall** (cisco.com, document 116117) — why DHCP uses `pass`.
