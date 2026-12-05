# LACP EtherChannel Configuration and Troubleshooting

Cisco Packet Tracer lab by Michael Bessard.

## Overview

Configured two FastEthernet links between SW1 and SW2 as a Layer 2 LACP EtherChannel carrying VLANs 10 and 20. Migrated traffic from the original GigabitEthernet trunk, verified connectivity, shut down one member, and confirmed connectivity through the surviving member. Restored the link and verified that both ports rejoined the bundle.

During migration, DHCP renewal failed with DHCP snooping enabled on SW2 despite trusted physical member ports. Disabling snooping on SW2 restored renewal. This workaround and its security tradeoff are documented below; the underlying implementation cause was not conclusively established.

**Lab file:** [lacp-etherchannel-troubleshooting.pkt](lacp-etherchannel-troubleshooting.pkt)

## Topology

| Connection | Final role |
|---|---|
| SW1 Fa0/23 to SW2 Fa0/23 | LACP member of Port-channel1 |
| SW1 Fa0/24 to SW2 Fa0/24 | LACP member of Port-channel1 |
| SW1 G0/1 to SW2 G0/1 | Original trunk, administratively shut down at both ends |
| SW1 G0/2 to R1 G0/0 | Existing router-on-a-stick trunk |
| PC1 to SW1 Fa0/1 | VLAN10 DHCP client; existing sticky MAC port security |
| PC3 to SW2 Fa0/1 | VLAN10 static client, 192.168.10.13/24 |
| PC2 to SW1 Fa0/2 | VLAN20 static client, 192.168.20.12/24 |
| PC4 to SW2 Fa0/2 | VLAN20 DHCP client |
| PC5 to SW2 Fa0/3 | Existing VLAN10 endpoint port with PortFast and BPDU Guard |

R1 provides VLAN gateways 192.168.10.1/24 and 192.168.20.1/24 and DHCP service. The temporary SW3 from the previous lab remained disconnected.

## Concepts and design choices

EtherChannel presents multiple physical links as one logical port-channel. Spanning tree evaluates that logical connection rather than treating each bundled member as an independent parallel path. STP still runs and can block the port-channel if another path creates a loop.

LACP (Link Aggregation Control Protocol) negotiates membership. Both switches used `mode active` to initiate negotiation. Member ports and the port-channel used matching trunk settings, allowing VLANs 10 and 20 with native VLAN1.

Two 100 Mbps members provide up to 200 Mbps aggregate link capacity in each direction across multiple conversations. A single conversation generally uses one member. No throughput or load-distribution measurement was performed.

The original link was GigabitEthernet, so this exercise demonstrates bundling and member redundancy, not a bandwidth upgrade over the previous 1 Gbps trunk.

## Prepare the bundle

On both SW1 and SW2, while the new ports were disconnected:

```text
enable
configure terminal
interface range fastEthernet0/23 - 24
 shutdown
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 1 mode active
exit
interface port-channel 1
 description LACP-BETWEEN-SW1-SW2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
show etherchannel summary
```

The preparation outputs showed `Po1(SD)` and both members `(D)`, expected while the physical ports were down.

Connected the two member links with copper crossover cables, Fa0/23 to Fa0/23 and Fa0/24 to Fa0/24. Enabled the ports on both switches:

```text
configure terminal
interface range fastEthernet0/23 - 24
 no shutdown
end
show etherchannel summary
```

Both switches showed:

```text
Po1(SU)    LACP    Fa0/23(P) Fa0/24(P)
```

| Flag | Meaning |
|---|---|
| S | Layer 2 port-channel |
| U | Port-channel in use |
| P | Member bundled in the port-channel |
| D | Down |

## Migrate the inter-switch path

Shut down the original trunk on both switches:

```text
configure terminal
interface gigabitEthernet0/1
 shutdown
end
```

After allowing spanning tree to settle, checked both switches:

```text
show interfaces trunk
show etherchannel summary
```

Po1 was trunking, with VLANs 10 and 20 allowed, active, and forwarding on both switches. Both members remained bundled. SW1 also showed G0/2 trunking to R1.

From PC1:

```text
ping 192.168.10.13
```

The baseline ping to PC3 returned four replies with 0% loss.

## DHCP snooping investigation

SW2 had DHCP snooping enabled for VLANs 10 and 20 from an earlier lab. Its former trusted server-reply path was G0/1, which was now shut down. Added trust to the new physical members on SW2:

```text
configure terminal
interface range fastEthernet0/23 - 24
 ip dhcp snooping trust
exit
end
show ip dhcp snooping
```

The output confirmed Fa0/23 and Fa0/24 trusted, Option 82 insertion disabled, and hardware-address verification enabled. PC4 still failed to renew after releasing its address and eventually showed 169.254.112.98/16 with no gateway.

Attempting `ip dhcp snooping trust` under `interface port-channel 1` was rejected by this Packet Tracer device, as reported during the exercise. An exact parser-error screenshot was not collected.

To isolate the interaction, disabled snooping on SW2 only:

```text
configure terminal
no ip dhcp snooping
end
```

Then on PC4:

```text
ipconfig /release
ipconfig /renew
ipconfig
```

PC4 obtained **192.168.20.27/24**, mask **255.255.255.0**, gateway **192.168.20.1**. This established that disabling SW2 snooping restored DHCP acquisition in the current setup. It did not establish a general incompatibility between LACP and DHCP snooping on real Cisco switches or prove the precise simulated drop mechanism.

### Final workaround and tradeoff

DHCP snooping was left disabled on SW2 for this EtherChannel exercise. SW1's existing snooping configuration was left enabled, with its router-facing G0/2 trusted. The trusted member-port settings on SW2 do not provide enforcement while snooping is globally disabled.

SW2 therefore does not enforce DHCP snooping protection locally in the saved lab. Disabling a security feature is a documented simulation workaround, not a production resolution. A production investigation would check the exact platform's supported configuration and packet/drop evidence before selecting a fix.

## Single-member failure test

With the original G0/1 path still shut down at both ends, shut down Fa0/23 on SW1 only:

```text
configure terminal
interface fastEthernet0/23
 shutdown
end
show etherchannel summary
```

SW1 showed:

```text
Po1(SU)    LACP    Fa0/23(D) Fa0/24(P)
```

From PC1:

```text
ping 192.168.10.13
```

PC1 received four replies with 0% loss. The logical connection stayed operational using Fa0/24. The ping was run after the member was shut down; continuous traffic and packet loss at the exact failure instant were not measured.

## Restore and save

Restored Fa0/23 on SW1:

```text
configure terminal
interface fastEthernet0/23
 no shutdown
end
```

Checked both switches:

```text
show etherchannel summary
```

Both showed `Po1(SU)` with `Fa0/23(P) Fa0/24(P)` again. PC1's repeated ping to 192.168.10.13 returned four replies with 0% loss.

Saved both switches:

```text
copy running-config startup-config
```

Saved the Packet Tracer project. The final state has both EtherChannel members operational, G0/1 shut down on both switches, and DHCP snooping disabled on SW2 as documented above.

## Observed results

| Stage | Check | Result |
|---|---|---|
| Formation | Both switch summaries | Po1(SU), both members (P) |
| Migration | Trunk output on both switches | Po1 forwarding VLANs 10 and 20 |
| Baseline | PC1 to PC3 | 4/4 replies, 0% loss |
| DHCP investigation | PC4 renewal with SW2 snooping enabled | Failed despite trusted physical members |
| Workaround | PC4 renewal with SW2 snooping disabled | 192.168.20.27/24, gateway 192.168.20.1 |
| Member failure | SW1 summary | Po1(SU), Fa0/23(D), Fa0/24(P) |
| Member failure | PC1 to PC3 after shutdown | 4/4 replies, 0% loss |
| Recovery | Both summaries | Both members bundled again |
| Recovery | PC1 to PC3 | 4/4 replies, 0% loss |

## Screenshot evidence

| Screenshot | Evidence |
|---|---|
| [01-sw1-etherchannel-baseline.png](01-sw1-etherchannel-baseline.png) | SW1 bundle formed |
| [02-sw2-etherchannel-baseline.png](02-sw2-etherchannel-baseline.png) | SW2 bundle formed |
| [03-sw1-trunk-verification.png](03-sw1-trunk-verification.png) | SW1 trunk and bundle after migration |
| [04-sw2-trunk-verification.png](04-sw2-trunk-verification.png) | SW2 trunk and bundle after migration |
| [05-baseline-connectivity.png](05-baseline-connectivity.png) | PC1 to PC3 baseline ping |
| [06-sw2-snooping-trust.png](06-sw2-snooping-trust.png) | Trusted physical members on SW2 |
| [07-dhcp-renewal-failure.png](07-dhcp-renewal-failure.png) | PC4 renewal failures and self-assigned address |
| [08-dhcp-renewal-workaround.png](08-dhcp-renewal-workaround.png) | DHCP acquisition after the workaround |
| [09-single-member-down.png](09-single-member-down.png) | Fa0/23 down; port-channel still operational |
| [10-single-member-connectivity.png](10-single-member-connectivity.png) | Successful ping through surviving member |
| [11-sw1-bundle-restored.png](11-sw1-bundle-restored.png) | Both members restored on SW1 |
| [12-sw2-bundle-restored.png](12-sw2-bundle-restored.png) | Both members restored on SW2 |
| [13-restored-connectivity.png](13-restored-connectivity.png) | Successful ping after restoration |

## Lessons and limits

- Verify the logical bundle and each member, not just physical link lights.
- Verify trunk VLAN forwarding separately from LACP formation.
- Disable alternate paths when testing whether a bundle survives member failure.
- A working ping does not prove DHCP acquisition works; existing addressing can conceal DHCP problems.
- Document security workarounds and distinguish observed behavior from an assumed root cause.
- Aggregate capacity does not imply a single flow uses every member.

This exercise did not measure throughput, hash distribution, failure-time convergence, or restart persistence. It did not test both members failing, passive/passive negotiation, or a deliberate member-configuration mismatch. VLAN20 DHCP acquisition was verified, but cross-VLAN ping connectivity and DHCP renewal with one member down were not tested.
