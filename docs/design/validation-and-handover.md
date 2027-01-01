# Validation and Handover — defines how the Phase 1 fabric is proven correct, and the state it hands to Phase 2.

**Status:** Approved · **Version:** 1.9 · **Last updated:** 2027-01-01 · **Owner:** Ioannis Mintzivyris

## 2. Overview

This document closes Phase 1. It does two things: it defines how the built fabric is proven correct, and it records the state Phase 1 hands to Phase 2.

The fabric was designed and configured across the earlier Phase 1 cards — physical port map, segmentation, VLAN and IP plan, routing and ACLs, and device configuration. This document does not repeat those designs; it verifies them. Each design claim (routing works where allowed, filtering holds where required, NAT is scoped correctly) becomes a test with an expected result.

Design-now, execute-later. This document was written while the lab was powered off and worked on remotely, so it states every test and its expected result without running any of them. That split still governs how it is used: the plan defines what correct looks like, and the bench decides whether the fabric matches. Results are not recorded in this document — each execution produces its own dated run record, so the plan stays a stable statement of intent rather than a log.

The handover records what Phase 1 leaves behind — a routed, filtered, documented, empty fabric — and what Phase 2 inherits. It also closes the two build-time loose ends parked for this card: the temporary build link from itc-uvy-dc01 and the break-glass access host.

**Version 1.1 corrects the plan against the first bench run.** The plan was written before the fabric existed. Running it found one test that could not pass on a correct fabric, and several places where the plan described a configuration the hardware does not permit. Those corrections are folded into the sections below. The run record holds the evidence.

**Version 1.2 aligns the plan with the corrected management ACLs.** The bench validation on 2026-09-18 found that the management ACL faced the wrong direction, and that the core switch had no default route to the edge. Device Configuration 1.2 corrects both, and closes management services the devices ran by factory default. Several tests in this plan had been written to match the old configuration. The affected tests are corrected in 6.3 and 6.4, and three new tests are added. The same session showed that V18 cannot run as written; it is retired. The test sources are now named: a test host for the lower-tier segments, and PAW-01 for VLAN 10, under the rules in 6.1.

**Version 1.3 names the test hosts the lab has today.** The PN52 is gone, so its roles are reassigned. The test host for VLAN 20 is now itc-uvy-ms01, started from a USB stick. PAW-01 joins VLAN 10 as a virtual machine (VM) on the T470s. The rules in 6.1 cover both. V12, V16 and V24 are corrected so they can run as written, and 6.8 and 6.9.2 state the current position.

**Version 1.4 records the result.** The plan has been run in full, and all 30 active tests passed. The handover (6.8) says so, and lists what is still open. The edge section (6.5) now separates traffic through the router from traffic to the router itself. No test has changed.

**Version 1.5 closes one open item.** The cabling of itc-uvy-esxi02 is corrected and the loose cable is removed (CR-0009, 2026-12-25). Its row is gone from the list in 6.8. No test has changed.

**Version 1.6 closes one more.** itc-uvy-ms01 is repaired (CR-0008, 2026-12-25). Its row is gone from the list in 6.8. No test has changed.

**Version 1.7 updates the card names in 6.8** after the Backlog cleanup of 2026-12-26. No test has changed.

**Version 1.8 follows the new rule for traffic to the edge router itself** (CR-0013, 2026-12-26). V14 and V15 have new expected results, 6.5 describes the new protection, and one open item in 6.8 is closed.

**Version 1.9 follows the hardening of the laptop** (CR-0014, 2027-01-01). Its row is gone from the list in 6.8, and 6.9.2 describes the laptop as it is now. No test has changed.

## 3. Scope

### In scope

- Validation of the Phase 1 fabric as built: inter-VLAN routing where the design permits it, the two default-deny boundaries (the management gateway in both directions, and the edge inbound), NAT scoped to servers only, and the transit link carrying traffic.
- The Phase 1 handover: the state the fabric is left in and what Phase 2 inherits.
- Closure of the two build-time loose ends parked for this card: the temporary build link from itc-uvy-dc01, and the break-glass access host.

### Out of scope

- Test results. This document is the plan; each execution is recorded in its own dated run record under `docs/runs/`.
- Application or service testing. The fabric is empty — no endpoints or servers exist yet — so there is nothing above the network layer to test.
- Controller reachability. The hardware controllers have no addresses until their servers are introduced, and their flows stay inside VLAN 10, where the gateway does not see them. See Handover.
- The oob01 management SVI (an address of its own for the management switch). It is future work, not Phase 1 state. See Handover.

## 4. Dependencies

This card validates the Phase 1 fabric, so it depends on every approved Phase 1 design. It adds no new design; it proves the ones already settled. Each document below contributes the claim this card tests against it.

- **Physical Port Map** (Approved 1.5) — which device interface lands on which port. The tests reference real ports when a link is exercised; this is the source for them.
- **Segmentation Design** (Approved 1.2) — the three segments and the trust boundaries between them. Defines what "correctly isolated" means — the boundaries the deny tests prove hold.
- **VLAN and IP Address Plan** (Approved 1.1) — the VLAN IDs, subnets, and gateway addresses. The source for every concrete address a test uses as a source or destination.
- **Routing and ACL Design** (Approved 1.3) — the routing responsibilities, the transit link, the static return route, and the management flow matrix. Defines what "routes where allowed, denies where required" means — the expected results the routing, ACL, and NAT tests check against.
- **Device Configuration and Bring-Up** (Approved 1.6) — the configuration actually applied to each device. The fabric under test; every test proves a line of this document does what it was written to do.
- **Lab Asset Register** (Approved 1.8) — the cable path from the test host to its switch port.

## 5. Deliverables

- **A validation plan** — the tests that prove the Phase 1 fabric correct, grouped by the claim each proves: inter-VLAN routing where the design permits it, the management default-deny, the edge inbound-deny, NAT scoped to servers only, and the transit link carrying traffic. Each test states a method and the result that means the design is correct.
- **A handover** — the state Phase 1 leaves behind (a routed, filtered, documented, empty fabric) and what Phase 2 inherits.
- **Two loose-end closures** — the recorded decisions that retire the two build-time exceptions parked for this card: the temporary build link from itc-uvy-dc01, and the break-glass access host.

The plan is a standing statement of what correct looks like. It is executed at the bench as often as the fabric changes, and each execution is recorded separately.

## 6. Detailed content

### 6.1 Validation approach

This document states the tests; the bench runs them. Each test names what it proves, the exact command to run and where to run it from, and the result that means the design is correct. Nothing is left for the operator to derive at the console.

Every test is one row in a table with five columns:

| Column | Meaning |
|---|---|
| **ID** | A stable identifier for the test (V1, V2 …), so a run record, the learning companion, and any write-up can reference a test by name. |
| **Test** | What is being proven, in one line. |
| **Method** | The exact command to run, and where it is run from. Self-contained, so the test is runnable at the bench without re-deriving it. |
| **Expected** | The result that means the design is correct, together with the connections required for the test to be meaningful. |
| **Actual (bench)** | Where the operator notes what happened in the moment. |

A test **passes** when Actual matches Expected. A mismatch is not quietly corrected in this document — it is recorded as-found, and the fix is handled as its own change, so neither the plan nor the record is edited to flatter the result. V8 is a worked example: it failed at the first bench run, the failure was recorded, and the test was redesigned afterwards as its own change rather than being silently reworded.

**A note on where results live.** The Actual column is where a bench operator notes what happened in the moment. The authoritative record of any execution is its dated run record under `docs/runs/`, which carries the full result for every test, the reason for any test not run, and anything found that the plan did not anticipate.

The tests are grouped by the claim each group proves. Six groups follow: the standalone management-switch check, then one per boundary the design makes a claim about — inter-VLAN routing, the management default-deny, the edge inbound-deny, NAT scoping, and the transit link.

**A note on the empty fabric.** Phase 1 ends with no hosts connected — a routed, filtered, empty fabric. Several tests therefore run from a device console (the core switch, the edge router) or from a stand-in host connected for the duration of the test, not from a permanent host. Where a test needs a source that does not exist yet, the Method says so and names the stand-in. No test assumes a server or workstation that Phase 1 never installed.

**Test sources.** Two stand-ins are used, one per trust tier:

- **The test host** (itc-uvy-ms01) — for the Servers segment (VLAN 20). It runs Ubuntu live from a USB stick: nothing is installed and its disk is not used. Its first network port (LOM1) connects through patch panel port 3 to the core switch's Gi1/0/3, called the VLAN 20 test port in the tests. That port is already in VLAN 20 and is held shut between sessions.
- **PAW-01** — for VLAN 10 only, at 10.10.0.10 on the management switch's Gi0/8, connected under the break-glass terms in 6.9.2. It is a VM on the T470s. The VM alone uses the T470s's Ethernet port; Windows has no address on it.

Both use fixed addresses, because no DHCP service exists yet:

| Stand-in | Address | Gateway | DNS server (turns names into addresses) |
|---|---|---|---|
| Test host | 10.20.0.50/24 | 10.20.0.1 | 8.8.8.8 |
| PAW-01 | 10.10.0.10/24 | 10.10.0.1 | None |

On Linux, `ping` runs until it is stopped. Add `-c 4` to send four packets.

The cable from LOM1 to Gi1/0/3 was confirmed on 2026-12-23: the link came up when the port was opened.

Four rules apply to every test session:

- **No dual-homing.** A stand-in on a lab port is disconnected from every other network. For PAW-01 this covers the whole T470s: while Gi0/8 is connected, it is disconnected from every other network, phone hotspot included, and results are sent on afterwards. A console cable is allowed. The session of 2026-09-18 broke this rule; its run record states the exposure.
- **Tiers do not mix.** The test host never connects to VLAN 10. PAW-01 never connects to any other segment. The test host's other cabled ports stay shut: Gi1/0/4 on the core switch (LOM2) and Gi0/3 on the management switch (iLO, its management controller, which belongs to VLAN 10).
- **Test connections are temporary.** Gi1/0/3 and Gi0/8 are shut again when the session ends.
- **Opening a test port is a change.** Gi1/0/3 and Gi0/8 are opened only under an approved change record (see Operational Change Procedure).

### 6.1.1 Bench prerequisites — power tiers

The tests are written to run top to bottom in power order. Set the bench up once, in these tiers, and each group becomes runnable in turn:

| Tier | What is powered | Groups runnable |
|---|---|---|
| 1 — Management switch alone | oob01 only (core and edge **down**) | 6.2 (V1–V4); V30 on oob01 |
| 2 — Core added | core switch powered | 6.3 config checks (V5–V7), 6.4 config checks (V10–V11, V29); V30 on the core |
| 3 — Core + edge | both powered, transit link live | 6.5, 6.6, 6.7 (including V31), and every traffic test across 6.3–6.4; V30 on the edge |
| + stand-in hosts | the test host on the VLAN 20 test port; PAW-01 on its VLAN 10 port | the host-sourced tests (V12, V16, V21, V22, V23, V28) |
| + external vantage | a host outside the lab (internet side or cellular) | the inbound-deny proof (V17) |

The management switch (oob01) is checked cold, first, because it needs nothing else. The traffic tests come last, once the core and edge are both up and the transit link between them is live.

### 6.2 Management switch (oob01) — standalone config check

*Proves the management switch is built per Card 5. oob01 is a Layer 2 access switch with no IP address in Phase 1, so it cannot originate a Layer 3 test — but its own configuration can be fully verified from its console alone.*

**Timing:** these tests run from oob01's console and need nothing else powered. Run them with the core and edge **down**, as a standalone check of the management switch before the routed fabric is brought up. Powering core and edge changes none of these results.

| ID | Test | Method | Expected | Actual (bench) |
|----|------|--------|----------|----------------|
| V1 | Hostname is set | `show run \| include hostname` on oob01 | `hostname itc-uvy-oob01`.<br><br>*REQUIRES: oob01 powered and console access. Core and edge may be down.* | |
| V2 | Only VLAN 10 is declared | `show vlan brief` on oob01 | VLAN 10 (mgmt) present; no other user VLAN declared. Note that the VLAN database survives a configuration erase, so this checks `vlan.dat` as much as the configuration.<br><br>*REQUIRES: oob01 powered and console access. Core and edge may be down.* | |
| V3 | Access ports are in VLAN 10 and shut | `show run interface Gi0/1` … `Gi0/8` on oob01 | Controller and PAW-01 ports in access mode, VLAN 10, administratively shut.<br><br>*REQUIRES: oob01 powered and console access. Core and edge may be down.* | |
| V4 | Trunk uplink is explicit and allows VLAN 10 only | `show interfaces trunk` and `show run interface Gi0/9` on oob01 | Gi0/9 administratively trunk, allowed VLAN list = 10 only, `switchport nonegotiate` present, no shutdown.<br><br>*REQUIRES: oob01 powered and console access. Core and edge may be down. (Whether the trunk shows as operationally up depends on the core end being up — the configuration is verifiable regardless.)* | |

**Note on oob01 and Layer 3 tests.** oob01 holds no IP address in Phase 1 (its management SVI is deferred to the in-band-management work). Console access to oob01 therefore verifies oob01's own build only — it cannot be used as the source of a ping or any inter-VLAN test. Those originate from the core console, the edge console, or one of the stand-in hosts defined in 6.1, as the later groups specify.

### 6.3 Inter-VLAN routing

*Proves the core switch is routing and each segment gateway is live and reachable at its own address. Host-to-host inter-VLAN flows are validated when hosts exist; Phase 1 proves the routing plane itself.*

| ID | Test | Method | Expected | Actual (bench) |
|----|------|--------|----------|----------------|
| V5 | Layer 3 forwarding is enabled | `show run \| include ip routing` on the core switch | `ip routing` present; switch is routing.<br><br>*REQUIRES: core switch powered; no live connection needed.* | |
| V6 | All three SVIs are up | `show ip interface brief \| include Vlan` on the core switch | Vlan10, Vlan20, Vlan30 all `up/up`.<br><br>*REQUIRES: core switch powered; transit port live for Vlan30; management trunk live for Vlan10; the test host on the VLAN 20 test port for Vlan20.* | |
| V7 | Connected segments are in the routing table | `show ip route connected` on the core switch | 10.10.0.0/24, 10.20.0.0/24, 10.30.0.0/30 all present as connected.<br><br>*REQUIRES: core switch powered; a segment's SVI must be up for its route to appear.* | |
| V8 | The unfiltered gateways answer; the management gateway refuses | From the core console, `ping 10.20.0.1`, `ping 10.30.0.1`, then `ping 10.10.0.1` | 10.20.0.1 and 10.30.0.1 reply. 10.10.0.1 fails, and MGMT-IN logs the drop.<br><br>*REQUIRES: core switch powered; the SVI being pinged must be up (see V6).* | |
| V9 | Core reaches the edge across transit | From the core console, `ping 10.30.0.2` | Reply from the edge router.<br><br>*REQUIRES: core switch and edge router powered; transit link live at both ends.* | |

Note: V6 records the SVI state as found at the bench. A host-segment SVI (Vlan10, Vlan20) holds its line protocol down until a port in that VLAN is live, so the state depends on what is physically connected when the test runs. The same dependency governs V7: a segment whose SVI is down has no connected route, and its absence from the routing table is correct rather than a fault.

**Why V8 expects the management gateway to fail.** On this platform, the switch's own ping to 10.10.0.1 passes through MGMT-IN, which drops and logs it. This was observed on 2026-09-11. Version 1.1 read that as a flaw in the test and removed 10.10.0.1 from V8. Under the corrected design it is the intended result: the management gateway accepts nothing, including from its own switch. V8 therefore includes it again, as an expected failure. The management gateway's liveness is evidenced by V6 and V7 instead.

### 6.4 Management default-deny

*Proves the management segment is closed at its gateway in both directions: nothing is routed in, nothing is routed out, and VLAN 10 hosts cannot reach the switch's own addresses. Also proves no network device offers a management service Phase 1 does not use. Intra-VLAN enforcement is deferred (see Device Configuration) and is not tested here.*

| ID | Test | Method | Expected | Actual (bench) |
|----|------|--------|----------|----------------|
| V10 | Both ACLs are applied on the management gateway | `show ip interface Vlan10 \| include access list` on the core switch | Inbound access list `MGMT-IN`; outgoing access list `MGMT-OUT`.<br><br>*REQUIRES: core switch powered; no live connection needed.* | |
| V11 | The ACLs match the design | `show ip access-lists MGMT-IN` and `show ip access-lists MGMT-OUT` on the core switch | Each holds one line only: `deny ip any any log`. No permit lines: the flow matrix's flows stay inside VLAN 10 and never reach the gateway.<br><br>*REQUIRES: core switch powered; no live connection needed.* | |
| V12 | Servers segment cannot route into management | Test host on the VLAN 20 test port (10.20.0.50, gateway .1); `ping 10.10.0.10`, then `ping 10.10.0.1`. First confirm the target is live: run V28, then `show ip arp 10.10.0.10` on the core switch must list a hardware address | `ping 10.10.0.10` fails, and the MGMT-OUT counter increments (V13). The target must be live: a ping to an absent host stops at ARP and never reaches the ACL (run of 2026-09-18). `ping 10.10.0.1` replies — expected: traffic to the switch's own address is not routed into VLAN 10, so MGMT-OUT does not see it. The switch offers no management service at that address (V30).<br><br>*REQUIRES: core switch powered; test host on the VLAN 20 test port; PAW-01 live at 10.10.0.10 on its VLAN 10 port.* | |
| V13 | The deny is logging | After V12, `show ip access-lists MGMT-OUT` on the core switch | Match counter on `deny ip any any log` has incremented.<br><br>*REQUIRES: V12 run first (the traffic the counter records).* | |
| V28 | VLAN 10 hosts cannot reach the switch's own addresses | PAW-01 on its VLAN 10 port (10.10.0.10, gateway .1); `ping 10.10.0.1`, then `show ip access-lists MGMT-IN` on the core switch | Ping fails, and the MGMT-IN counter increments. The ping ends at the switch's Vlan10 interface, where MGMT-IN applies.<br><br>*REQUIRES: core switch powered; PAW-01 connected under break-glass.* | |
| V29 | The default VLAN's interface is shut | `show run interface Vlan1` on the core switch | `shutdown` present.<br><br>*REQUIRES: core switch powered; no live connection needed.* | |
| V30 | No unused management service runs | `show run \| include ip http\|transport input` on each of oob01, the core switch, and the edge router | On every device: `no ip http server`, `no ip http secure-server`, and `transport input none` on every vty line.<br><br>*REQUIRES: each device powered and console access; no live connection needed.* | |

**Why V28 changed.** Version 1.1 expected V28 to succeed, reasoning that a ping to the gateway from inside VLAN 10 is switched and never reaches the ACL. That was wrong: a ping to the gateway ends at the switch's own Vlan10 interface, so an inbound ACL there applies to it. Under the corrected design this is intended — management routes nothing out and cannot reach the switch's own addresses — so V28 is now a deny test. It keeps its ID and moves to this group, because run records may already cite it.

### 6.5 Edge inbound-deny

*Proves the edge refuses internet-initiated traffic while permitting outbound sessions and their stateful replies.*

Two separate things protect the edge:

- **Traffic through the router,** from the internet to the lab, is blocked because no outside-to-inside policy exists. V14 and V15 show this.
- **Traffic to the router itself** is dropped by its own policy since 2026-12-26 (CR-0013). Only DHCP answers and replies to the router's own traffic come in. V14 and V15 show the policy. As a second layer, no service answers. V30 and V17 show this. V17 is a scan of some TCP ports, not of all ports and protocols.

| ID | Test | Method | Expected | Actual (bench) |
|----|------|--------|----------|----------------|
| V14 | Interfaces are zoned correctly | `show zone security` and `show zone-pair security` on the edge router | Vlan30 in INSIDE, Gi8 in OUTSIDE; three zone-pairs: IN-OUT (inside→outside), OUT-SELF (outside→the router itself) and SELF-OUT (the router itself→outside); no outside→inside pair. The inside zone member is the VLAN interface, not Gi7, because zone membership follows the Layer 3 interface.<br><br>*REQUIRES: edge router powered; no live connection needed.* | |
| V15 | Only outbound is inspected | `show policy-map type inspect zone-pair` on the edge router | INSIDE-TO-OUTSIDE inspects tcp/udp/icmp; class-default drops. OUTSIDE-TO-ROUTER passes only DHCP answers; class-default drops. ROUTER-TO-OUTSIDE passes DHCP requests and inspects tcp/udp/icmp; class-default drops. No policy exists from outside to inside.<br><br>*REQUIRES: edge router powered; no live connection needed.* | |
| V16 | Outbound session works and returns | Test host on the VLAN 20 test port (gateway .1); `ping 8.8.8.8`, then open an HTTPS site by name in Firefox | Both succeed — replies return via stateful inspection.<br><br>*REQUIRES: full fabric powered (core + edge); WAN link up with ISP DHCP lease; test host on the VLAN 20 test port.* | |
| V17 | Inbound is refused | From an external host, attempt a connection to the WAN address (`curl` to the public address, or an external port scan) | Connection refused or times out — no session established.<br><br>*REQUIRES: edge router powered and WAN link up; an external vantage point outside the lab (a host on the internet side, or a phone on cellular) to originate the inbound attempt; the current ISP-assigned WAN address noted.* | |
| V18 | RETIRED in version 1.2 | — | The inbound deny works by the absence of an outside-to-inside zone-pair, and leaves no counter (run of 2026-09-18, Finding 3). The proof is V14, V15 and V17 together: see the two protections above. The ID is kept so that run records citing it stay valid. | |

### 6.6 NAT scoping

*Proves NAT translates the Servers segment only. VLAN 20 shares one public address outbound; management is never translated and has no outbound path.*

| ID | Test | Method | Expected | Actual (bench) |
|----|------|--------|----------|----------------|
| V19 | NAT inside/outside are on the right interfaces | `show ip nat statistics` on the edge router | Gi8 marked outside, Vlan30 marked inside. The inside marking sits on the VLAN interface, not Gi7, because NAT operates where the Layer 3 address lives.<br><br>*REQUIRES: edge router powered; no live connection needed.* | |
| V20 | The NAT ACL names servers only | `show ip access-lists NAT-SRV` on the edge router | Permits 10.20.0.0/24 only; no other segment present.<br><br>*REQUIRES: edge router powered; no live connection needed.* | |
| V21 | Servers traffic is translated | Test host on the VLAN 20 test port; generate outbound (`ping 8.8.8.8`); on the edge `show ip nat translations` | Translation entries appear for the VLAN 20 source behind the WAN address (PAT/overload).<br><br>*REQUIRES: full fabric powered (core + edge); WAN link up with ISP DHCP lease; test host on the VLAN 20 test port.* | |
| V22 | Management is not translated | `show ip nat translations` on the edge while management traffic is attempted (from PAW-01, per V23) | No translation entry for any 10.10.0.0/24 source.<br><br>*REQUIRES: run alongside V23 (the management traffic that would show up if it were wrongly translated).* | |
| V23 | Management has no outbound path | PAW-01 on its VLAN 10 port; `ping 8.8.8.8` | Fails — management cannot reach the internet. This failure is over-determined: no NAT entry, no return route, and MGMT-IN all block it independently. It proves the end-to-end result (management is isolated from the internet), not NAT scoping alone; V20 and V22 isolate the NAT half.<br><br>*REQUIRES: full fabric powered; PAW-01 connected under break-glass.* | |

### 6.7 Transit link

*Proves the core–edge transit link is up and passing traffic — the single Layer 3 path between the routing spine and the edge. Isolates the link so a downstream failure can be told apart from a transit failure.*

| ID | Test | Method | Expected | Actual (bench) |
|----|------|--------|----------|----------------|
| V24 | The router transit port carries the transit VLAN | `show run interface Gi7` and `show interfaces Gi7 switchport` on the edge router | Gi7 is an access port in VLAN 30. The transit address sits on `interface Vlan30`, not on the physical port — the 891F's LAN ports are Layer 2 only and cannot be converted to routed ports (see Device Configuration 1.1). The router leaves the access-mode line out of its configuration, so the second command proves the mode: static access, VLAN 30.<br><br>*REQUIRES: edge router powered; no live connection needed.* | |
| V25 | Both ends are addressed per the /30 | Core: `show ip interface brief \| include Vlan30`; edge: `show ip interface brief \| include Vlan30` | Core Vlan30 = 10.30.0.1, edge Vlan30 = 10.30.0.2, both up.<br><br>*REQUIRES: both devices powered; transit link cabled.* | |
| V26 | The link passes traffic both ways | Core console `ping 10.30.0.2`; edge console `ping 10.30.0.1` | Both reply — the link carries traffic in both directions.<br><br>*REQUIRES: both devices powered; transit link live at both ends.* | |
| V27 | The edge's return route points across transit | `show ip route static` on the edge router | Static route 10.20.0.0/24 → 10.30.0.1 present, and no route to 10.10.0.0/24. The routing table also carries the default route the ISP's DHCP lease installs, and may carry host routes belonging to the ISP; those are expected and not part of this design.<br><br>*REQUIRES: edge router powered; no live connection needed.* | |
| V31 | The core's default route points across transit | `show ip route static` on the core switch | Default route 0.0.0.0/0 → 10.30.0.2 present. Without it, no traffic leaves the lab. Added in version 1.2: the route was missing from the original configuration and was added at the bench on 2026-09-18.<br><br>*REQUIRES: core switch powered; transit link live (a static route whose next hop is unreachable does not appear in the table).* | |

### 6.8 Phase 1 handover state

**What Phase 1 delivered.** A routed, filtered, documented, empty fabric. Three network devices are configured and brought up: the core switch holds the routing for the lab and the three segment gateways; the edge router provides the internet path, translates the Servers segment outbound, and refuses everything inbound; the management switch presents the management segment at Layer 2. Three segments are defined — management, servers, transit — with the trust boundaries between them enforced: the management gateway routes nothing in and nothing out, and nothing initiates into the lab from the internet. No network device offers a management service it does not use. The fabric carries no hosts; the only live links are the fabric connections between the three network devices.

**What Phase 2 inherits.** A working foundation and a set of known conditions on it. The foundation: a live routing spine on the core, an internet path through the edge, and three addressed segments ready to be populated. The conditions: no hosts exist yet, so every host-facing port is held shut awaiting its device; some design elements are deliberately deferred rather than missing. The deferrals and placeholders are recorded where they belong — the out-of-scope items in Part 3, and the per-device deferrals in the Device Configuration document — and are not relisted here. Phase 2 builds on the foundation and resolves those conditions as the hardware it introduces calls for them.

**Validation status: passed.** All 30 active tests have passed against Device Configuration 1.2, in two runs on 2026-12-23. The second run ended after midnight. V18 is retired.

- **Phase 1 Validation Run 2026-12-23:** 26 tests, without the internet link.
- **Phase 1 Internet Tests Run 2026-12-23:** the other four, and V23 again with the link up.

The management posture is shown with real traffic. A server could not reach a live machine in the management segment, and management could not reach the internet. Versions 1.3 and 1.4 of Device Configuration change nothing on the devices, so the results stand. Version 1.5 adds the rule for traffic to the router itself, tested under CR-0013. V14 and V15 have not been run again with their new expected results.

Two earlier runs led to these corrections. The run of 2026-09-11 brought the devices up. The run of 2026-09-18 found that the management ACL faced the wrong direction and that the core switch had no default route. Both were fixed under CR-0004 on 2026-12-22.

**Known open items.** Phase 1 hands these over unfinished. Each has a card on the project board.

| Open item | Board card |
|---|---|
| No network device asks for a login on the console. | Network device hardening |
| The VTP and spanning-tree settings on the switches are not covered by any design. VTP copies VLAN lists between switches. Spanning tree prevents network loops. | Network device hardening |

### 6.9 Loose-end closures

Two build-time exceptions bypassed the fabric's own rules during construction. Both were parked for this card, because each is closed only once the fabric is proven ready to stand without it.

**6.9.1 Temporary build link (itc-uvy-dc01 LOM2)**

*What it was.* Temporary cabling from the second network port of itc-uvy-dc01, used during build. It bypassed the segmentation.

*Decision.* Removed. The fabric no longer needs it, and leaving it in place would be a standing hole through the very segmentation the fabric enforces.

*Status: closed.* The cables were removed from the rack entirely (owner statement, 2026-12-24). The Lab Asset Register shows no cable in LOM2.

**6.9.2 Break-glass lab-access host (PAW-01)**

*What it was.* A privileged host with a path into the lab, used during build.

*Decision.* The laptop, a Lenovo T470s, is the sole lab-access host. The break-glass terms apply to it: no standing access, physical reconnect required to use, use logged. It is not left permanently connected — reconnection is a deliberate, logged act when break-glass is invoked.

*Names.* Since 2027-01-01 the laptop is called itc-uvy-ws01. PAW-01 is only the virtual machine on it. Before that, this section used PAW-01 for both.

*Current state, honestly stated (2027-01-01).* The laptop runs Windows 11 Pro with general internet access. Its disk is encrypted, and daily work runs as a standard user (CR-0014). It is still not a single-purpose privileged access workstation. Windows itself reaches the lab by console cable only, unless a change record allows more. The connection to VLAN 10 is reserved for the PAW-01 VM, which was built on 2026-12-22 and used in both test runs of 2026-12-23. The control that is real today is **physical**: the laptop cannot reach the lab without being deliberately connected, and each connection is logged in the Privileged Access Log. Hardening of PAW-01 is Phase 3 work, not a Phase 1 claim.

*One workstation, not two.* Until November 2026 a second machine, the PN52, held the document and Git work. It is gone, and the T470s now does that work too. This is a weaker separation than the original decision assumed, and the lab has no second workstation if the T470s fails. That is an accepted risk (Operational Change Procedure, 6.7).

*Status: decided, applied at the bench.* PAW-01 ends Phase 1 physically disconnected from the lab, reconnected only under break-glass.

## 7. Acceptance criteria

- The validation plan covers all five fabric claims plus the standalone management-switch check — six groups, every test with a method, an expected result, and the connections it requires.
- Every test traces to an approved Phase 1 design; no test invents behaviour the designs do not specify.
- Every test is runnable at the bench as written, against the fabric as the hardware actually permits it to be built — no test asks for a configuration the platform cannot hold.
- Each test states the connections it requires, so that a test which cannot yet run is distinguishable from a test that failed.
- Results live in dated run records, not in this document; the plan stays a stable statement of what correct looks like.
- The handover states what Phase 1 delivered, what Phase 2 inherits, and an honest validation status — which claims are demonstrated and which are only configured-and-inspected.
- The two loose ends are closed, with their current status recorded.
- Deferrals and placeholders are cross-referenced to where they live, not relisted.

## 8. References

- **Physical Port Map** — the port assignments the tests reference when exercising a link.
- **Segmentation Design** — the trust boundaries the deny tests prove hold.
- **VLAN and IP Address Plan** — the addresses every test uses as source and destination.
- **Routing and ACL Design** — the routing, ACL, and NAT behaviour the expected results check against.
- **Device Configuration and Bring-Up** — the configuration under test; every test proves a line of it.
- **Network Fabric Bring-Up Run (2026-09-11)** — the first execution of this plan, and the source of the corrections in version 1.1.
- **Phase 1 Validation Run (2026-09-18)** — the second execution, and the source of the corrections in version 1.2.
- **Phase 1 Validation Run (2026-12-23)** and **Phase 1 Internet Tests Run (2026-12-23)** — the full execution of this plan.
- **Naming Convention** — the convention behind the hostnames used here *(not yet written)*.
- **CR-0004 Apply Device Configuration 1.2** — the change that applied the configuration under test.
- **CR-0005 Open the test ports** and **CR-0006 Internet tests** — the changes the two runs were made under.
- **CR-0013 WAN protection** — the change that added and tested the rule for traffic to the router itself.
- **CR-0014 T470s hardening** — the change behind the state in 6.9.2.
- **Lab Asset Register** — the cable paths and port facts behind the test hosts.
- **Operational Change Procedure** — the process for opening the test ports.
- **Privileged Access Log** — where each PAW-01 connection is recorded.
- **Master Document** — where this document sits in the repository.