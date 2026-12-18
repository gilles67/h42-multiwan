# Security

This document lists the security measures planned for `h42-multiwan`. No code exists yet: every measure below is a requirement to implement and verify, not a protection already in place.

## What is at stake

The service runs on a router, changes routes and reads packet headers. The main risks are:

| Risk | Planned measure |
|---|---|
| Takeover of the service gives control of routing | Dedicated user, minimal capabilities, systemd sandboxing |
| Unauthorised switch or configuration change | Local access only, restricted control interface |
| Client networks exposed through route leaking | Filtering rules required, documented below |
| Disclosure of user traffic | Headers only, nothing written to disk |
| False failover caused by forged or lost replies | Several targets, replies matched to requests, delays |
| Compromised dependency or build | Pinned versions, vulnerability scan |

## Privileges

The service runs under its own system user, not root. Only the necessary Linux capabilities are granted:

| Capability | Use |
|---|---|
| `CAP_NET_ADMIN` | Routes, conntrack purge, tc attachment |
| `CAP_NET_RAW` | Ping and traceroute |
| `CAP_BPF` | Loading the eBPF program |

The final list will be reduced to what the tests prove necessary.

- The service may write only to its own drop-in files for systemd-networkd, and may ask only for a reload.
- The systemd unit will use options such as `NoNewPrivileges=`, `ProtectSystem=strict`, `ProtectHome=` and `PrivateTmp=`.

## Local interfaces

The CLI, API and metrics are not reachable from the network. Remote access goes through SSH or a reverse proxy managed by the administrator.

A loopback port is open to every local user of the router. The two kinds of access are therefore separated:

- control commands on a Unix socket protected by file permissions;
- read-only state and metrics on `127.0.0.1`.

## Route leaking and filtering

A VRF separates networks, and route leaking deliberately opens a path between them. The return routes also make client networks reachable from the VRF of the connection. NAT is not a firewall.

The administrator must therefore filter forwarded traffic with nftables:

- accept sessions opened by clients, and their replies;
- drop new sessions coming from a connection;
- drop traffic between client VRFs unless wanted;
- apply the same policy to IPv6, where clients have public addresses.

A tested example will be provided with the lab.

## Passive analysis and privacy

- Packet headers only, and no payload analysis.
- Headers stay in memory for the time of the computation and are not written to disk.
- Logs and metrics contain aggregated figures per connection, without client addresses or visited destinations.

## Configuration and secrets

- The configuration file belongs to root and is not writable by the service.
- It is validated completely before use. An invalid file is rejected.
- No secret may be committed to this public repository. Real addresses, operator names and server names must be replaced by documentation values.

## Development practices

- All external input is validated: configuration, API requests, DNS, HTTPS and measurement server replies, packet headers.
- External commands, if any, are run without a shell and with separated arguments.
- TLS certificates are always verified.
- Parsers of untrusted data are covered by fuzz tests.
- CI will run `go vet`, the tests with the race detector, and `govulncheck`.
- Dependencies are few, pinned by `go.sum` and reviewed on update.
- The eBPF program is built from the source in this repository.

## Known limits

- The application does not protect against an administrator of the router.
- An operator can influence the test results of its own connection.
- Pinging public addresses and checking public names reveals the router's presence to those services.

## Reporting a vulnerability

Do not publish details in a public issue. Use GitHub private vulnerability reporting: **Security** tab of the repository, then **Report a vulnerability**. The owner must enable this feature in the repository settings.
