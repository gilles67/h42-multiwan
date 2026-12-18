# h42-multiwan

Monitor several internet connections on a Debian router and keep client networks online by moving the default route to a working connection.

> **Status: design.** The requirements are qualified. No code has been written yet, so nothing can be installed.

## What it does

Each internet connection lives in its own Linux VRF. `h42-multiwan` runs on the router and has three roles:

1. **Failover**: leak the default route of the selected connection into the client VRFs. One connection is active at a time.
2. **Monitoring**: test each connection actively (ping, DNS, HTTPS, with traceroute for diagnosis) and observe the quality of established sessions passively.
3. **Capabilities**: establish what each connection offers (IPv4/IPv6, NAT level, operator, theoretical and measured bandwidth, media type, metered or not).

```mermaid
flowchart LR
    I1((Internet)) --- W1[VRF wan1]
    I2((Internet)) --- W2[VRF wan2]
    W1 == active default route ==> A[VRF LAN A]
    W1 == active default route ==> B[VRF LAN B]
    W2 -. standby .-> A
    W2 -. standby .-> B
```

## Requirements

- Debian 13 or later, amd64 for the experimental version.
- VRFs, interfaces and addressing configured with systemd-networkd.
- NAT rules written by the administrator in nftables.
- Client networks and connection networks that do not overlap. See [why](docs/architecture.md#non-overlapping-networks).

## Main choices

| Topic | Choice |
|---|---|
| Language | Go, with a small eBPF program for packet selection |
| Configuration | TOML |
| Control and visibility | CLI, HTTP/JSON API and Prometheus metrics, local access only |
| Selection | Fixed priority, automatic failback |
| Delivery | `.deb` package |

## Roadmap

### Experimental version

| Step | Content |
|---|---|
| 1. Lab | Five libvirt/KVM VMs created by shell scripts |
| 2. Feasibility checks | Route leaking with NAT, IPv6 prefix change through systemd-networkd |
| 3. Failover | Active tests, selection, default route, conntrack purge, CLI |
| 4. Visibility | HTTP/JSON API, Prometheus metrics |
| 5. Capabilities | NAT level, operator, IPv4/IPv6, bandwidth |
| 6. Passive analysis | eBPF selection, statistics in Go |
| 7. Packaging | `.deb` package and systemd service |

### Next

- arm64 support.
- Load test of the passive analysis on physical hardware, up to 10 Gb/s.

### Possible evolutions, not committed

- Passive analysis entirely in eBPF.
- Several connections active at the same time.

## Documentation

- [Architecture](docs/architecture.md)
- [Security](docs/security.md)
- [Qualification log](docs/ai/memories/2026-12-18-qualification.md)

Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). Code and documentation are written in English.

## License

[MIT](LICENSE)
