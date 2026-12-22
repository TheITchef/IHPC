# CR-0004 Apply Device Configuration 1.2 — plans and records the change that brings the three network devices in line with their approved design.

**Status:** Approved · **Version:** 1.1 · **Last updated:** 2026-12-22 · **Owner:** Ioannis Mintzivyris

## 2. Overview

The validation run of 2026-09-18 found that other segments can reach the management segment. Device Configuration 1.2 holds the corrected design, but it was never applied to the devices. This change applies it to the core switch, the edge router and the management switch.

The change closes the management segment in both directions. It also turns off remote services that Phase 1 does not use, and removes small differences between the devices and the design.

## 3. Scope

### In scope

- The differences between Device Configuration 1.2 and the running configurations read on 2026-12-18, on all three network devices.
- Saving the new configuration on each device.

### Out of scope

- Traffic tests. They need a host in VLAN 10 and in VLAN 20 (VLAN: a virtual network on shared hardware). They belong to the validation re-run.
- Console login, idle timeout and other hardening. Tracked by the card "Network device hardening - console auth, exec-timeout, PoE, Null0".
- VTP (the Cisco protocol that copies VLAN lists between switches) and spanning tree. Tracked by the card "VTP and spanning-tree design".
- Cabling. The itc-uvy-rtr01 WAN cable stays unplugged.

## 4. Dependencies

- **Device Configuration and Bring-Up** (Approved 1.2) — the design being applied.
- **Operational Change Procedure** (Approved 1.1) — the process this change follows.
- **Running configs of 2026-12-18** (`configs/network/`) — the before state.
- **Privileged Access Log** (Approved 1.0) — holds the entry for the console session.

## 5. Deliverables

- Three network devices that match Device Configuration 1.2, with the configuration saved.
- New running configs in `configs/network/`.
- Console evidence in `docs/runs/evidence/2026-12-22/`.
- A completed Outcome and Post-implementation review in this record.

## 6. Detailed content

### 6.1 Summary

| Field | Content |
|---|---|
| Change ID | CR-0004 |
| Type | Normal |
| Priority | P3. Impact high: the management segment (Tier 0) is open to other segments. Urgency low: no host is connected and the rack is powered off between sessions. |
| Devices affected | itc-uvy-core01, itc-uvy-rtr01, itc-uvy-oob01 |
| Date raised | 2026-12-22 |
| Planned date | 2026-12-22, evening, after plan approval |
| Privileged Access Log entry | 8 (added after the session) |

### 6.2 Reason

- Finding 1 of the Phase 1 Validation Run (2026-09-18): the management access list filters one direction only.
- Findings 13 and 15 of the Lab Asset Survey Run 2026-12-18: the fix is not applied, and the running configs differ from the design.
- Board card: "Apply Device Configuration 1.2 and re-run validation".

### 6.3 Risk and impact

| Risk | Likelihood | Effect and control |
|---|---|---|
| A wrong command is entered | Low | A link or gateway in the empty lab goes down. Each device is checked before it is saved. |
| Loss of control of a device | Low | All work is by console cable. No step touches the console line. |
| The T470s fails during the change | Low | There is no second workstation: the PN52 named in the Operational Change Procedure, 6.7, is sold. The devices keep running. Unsaved changes are removed by a power cycle. Accepted for this change. |
| The VLAN 10 removal on itc-uvy-rtr01 cannot be undone by a reload | Certain | VLANs are stored in their own file, outside the configuration. The step has its own backout (6.6). |
| Servers start when PDU-01 is switched on | High | Expected. They are not part of this change. Their switch ports are shut. |

No service stops working. No host is connected to the lab, and the home network does not pass through these devices.

### 6.4 Before state

The before state is the set of running configs in `configs/network/`, read on 2026-12-18. Saved and running configuration matched on all three devices that day.

The lines to be changed are read again at the start of each device (step 1 in 6.5). If they differ from the committed configs, work stops.

### 6.5 Steps

**Preparation**

| # | Step | Check |
|---|---|---|
| P1 | Move the T470s to the phone hotspot. Note the session start time. | T470s is off the home network. |
| P2 | Look at the cords behind the rack. Touch nothing. | No cord is taut. The rack was moved on 2026-12-18. |
| P3 | Switch on PDU-01 (upper PDU, left side of the rack). Note which servers start. | The three network devices have power. |
| P4 | Give each running server one short press on the front power button. | All servers are off. |

Every device follows the same five steps. The console cable is the USB-to-RJ45 cable, in the RJ45 console port.

| # | Step | Check |
|---|---|---|
| 1 | Connect the console cable. Read the lines to be changed. | They match `configs/network/`. |
| 2 | Enter the commands for the device, below. | No error message. |
| 3 | Run the device's checks in 6.7. | Every result is as expected. |
| 4 | Save: `copy running-config startup-config`. | The device answers `[OK]`. |
| 5 | Read the full running configuration. | Only the planned lines differ from the before state. |

**Device 1: itc-uvy-core01**

```
configure terminal
ip access-list extended MGMT-OUT
 deny ip any any log
exit
interface Vlan10
 ip access-group MGMT-OUT out
exit
interface Vlan1
 shutdown
exit
interface GigabitEthernet1/0/48
 switchport nonegotiate
exit
no ip http server
no ip http secure-server
line vty 0 15
 transport input none
end
```

The access list is created before it is applied, so the interface never points to a list that does not exist.

**Device 2: itc-uvy-rtr01**

```
configure terminal
interface GigabitEthernet8
 description WAN to ISP
exit
interface GigabitEthernet7
 switchport mode access
exit
no vlan 10
end
```

The running config of 2026-12-18 does not show `switchport mode access` on Gi7. The device may hide it because it is the default. The command is entered so the port matches the design either way.

**Device 3: itc-uvy-oob01**

```
configure terminal
no ip http server
no ip http secure-server
interface GigabitEthernet0/8
 description RESERVED PAW-01 activate on break-glass connect
exit
line vty 0 15
 transport input none
end
```

**Close**

| # | Step | Check |
|---|---|---|
| C1 | Unplug the console cable from the T470s. Note the end time. | No cable connects the T470s to the lab. |
| C2 | Switch off PDU-01. | The rack is off. |
| C3 | Move the T470s back to the home network. | The Privileged Access Log baseline is restored. |

### 6.6 Backout plan

**Trigger:** a check in 6.7 fails and the cause is not clear, or a command gives an unexpected result.

| Situation | Backout |
|---|---|
| Not saved yet | `reload`. Answer `no` when asked to save. The device returns to its saved configuration. |
| Already saved, itc-uvy-core01 | On Vlan10: `no ip access-group MGMT-OUT out`. Then `no ip access-list extended MGMT-OUT`. On Vlan1: `no shutdown`. On Gi1/0/48: `no switchport nonegotiate`. Then `ip http server`, `ip http secure-server`, and on the vty lines `default transport input`. Save. |
| Already saved, itc-uvy-rtr01 | On Gi8: `no description`. On Gi7: `default switchport mode`. Save. |
| VLAN 10 removed from itc-uvy-rtr01, saved or not | `vlan 10`, `name MGMT`, `exit`. A reload does not bring it back. |
| Already saved, itc-uvy-oob01 | `ip http server`, `ip http secure-server`. On Gi0/8: `description RESERVED PAW-01 T470 activate on break-glass connect`. On the vty lines: `default transport input`. Save. |

After a backout, the running configuration is compared with the before state.

There is no point of no return. Every step can be undone.

### 6.7 Verification

V numbers are tests in the validation plan (Validation and Handover, 6.3 to 6.7).

| # | Device | Check | Expected |
|---|---|---|---|
| 1 | core01 | `show ip interface Vlan10 \| include access list` (V10) | Outgoing: MGMT-OUT. Inbound: MGMT-IN. |
| 2 | core01 | `show ip access-lists` (V11) | MGMT-IN and MGMT-OUT each hold one line: `deny ip any any log`. |
| 3 | core01 | `show ip http server status \| include status` | HTTP server and HTTP secure server: Disabled. |
| 4 | core01 | `show running-config \| section line vty` | `transport input none` on every vty line. |
| 5 | core01 | `show ip interface brief \| include Vlan` | Vlan1 administratively down. Vlan10 and Vlan30 up. Vlan20 down (no host connected). |
| 6 | core01 | `show interfaces GigabitEthernet1/0/48 switchport \| include Negotiation` | Off. |
| 7 | core01 | `show interfaces trunk` | Gi1/0/48 trunking, VLAN 10 only. |
| 8 | core01 | `ping 10.30.0.2` (V26) | Replies. |
| 9 | rtr01 | `show running-config interface GigabitEthernet8` | Description: WAN to ISP. |
| 10 | rtr01 | `show running-config interface GigabitEthernet7` (V24) | Access VLAN 30. If the mode line is still hidden, record it. |
| 11 | rtr01 | `show vlan-switch` | VLAN 10 is gone. VLAN 30 holds Gi7. |
| 12 | rtr01 | `ping 10.30.0.1` (V26) | Replies. |
| 13 | oob01 | `show ip http server status \| include status` | HTTP server and HTTP secure server: Disabled. |
| 14 | oob01 | `show running-config \| begin line vty` | `transport input none` on every vty line. |
| 15 | oob01 | `show running-config interface GigabitEthernet0/8` | New description. Still shut. |
| 16 | oob01 | `show interfaces trunk` (V4) | Gi0/9 trunking, VLAN 10 only. |

These checks prove the configuration. They do not prove that traffic is blocked. That proof is test V12 in the validation re-run.

### 6.8 Outcome

Added 2026-12-22.

**Result: completed.** All three devices match Device Configuration 1.2, and each configuration is saved.

| Item | Time |
|---|---|
| Plan approved (PR #39) | 19:02 |
| PDU-01 on | 19:22 |
| Console session | 19:28 to 19:59 |
| PDU-01 off | 19:59 |

**Steps.** The preparation, the three devices and the close were done in the planned order. When PDU-01 was switched on, only itc-uvy-ms01 started by itself. It was then switched off. All four servers were off before PDU-01 was switched off.

**Verification results**

| # | Device | Result |
|---|---|---|
| 1 | core01 | PASS. Outgoing MGMT-OUT, inbound MGMT-IN. |
| 2 | core01 | PASS. One deny line in each list. |
| 3 | core01 | PASS. HTTP and HTTPS disabled. |
| 4 | core01 | PASS. `transport input none` on vty 0-4 and 5-15. |
| 5 | core01 | PASS. Vlan1 administratively down, Vlan10 and Vlan30 up, Vlan20 down. |
| 6 | core01 | PASS. Negotiation off. |
| 7 | core01 | PASS. Gi1/0/48 trunking, VLAN 10 only. |
| 8 | core01 | PASS. 5 of 5 replies. |
| 9 | rtr01 | PASS. Description WAN to ISP. |
| 10 | rtr01 | PASS. The mode line stays hidden in the configuration. An extra read, `show interfaces GigabitEthernet7 switchport`, shows static access, VLAN 30. |
| 11 | rtr01 | PASS. VLAN 10 is gone. VLAN 30 holds Gi7. |
| 12 | rtr01 | PASS. 5 of 5 replies. |
| 13 | oob01 | PASS. HTTP and HTTPS disabled. |
| 14 | oob01 | PASS. `transport input none` on vty 0-4 and 5-15. |
| 15 | oob01 | PASS. New description, still shut. |
| 16 | oob01 | PASS. Gi0/9 trunking, VLAN 10 only. |

The new running configs were compared with the before state. Only the planned lines differ. Blocked traffic was not tested (see 6.7).

**Departures from the steps**

1. The itc-uvy-core01 configuration was saved a second time. The first try of that second save failed: the next pasted line was taken as the filename. Nothing was written, and the repeat succeeded. No effect.
2. The output of entering the commands on itc-uvy-oob01 was not captured before the console was closed. The checks and the full configuration prove the result. Whether a command printed a message is not known.

**Noted during the work, not changed here**

- The USB-to-RJ45 console cable is black and the USB-to-mini-USB cable is light blue. The Lab Asset Register, 6.13, gives light blue for the USB-to-RJ45 cable. For the card "Triage survey findings".
- Finding 18: only itc-uvy-ms01 started at this power-on. For the same card.

**Evidence:** `configs/network/`, `docs/runs/evidence/2026-12-22/` and Privileged Access Log entry 8.

### 6.9 Post-implementation review

Added 2026-12-22.

- **Did it achieve its reason?** Yes, for the configuration: MGMT-OUT is applied, and Findings 13 and 15 are fixed on the devices. That other segments are blocked is not yet proven by traffic. Test V12 in the validation re-run gives that proof.
- **What went well:** each device was checked before it was saved, and compared line by line with its before state.
- **What changes next time:** the full console session is saved and checked before the cable is unplugged. A save command is pasted alone, because its prompt takes the next line as an answer.

## 7. Acceptance criteria

- No work started before the plan was approved.
- Every check in 6.7 has a result.
- The new running configs are committed, sanitised, and differ from the before state only in the planned lines.
- The console session has an entry in the Privileged Access Log.
- The Outcome states completed, backed out or failed, and names every departure from the steps.
- The record does not claim that blocked traffic was tested.

## 8. References

- **Device Configuration and Bring-Up** — the design being applied, 6.1 to 6.3.
- **Phase 1 Validation Run (2026-09-18)** — Finding 1.
- **Lab Asset Survey Run 2026-12-18** — Findings 13, 15 and 18.
- **Validation and Handover** — the test identifiers.
- **Operational Change Procedure** — the change process.
- **Privileged Access Log** — the session entry.
- **Lab Asset Register** — device, power and console cable details.
