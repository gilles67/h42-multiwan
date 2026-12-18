# Architecture

This document describes the intended design. No code exists yet. Items marked **to validate** must be proven in the lab before the application depends on them.

## Scope

| Component | Responsibility |
|---|---|
| systemd-networkd | VRFs, interfaces, addressing, IPv6 prefix delegation, router advertisements |
| nftables (administrator) | NAT and filtering |
| h42-multiwan | Tests, selection, default routes in the client VRFs, conntrack purge, change of the advertised IPv6 prefix |
| Measurement server (separate project) | iperf3, probe target, returns the public address it sees |

Control commands use a Unix socket. State and metrics are read-only on `127.0.0.1`. See [security](security.md#local-interfaces).

The application does not create VRFs or interfaces, and does not write nftables rules.

## Network overview

```mermaid
flowchart LR
    subgraph Router
        subgraph V1[VRF wan1]
            wan1[wan1]
        end
        subgraph V2[VRF wan2]
            wan2[wan2]
        end
        subgraph VA[VRF LAN A]
            lana[lan-a]
        end
        subgraph VB[VRF LAN B]
            lanb[lan-b]
        end
        V1 -->|leaked default route| VA
        V1 -->|leaked default route| VB
    end
    ISP1((ISP 1)) --- wan1
    ISP2((ISP 2)) --- wan2
    lana --- CA[Clients A]
    lanb --- CB[Clients B]
```

## Route leaking

The default route is written in the table of each client VRF, with a next hop that belongs to the VRF of the selected connection. Packets cross from one VRF to the other inside the router, so they are translated once, on the WAN interface.

The return direction needs a route too: the VRF of the connection must know how to reach the client networks.

Illustration, with documentation addresses. The exact form is **to validate**:

```sh
# Outgoing: default route of LAN A through wan1
ip route replace default via 192.0.2.1 dev wan1 vrf lan-a

# Return: LAN A as seen from the VRF of wan1
ip route replace 10.10.0.0/24 dev lan-a vrf wan1
```

### Non-overlapping networks

Route leaking puts client networks and connection networks in the same routing decisions. Their addresses must therefore be distinct.

| Case | Result |
|---|---|
| A client network equals a connection network, for example both `192.168.1.0/24` | Not supported: the router cannot tell a client from a device on the operator side |
| Two client VRFs use the same network | Not supported: the return route in the connection VRF would be ambiguous |
| Two connections use the same network, for example two operator boxes in `192.168.1.0/24` | To validate: the VRFs separate the routes, but connection tracking must be checked |

The usual fix is to renumber the LAN side of the operator box, or the client network. Supporting overlapping networks would require a second level of NAT, which this project avoids.

## Connection states

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Up: tests pass
    Unknown --> Down: tests fail
    Up --> Suspect: test failure or passive anomaly
    Suspect --> Up: active tests pass
    Suspect --> Down: failure confirmed
    Down --> Recovering: tests pass
    Recovering --> Down: test failure
    Recovering --> Up: stable long enough
```

### Failure rule

A connection is down when one of these conditions lasts for the detection delay:

- all public addresses fail;
- DNS and HTTPS checks fail together.

If only the owner's measurement server is unreachable, the application raises an alert and does not fail over. One failing target is never enough.

| Delay | Default | Scope |
|---|---|---|
| Detection | 15 s | Configurable per connection |
| Stability before failback | 5 min | Configurable per connection |

### Selection

- The active connection is the one with the best priority among those that are up.
- If every connection is down, the last route stays in place and the tests continue.
- `switch wan2` forces a connection until `switch auto`, unless that connection goes down.
- If the application stops or crashes, the route stays in place. It is checked again at the next start.

## Failover sequence

```mermaid
sequenceDiagram
    participant M as Monitor
    participant S as Selector
    participant K as Kernel
    participant N as networkd
    participant C as Clients
    M->>S: wan1 is down
    S->>K: default routes to wan2 in client VRFs
    S->>K: purge conntrack entries of wan1
    S->>N: change delegated prefix source and reload
    N->>C: deprecate old prefix, advertise new one
```

Established sessions do not survive, because the public address changes. Purging the conntrack entries avoids sessions that stay bound to the old connection.

## IPv6

Clients use the prefix delegated by the active connection and are renumbered on failover.

1. The application writes a temporary drop-in file under `/run/systemd/network`.
2. It asks systemd-networkd to reload.
3. systemd-networkd advertises the new prefix, and the old one must be deprecated.

If the backup connection delegates no prefix, the IPv6 advertisement is withdrawn and clients use IPv4 only.

This is the least certain part of the design and is **to validate** first:

- Does systemd-networkd deprecate the old prefix when its source changes?
- How long do common clients keep using the old address? A client may keep the address configured for up to two hours (RFC 4862), but must stop preferring it.
- Does the reload disturb the other interfaces?

## System configuration

The administrator prepares these files. The examples show the principle, use documentation addresses and are **to validate** in the lab. A tested guide will replace them.

```ini
# /etc/systemd/network/10-vrf-wan1.netdev
[NetDev]
Name=vrf-wan1
Kind=vrf

[VRF]
Table=101
```

```ini
# /etc/systemd/network/20-wan1.network
[Match]
Name=wan1

[Network]
VRF=vrf-wan1
DHCP=yes
```

```ini
# /etc/systemd/network/30-lan-a.network
[Match]
Name=lan-a

[Network]
VRF=vrf-lan-a
Address=10.10.0.1/24
IPv6SendRA=yes
DHCPPrefixDelegation=yes

[DHCPPrefixDelegation]
UplinkInterface=wan1
```

`UplinkInterface=` is the setting that the application would override on failover.

```nft
# /etc/nftables.conf, NAT part only
table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        oifname { "wan1", "wan2" } ip saddr 10.10.0.0/24 masquerade
    }
}
```

## Monitoring

### Active

Probes leave through the VRF of the connection they test, including those of standby connections.

| Probe | Target | Purpose |
|---|---|---|
| Ping | Public addresses, measurement server | Reachability, latency, loss, jitter |
| DNS and HTTPS | Public names, measurement server | Detect a connection that answers ping but is unusable |
| Traceroute | Public addresses | Diagnosis, not used in the failure rule |

### Passive

```mermaid
flowchart LR
    P[Packets on wan1] --> E[eBPF program on tc hook]
    E -->|headers of selected sessions| R[(Ring buffer)]
    R --> G[Session analysis in Go]
    G --> S[Statistics]
    S -->|anomaly| A[Immediate active tests]
    A --> D{Failure confirmed?}
    D -->|yes| F[Failover]
    D -->|no| N[Keep route]
```

- The eBPF program selects whole sessions, then copies packet headers only. Sampling by packet would distort the retransmission figures.
- The Go side estimates round-trip time, retransmissions and unanswered connection attempts.
- A passive anomaly never causes a failover by itself.
- The target is 10 Gb/s per connection. VMs can validate the accuracy of the figures, not this load.
- QUIC (HTTP/3) is encrypted, so its retransmissions are not visible.

## Connection capabilities

| Capability | Source |
|---|---|
| IPv4, IPv6, delegated prefix | Local observation |
| Public address | Measurement server |
| NAT level | Local address compared with the public one. An address in `100.64.0.0/10` suggests carrier-grade NAT |
| Operator, media type, theoretical bandwidth, metered | Declared in the TOML file |
| Observed bandwidth | Interface counters |
| Measured bandwidth | iperf3 to the measurement server |

Metered connections get no active bandwidth test unless it is explicitly requested.

## Lab

Shell scripts create five VMs on libvirt/KVM with `virt-install` and cloud-init.

```mermaid
flowchart LR
    C[client] --- R[router]
    R --- F1[isp1]
    R --- F2[isp2]
    F1 --- M[measurement]
    F2 --- M
```

The ISP VMs simulate failures, loss, latency, prefix delegation and its absence.

## Open questions

- Final systemd-networkd behaviour for the IPv6 prefix change.
- Interaction between VRFs, NAT and connection tracking.
- Interface between the application and the measurement server, which is a separate project still to be qualified.
