# HQ SRX Chassis Cluster for an ADVPN Hub

Converting the HQ hub of an ADVPN lab from a single SRX into a two-node chassis cluster, fixing the ADVPN outage that the migration caused, and testing failover with live traffic.

- Platform: Juniper vSRX on PNETLab, Junos 23.2R2.21
- Sites: HQ (hub, now a cluster), Branch (spoke), DataCenter (spoke)
- Overlay: certificate-based IKEv2 / IPsec, ADVPN with HQ as the suggester
- Routing: OSPF over `st0.0` inside the virtual-router `ADVPN-HQ-INSTANCE`; eBGP to the ISP in the main instance
- Build dates: cluster migration on Dec 7, failover tests and cleanup on Dec 8

## Contents

1. [Topology and addressing](#1-topology-and-addressing)
2. [PNETLab vs. Junos interface mapping](#2-pnetlab-vs-junos-interface-mapping)
3. [Cluster design](#3-cluster-design)
4. [Configuration](#4-configuration)
5. [Migration procedure and the errors I hit](#5-migration-procedure-and-the-errors-i-hit)
6. [Troubleshooting: ADVPN was down after the migration](#6-troubleshooting-advpn-was-down-after-the-migration)
7. [Failover tests and results](#7-failover-tests-and-results)
8. [Final verification](#8-final-verification)
9. [Observations and lessons](#9-observations-and-lessons)
10. [Command reference](#10-command-reference)

---

## 1. Topology and addressing

![SRX-Chassis-Cluster-ADVPN-Lab topology](docs/images/SRX-Chassis-Cluster-ADVPN-Lab.svg)

![SRX-Chassis-Cluster-ADVPN-Lab alternate topology](docs/images/SRX-Chassis-Cluster-ADVPN-Lab1.svg)

| Item | Value |
|---|---|
| ISP-facing link | `reth0` = 10.10.30.1/29, peer 10.10.30.2 (AS 1000), security zone `branch` |
| Internal link | `reth1` = 10.10.10.1/30, next hop 10.10.10.2, security zone `internal` |
| Tunnel interface | `st0.0` multipoint, 100.0.0.1/29, security zone `ADVPN` |
| Branch spoke (tunnel endpoint) | 10.10.40.1, LAN 192.168.50.x |
| DataCenter spoke (tunnel endpoint) | 10.10.50.2, LAN 192.168.80.x |
| HQ LANs behind 10.10.10.2 | 192.168.10.0/29, 192.168.20.0/29, 192.168.30.0/29 |
| Local AS | 100 (main instance), 65000 (`ADVPN-HQ-INSTANCE`) |

Note: the zone named `branch` is the ISP-facing zone, not the Branch site.

## 2. PNETLab vs. Junos interface mapping

Interface numbering differs between the PNETLab node labels and the interfaces shown inside Junos. This matters most for the two inter-node links. All interface names used in the cluster configuration in this document are the Junos names.

| PNETLab interface label | PNETLab NIC | Node 0 (Junos) | Node 1 (Junos) | Purpose |
|---|---|---|---|---|
| ge-0/0/0 | NIC 2 | em0 | em0 | Cluster control / heartbeat |
| ge-0/0/1 | NIC 3 | ge-0/0/0 | ge-7/0/0 | Fabric link member |
| ge-0/0/2 | NIC 4 | ge-0/0/1 | ge-7/0/1 | Upstream member of reth0 |
| ge-0/0/3 | NIC 5 | ge-0/0/2 | ge-7/0/2 | Downstream member of reth1 |

**Control link.** PNETLab cable 1 is connected to PNETLab ge-0/0/0 (NIC 2). Inside Junos this connection appears as `em0` on both cluster nodes. Do not configure `em0` as a normal user interface: Junos uses it automatically for cluster control and heartbeat in this lab. The control interface was verified as `em0` Up.

**Fabric link.** PNETLab cable 2 is connected to PNETLab ge-0/0/1 (NIC 3). Inside Junos it appears as `ge-0/0/0` on node 0 and `ge-7/0/0` on node 1, and these are the members of `fab0` and `fab1` respectively.

Because NIC 2 becomes `em0` once the node joins a cluster, the data interfaces are numbered one position lower than the PNETLab labels. Plan the cabling from this table, not from the labels.

## 3. Cluster design

| Item | Value |
|---|---|
| Cluster ID | 1 |
| reth-count | 2 |
| Control link | `em0` (automatic) |
| Fabric | `fab0` = ge-0/0/0, `fab1` = ge-7/0/0, one member per node |
| RG0 (control plane) | node0 priority 200, node1 priority 100, no preempt |
| RG1 (reth0, reth1) | node0 priority 200, node1 priority 100, preempt enabled |
| Interface monitoring (RG1) | ge-0/0/1, ge-7/0/1, ge-0/0/2, ge-7/0/2, each weight 255 |
| Mode | Active/passive: RG1 is primary on one node at a time |

With weight 255 on every monitored member, the failure of any single member drops that node's RG1 priority to 0 and forces a failover. This also avoids the case where traffic would have to cross the fabric because only one reth member is down.

## 4. Configuration

All lines below come from the final configuration. The root password hash was removed.

### Chassis cluster

```
set chassis cluster reth-count 2
set chassis cluster redundancy-group 0 node 0 priority 200
set chassis cluster redundancy-group 0 node 1 priority 100
set chassis cluster redundancy-group 1 node 0 priority 200
set chassis cluster redundancy-group 1 node 1 priority 100
set chassis cluster redundancy-group 1 preempt
set chassis cluster redundancy-group 1 interface-monitor ge-0/0/1 weight 255
set chassis cluster redundancy-group 1 interface-monitor ge-7/0/1 weight 255
set chassis cluster redundancy-group 1 interface-monitor ge-0/0/2 weight 255
set chassis cluster redundancy-group 1 interface-monitor ge-7/0/2 weight 255
```

### Interfaces

```
set interfaces fab0 fabric-options member-interfaces ge-0/0/0
set interfaces fab1 fabric-options member-interfaces ge-7/0/0
set interfaces ge-0/0/1 gigether-options redundant-parent reth0
set interfaces ge-7/0/1 gigether-options redundant-parent reth0
set interfaces ge-0/0/2 gigether-options redundant-parent reth1
set interfaces ge-7/0/2 gigether-options redundant-parent reth1
set interfaces reth0 redundant-ether-options redundancy-group 1
set interfaces reth0 unit 0 family inet address 10.10.30.1/29
set interfaces reth1 redundant-ether-options redundancy-group 1
set interfaces reth1 unit 0 family inet address 10.10.10.1/30
set interfaces st0 unit 0 multipoint
set interfaces st0 unit 0 family inet address 100.0.0.1/29
set interfaces fxp0 unit 0
```

### Security zones

```
set security zones security-zone branch interfaces reth0.0 host-inbound-traffic system-services ping
set security zones security-zone branch interfaces reth0.0 host-inbound-traffic system-services ike
set security zones security-zone branch interfaces reth0.0 host-inbound-traffic protocols bgp
set security zones security-zone internal host-inbound-traffic system-services ping
set security zones security-zone internal interfaces reth1.0 host-inbound-traffic system-services ping
set security zones security-zone ADVPN interfaces st0.0 host-inbound-traffic system-services ping
set security zones security-zone ADVPN interfaces st0.0 host-inbound-traffic system-services ike
set security zones security-zone ADVPN interfaces st0.0 host-inbound-traffic protocols bgp
set security zones security-zone ADVPN interfaces st0.0 host-inbound-traffic protocols ospf
```

### ADVPN hub: IKE and IPsec

```
set security pki ca-profile LAB-CA ca-identity LAB-CA
set security pki ca-profile LAB-CA revocation-check disable

set security ike proposal IKE-PROP authentication-method rsa-signatures
set security ike proposal IKE-PROP dh-group group14
set security ike proposal IKE-PROP authentication-algorithm sha-256
set security ike proposal IKE-PROP encryption-algorithm aes-256-cbc
set security ike policy IKE-POL mode main
set security ike policy IKE-POL proposals IKE-PROP
set security ike policy IKE-POL certificate local-certificate hub-cert
set security ike policy IKE-POL certificate trusted-ca ca-profile LAB-CA
set security ike policy IKE-POL certificate peer-certificate-type x509-signature
set security ike gateway HUB-GW ike-policy IKE-POL
set security ike gateway HUB-GW dynamic distinguished-name wildcard OU=lab,O=lab,C=JO
set security ike gateway HUB-GW dynamic connections-limit 50
set security ike gateway HUB-GW dynamic ike-user-type group-ike-id
set security ike gateway HUB-GW local-identity distinguished-name
set security ike gateway HUB-GW external-interface reth0
set security ike gateway HUB-GW advpn suggester
set security ike gateway HUB-GW advpn partner disable
set security ike gateway HUB-GW version v2-only

set security ipsec proposal IPSEC-PROP protocol esp
set security ipsec proposal IPSEC-PROP authentication-algorithm hmac-sha-256-128
set security ipsec proposal IPSEC-PROP encryption-algorithm aes-256-cbc
set security ipsec policy IPSEC-POL perfect-forward-secrecy keys group14
set security ipsec policy IPSEC-POL proposals IPSEC-PROP
set security ipsec vpn HUB-VPN bind-interface st0.0
set security ipsec vpn HUB-VPN ike gateway HUB-GW
set security ipsec vpn HUB-VPN ike ipsec-policy IPSEC-POL
set security ipsec vpn HUB-VPN establish-tunnels on-traffic
```

### Routing

```
# eBGP to the ISP (main instance)
set routing-options autonomous-system 100
set protocols bgp group eBGP local-address 10.10.30.1
set protocols bgp group eBGP peer-as 1000
set protocols bgp group eBGP neighbor 10.10.30.2

# ADVPN overlay: OSPF inside the virtual-router instance
set routing-instances ADVPN-HQ-INSTANCE instance-type virtual-router
set routing-instances ADVPN-HQ-INSTANCE interface st0.0
set routing-instances ADVPN-HQ-INSTANCE protocols ospf area 0.0.0.0 interface st0.0 interface-type p2mp
set routing-instances ADVPN-HQ-INSTANCE protocols ospf area 0.0.0.0 interface st0.0 metric 10
set routing-instances ADVPN-HQ-INSTANCE protocols ospf area 0.0.0.0 interface st0.0 retransmit-interval 1
set routing-instances ADVPN-HQ-INSTANCE protocols ospf area 0.0.0.0 interface st0.0 dead-interval 40
set routing-instances ADVPN-HQ-INSTANCE protocols ospf area 0.0.0.0 interface st0.0 demand-circuit
set routing-instances ADVPN-HQ-INSTANCE protocols ospf area 0.0.0.0 interface st0.0 dynamic-neighbors
set routing-instances ADVPN-HQ-INSTANCE protocols ospf export ADVPN-OSPF-EXPORT

# HQ LANs behind the internal next hop, spoke LANs through the instance
set routing-options static route 192.168.10.0/29 next-hop 10.10.10.2
set routing-options static route 192.168.20.0/29 next-hop 10.10.10.2
set routing-options static route 192.168.30.0/29 next-hop 10.10.10.2
set routing-options static route 192.168.50.0/29 next-table ADVPN-HQ-INSTANCE.inet.0
set routing-options static route 192.168.60.0/29 next-table ADVPN-HQ-INSTANCE.inet.0
set routing-options static route 192.168.80.0/29 next-table ADVPN-HQ-INSTANCE.inet.0
set routing-options static route 192.168.90.0/29 next-table ADVPN-HQ-INSTANCE.inet.0
```

An iBGP group (`ADVPN-SPOKES`) also exists in `ADVPN-HQ-INSTANCE` but is deactivated. OSPF carries the ADVPN routes.

### Security policies

All policies are permit, any source, any destination, any application. This is acceptable for a lab only.

| From zone | To zone | Policy |
|---|---|---|
| trust | trust | default-permit |
| trust | untrust | default-permit |
| internal | branch | internal-branch |
| branch | internal | branch-internal |
| internal | ADVPN | internal-VPN |
| ADVPN | internal | VPN-internal |
| ADVPN | ADVPN | ADVPN-ADVPN (needed for spoke-to-spoke traffic) |

### NAT

Source NAT (a pool 10.10.30.3-10.10.30.4 and an interface-PAT rule), a DNS destination NAT rule and proxy-ARP on `reth0.0` are kept in the configuration but the whole `security nat` hierarchy is deactivated on purpose. There is no Internet access through NAT in the final state; the private LANs communicate over the ADVPN.

## 5. Migration procedure and the errors I hit

### Forming the cluster

1. On node 0: `set chassis cluster cluster-id 1 node 0 reboot` (output: "Successfully enabled chassis cluster. Going to reboot now."). Node 1 joined the same cluster ID.
2. After the reboot the cluster showed Cluster ID 1 with node0 primary and node1 secondary for RG0, both at the default priority of 1.
3. Configured `reth-count 2`, the priorities and the RG1 preempt (section 4). The status then showed RG0 at 200/100, and RG1 first in `hold` on both nodes before becoming primary on node0.

### Reworking the interfaces

The single-node configuration still referenced standalone interfaces:

| Standalone interface | Old use |
|---|---|
| ge-0/0/0 | 10.10.10.1/30, internal zone |
| ge-0/0/1 | 10.10.30.1/29, ISP side, IKE external interface |
| ge-0/0/2, ge-0/0/3 | already set as `redundant-parent reth0` / `reth1` |

I deleted those, created `fab0`/`fab1` on ge-0/0/0 and ge-7/0/0, and moved the addresses to `reth0.0` and `reth1.0`. Junos rejected the commit three times, each time because something still referenced the old interfaces:

| Commit error | Cause | Fix |
|---|---|---|
| `Logical unit is not allowed on fabric member` | ge-0/0/0 still had `unit 0` | delete `interfaces ge-0/0/0` before using it as a fabric member |
| `Referenced interface must be configured under [edit interfaces] hierarchy` for `external-interface ge-0/0/1.0` | IKE gateway still pointed at the old interface | remove the reference first (here I used `deactivate security ike`) |
| `Interface ge-0/0/0.0 must be configured under interfaces` | zone `internal` still listed ge-0/0/0.0 | `delete security zones security-zone internal interfaces ge-0/0/0.0` |

To get the commits through I deactivated parts of the configuration: `security ike`, `security ipsec` and the NAT proxy-ARP (later the whole `security nat`). After the commit that removed the zone reference, the console session dropped (`Network error: Software caused connection abort`) and I reconnected.

**Mistake to avoid:** I re-activated `security ike` and the NAT proxy-ARP afterwards but forgot `security ipsec`. That caused the outage in section 6.

## 6. Troubleshooting: ADVPN was down after the migration

### Symptoms

- The cluster was healthy and eBGP to the ISP was Established. Only the VPN was broken.
- On the Branch, the IKE SA toward the hub (10.10.30.1) showed `DOWN` with an empty responder cookie, which means HQ never answered:

```
Index   State  Initiator cookie  Responder cookie  Mode    Remote Address
6498358 DOWN   0636efa7756f9c9e  0000000000000000  IKEv2   10.10.30.1
```

- On HQ, `show security flow session` showed IKE (UDP/500) arriving from both spokes on `reth0.0`, with many packets in and zero packets out:

```
Session ID: 36 ... HA State: Active
  In:  10.10.50.2/500 --> 10.10.30.1/500;udp, If: reth0.0, Pkts: 1704
  Out: 10.10.30.1/500 --> 10.10.50.2/500;udp, If: .local..0, Pkts: 0
Session ID: 37 ... HA State: Active
  In:  10.10.40.1/500 --> 10.10.30.1/500;udp, If: reth0.0, Pkts: 1701
  Out: 10.10.30.1/500 --> 10.10.40.1/500;udp, If: .local..0, Pkts: 0
```

  The same sessions were present on node1 with `HA State: Backup`, which shows the cluster was synchronizing sessions normally.
- From HQ, `ping 100.0.0.2` (a spoke tunnel address) had 100% loss. `ping 100.0.0.1`, HQ's own `st0` address, was answered with TTL 49 and about 156 ms, meaning the address was not local and the packet went out through the ISP: `st0.0` was down.

### Root cause

`show log advpn-ike` contained the same error at every commit made while IPsec was inactive (Dec 7 21:36:41, 21:40:11, 21:42:37 and Dec 8 06:50:06):

```
[Dec  8 06:50:06]KMD_INTERNAL_ERROR: kmd_read_securitycfg: No config found under [security ipsec].
```

and the configuration itself said so:

```
root@HQ# show security ipsec
##
## inactive: security ipsec
##
proposal IPSEC-PROP { ... }
policy IPSEC-POL { ... }
vpn HUB-VPN { ... }
```

The log also repeats `No SPUs are operational, skip sending to SPUs`. That line did not prevent the tunnels from coming up once IPsec was active, so on this vSRX it is not the cause.

### Fix

```
activate security ipsec
commit
```

After the commit the spokes' IKE SAs came up (for example Branch index 6498390 and DataCenter index 5789167 toward 10.10.30.1), and OSPF formed with both spokes. After traffic between the spokes, a direct spoke-to-spoke shortcut tunnel was created by ADVPN.

### Lesson

After any change that uses `deactivate`, search for leftovers before testing:

```
show | display set | match deactivate
show security ike | match inactive
show security ipsec | match inactive
```

## 7. Failover tests and results

All pings were continuous with the default one-second interval, so one lost packet means an outage of roughly one second. HQ-PC3 and HQ-PC4 are VPCS hosts at HQ.

### Test 1: RG1 manual failover (Dec 8)

| Time | Action |
|---|---|
| 09:09:12 | `request chassis cluster failover redundancy-group 1 node 1` |
| 09:09:36 | status: RG1 node1 priority 255 primary, manual yes, failover count 2 |
| 09:24:15 | `request chassis cluster failover reset redundancy-group 1` |
| 09:26:07 | second RG1 failover (status at 09:26:26: failover count 4) |
| 09:26:32 | reset again, only 25 seconds later |

Results:

| Traffic | Result |
|---|---|
| HQ-PC3 to 192.168.50.2 (through the HQ cluster) | 42 replies, 1 timeout at the failover (icmp_seq 12), none at the reset |
| Branch-PC1 to 192.168.80.2 (DataCenter LAN) | 48 replies, 0 loss |
| DC-PC1 to 192.168.50.2 (Branch LAN) | 36 replies, 0 loss |

The Branch and DataCenter pings were not affected because the two spokes talk over a direct shortcut tunnel and do not pass through HQ.

IKE SA state on the spokes stayed unchanged through the failover and the reset:

```
Branch:     6498390 UP  a13218ca450b3f6d  27b813a09bd25441  10.10.30.1   (09:09 to 09:26)
DataCenter: 5789167 UP  128b662c222bb4d7  89f3602fc44a7b79  10.10.30.1   (09:10 to 09:27)
```

These cookies are identical to the ones on HQ (section 8), so both sides are looking at the same SA.

Spoke-to-spoke shortcut: an earlier shortcut on the DataCenter (index 5789168 toward 10.10.40.1) was gone by 09:24. A new one appeared at about 09:24:41 on both sides with matching cookies (`0c61d3440a39a1fa / bfbd4345092269f2`): Branch index 6498392 toward 10.10.50.2 and DataCenter index 5789169 toward 10.10.40.1. So ADVPN can still create shortcuts after the cluster moved.

Note: early `ping` tests run from the DataCenter SRX CLI toward Branch LAN addresses (192.168.50.x, 192.168.60.x) showed 100% loss while the tunnels were up. PC-to-PC pings across the same path worked later. I did not investigate the CLI result; the likely reason is the source address the SRX uses for CLI pings, which I did not verify.

### Test 2: interface monitoring (Dec 8)

Added the four `interface-monitor` lines (section 4), then simulated a link failure. In a virtual lab, pulling the cable may not produce a link-down event, so I disabled the interface from the configuration:

```
set interfaces ge-0/0/1 disable
commit
```

Result at 13:23:36, during the failure:

```
Redundancy group: 1 , Failover count: 10
node0  0        secondary            yes     no       IF
node1  100      primary              yes     no       None
```

node0's priority fell from 200 to 0 (200 minus the weight of 255, floored at 0), the monitor-failure code `IF` appeared and RG1 moved to node1. After `delete interfaces ge-0/0/1 disable` and a commit, node0 went back to 200 and became primary again because of the preempt (failover count 11).

HQ state before, during and after the failure (13:22, 13:23, 13:25):

| Item | Before | During | After |
|---|---|---|---|
| IKE SAs | 2369039 and 2369040 UP | same indexes and cookies | same indexes and cookies |
| IPsec tunnels | 2 active | 2 active | 2 active |
| IPsec SA remaining lifetime | 1505 s | 1437 s | 1348 s |
| OSPF neighbors 100.0.0.2 and 100.0.0.3 | Full | Full | Full |

The lifetime counters kept counting down and the SPIs did not change, so the SAs were not renegotiated. A ping from HQ-PC4 to 192.168.50.2 (90 packets) lost one packet (icmp_seq 32) at the failover and none at the failback. Some stretches showed 60 to 120 ms replies and one 371 ms reply; the ping output has no timestamps, so I could not tie them to an event, and similar stretches appeared in runs without any change.

### Test 3: RG0 manual failover (Dec 8)

RG0 carries the control plane, so this test is harder than moving RG1.

| Time | Action and result |
|---|---|
| 13:42:16 | `request chassis cluster failover redundancy-group 0 node 1` |
| 13:42:30 | RG0: node0 `secondary-hold` (manual yes), node1 priority 255 primary, failover count 2 |
| 13:42:48 | `show security ike security-associations` is now printed under `node1:` with the same indexes and cookies (2369039, 2369040), both UP |
| 13:42:55 | `show security ipsec security-associations` under `node1:`: 2 tunnels, remaining lifetime 3239 / 3244 s |
| 13:43:02 to 13:43:26 | `show ospf neighbor` run five times on node0 returns `error: the routing subsystem is not running` |
| 13:43:41 | `request chassis cluster failover reset redundancy-group 0`: manual flag cleared, node1 stays primary (RG0 has no preempt) |
| 13:44:13 | failback to node0 is refused: `redundancy-group 0 on node0 is in secondary-hold state` |
| 13:44:25 | failback with the `force` option |
| 13:44:31 | node0 priority 255 primary (manual yes), failover count 3 |
| 13:51:52 | `request chassis cluster failover reset redundancy-group 0`: priorities back to 200/100, no manual flag |

Notes on this test:

- The OSPF error appeared because my session was on node0, which had become the RG0 secondary. The routing process does not run on the secondary, so the error does not mean OSPF was down. I did not check OSPF on node1 during the test. After the failback, OSPF showed both neighbors Full.
- A ping from HQ-PC4 to 192.168.50.2 sent 177 packets and lost 3 consecutive ones (icmp_seq 57 to 59). I could not match them to a specific command, because the VPCS output has no timestamps. For future runs, note the sequence number on screen when each command is typed.
- The `secondary-hold` state is a hold timer that prevents quick flapping. I bypassed it with `force`, which Junos warns can cause traffic loss. In production, wait for the timer to expire.

## 8. Final verification

After the cleanup (traceoptions removed, `reth0.0` returned to /29) I ran the checks on Dec 8 at about 22:16.

```
root@HQ# run show bgp summary
Peer          AS    InPkt OutPkt OutQ Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped
10.10.30.2  1000     1087   1100    0     1     8:13:56 Establ
  inet.0: 12/12/12/0

root@HQ# run show security ike security-associations
Index   State  Initiator cookie  Responder cookie  Mode   Remote Address
672747  UP     f678ade5bba4a9c5  6dbadfff795c24c7  IKEv2  10.10.50.2
672748  UP     8b0c4a314aee7093  37c0355aa71e20c6  IKEv2  10.10.40.1

root@HQ# run show security ipsec security-associations
Total active tunnels: 2     Total Ipsec sas: 2

root@HQ# run show ospf neighbor instance ADVPN-HQ-INSTANCE
Address      Interface  State  ID         Pri  Dead
100.0.0.2    st0.0      Full   100.0.0.2  128     -
100.0.0.3    st0.0      Full   100.0.0.3  128     -

root@HQ# run ping 10.10.30.2 count 3
3 packets transmitted, 3 packets received, 0% packet loss
```

Cluster state at the same time: RG0 and RG1 primary on node0 (200) and secondary on node1 (100), no manual flags.

Side effect of the address change: changing the mask on `reth0.0` restarted the eBGP session and the tunnels once. The BGP session shows 1 flap and an uptime that starts at the time of the change, and the IKE SAs have new indexes and cookies (672747 and 672748 instead of 2369039 and 2369040). Everything recovered by itself.

## 9. Observations and lessons

- **Control plane vs. data plane.** After the RG0 failover, IKE and IPsec output moved from `node0:` to `node1:`. IKE and routing run on the node that is primary for RG0, and the SA state is synchronized to the other node. Failing over only RG1 moves the interfaces, while IKE and OSPF stay where RG0 is primary. This is why RG1 failovers were almost invisible and the RG0 failover is the real control-plane test.
- **Routing commands on the secondary.** On the RG0 secondary node, routing commands return `routing subsystem is not running`. Run them on the primary, or log in to the other node.
- **RG0 has no preempt here.** After a manual RG0 failover, the node does not return by itself. Fail back manually (and expect `secondary-hold`), then clear the manual flag with the reset command.
- **Reset the manual flag.** A manual failover sets priority 255 and `Manual yes` until you run the reset command.
- **Simulate failures with `disable`.** Disabling the interface in the configuration is a reliable way to trigger the interface monitor in a virtual lab.
- **Deactivate leftovers.** The ADVPN outage was caused by one deactivated hierarchy that I forgot to re-activate. Check for `inactive:` after every migration.
- **PNETLab mapping.** NIC 2 becomes `em0` when a vSRX joins a cluster, so every data interface shifts by one position (section 2).
- **Changing the external interface address resets VPN and BGP once**, as shown in section 8.

## 10. Command reference

```
show chassis cluster status
show chassis cluster interfaces
show chassis cluster statistics
request chassis cluster failover redundancy-group 1 node 1
request chassis cluster failover reset redundancy-group 1
request chassis cluster failover redundancy-group 0 node 1
request chassis cluster failover reset redundancy-group 0
request chassis cluster failover redundancy-group 0 node 0 force

show security ike security-associations
show security ipsec security-associations
show security flow session
show log advpn-ike | last 100
show ospf neighbor instance ADVPN-HQ-INSTANCE
show bgp summary

show | display set | match deactivate
set interfaces ge-0/0/1 disable      # simulate a link failure in a virtual lab
request system configuration rescue save
```

Before publishing any configuration from this lab, remove the `root-authentication encrypted-password` line.