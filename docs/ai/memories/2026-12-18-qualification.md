# Qualification log - h42-multiwan

Date: 2026-12-18. Status: qualification validated by the owner.

This is a structured record of the conversation, not a verbatim transcript.

## Starting point

- Repository `gilles67/h42-multiwan`: initial commit only (`README.md`, `LICENSE`, `.gitignore`).
- Target: Go application, Debian 13 minimum, each internet connection isolated in its own VRF, a single active connection at a time.

## Decisions

| Topic | Decision |
|---|---|
| Experiment scope | Route failover, active monitoring, passive monitoring, link capabilities |
| Default route distribution | Route leaking from the WAN VRF to the client VRFs, single NAT level |
| VRFs, interfaces, addressing | systemd-networkd; required file changes must be documented |
| NAT | Static nftables rules, outside the application; documented example provided |
| IPv6 | Delegated prefixes, clients renumbered on failover |
| Client prefix change | networkd driven by the application: temporary drop-in in `/run/systemd/network`, then reload. To be validated in the lab |
| Backup link without delegated prefix | IPv4 only: IPv6 advertisement withdrawn from clients during backup |
| Link selection | Fixed priority, automatic failback after a stability period |
| Established sessions | Conntrack entries of the old WAN purged on failover |
| Failure detection | Timers configurable per WAN, with a default value |
| Active probe targets | Owner's server, public addresses, DNS and HTTPS checks |
| Passive session analysis | Hybrid: a small eBPF program (tc hook) selects sessions and copies packet headers, the Go application computes the statistics |
| Role of passive measurements | Confirmation: a passive anomaly starts active tests at once, and the active tests decide on the failover |
| Passive analysis capacity | Up to 10 Gb/s per connection, per-session sampling required |
| Link capabilities | Operator, public address, NAT level: owner's server, local deduction, TOML declaration. No third-party public service |
| Bandwidth | Interface counters and owner's iperf3 server; no active test on metered links |
| Control and visibility | CLI, HTTP/JSON API, Prometheus metrics; local access only |
| Local access | Control commands on a Unix socket protected by file permissions; read-only state and metrics on `127.0.0.1` |
| Vulnerability reports | GitHub private vulnerability reporting |
| Measurement server | Separate project, to be qualified on its own |
| Configuration | TOML |
| Delivery | `.deb` package |
| Lab | Several VMs on libvirt/KVM, created by shell scripts (virt-install, cloud-init) |

## Defaults validated by the owner

| # | Topic | Behaviour |
|---|---|---|
| 1 | Connection failure | All public addresses fail, or DNS and HTTPS fail together. One failing target is not enough |
| 2 | Only the owner's server unreachable | Alert, no failover |
| 3 | Default delays | Failover after 15 s, failback after 5 min of stability |
| 4 | All connections down | Keep the last active route and continue testing |
| 5 | Application stopped or crashed | Leave the route in place, check it at restart |
| 6 | Manual switch | `switch wan2` holds until `switch auto`, unless wan2 goes down |
| 7 | Service privileges | Dedicated user, only the necessary Linux capabilities, limited write access for networkd |
| 8 | Lab | 5 VMs: router, 2 ISPs, client, measurement server |
| 9 | Architectures | amd64 for the experiment, arm64 later |

## Constraints to document

- Route leaking requires distinct, non-overlapping networks (owner's requirement: explain and document).

## Open points

- Scope, name and interface of the measurement server project.

## Lab validation, in priority order

1. IPv6 prefix change through systemd-networkd (least certain part).
2. Route leaking with VRFs, NAT and connection tracking.
3. 10 Gb/s cannot be proven reliably between VMs: a load test on physical hardware is needed.

## Possible evolutions (not committed)

- Full eBPF analysis: statistics computed in the kernel, only aggregated results read by the application.
- Several connections active at the same time.

## Rationale - passive analysis

- Alternatives reviewed: conntrack only, NetFlow/IPFIX, nftables NFLOG, AF_PACKET capture, hybrid eBPF, full eBPF.
- The router does not terminate client sessions, so local TCP statistics cannot be used.
- Hybrid keeps the statistics in Go (easier to test and change) while selection in the kernel limits copies to user space.
- Sampling must be per session, not per packet, otherwise retransmission figures are wrong.
- TCP timestamps allow continuous round-trip measurements, as the ePPing tool does. When clients disable them, only the SYN to SYN/ACK delay remains.
- Known limit: QUIC is encrypted, so its retransmissions are not visible.

## Next steps

1. Review of the documentation by the owner.
2. Claude Code prompts in `docs/ai/prompt/`, starting with the lab.
