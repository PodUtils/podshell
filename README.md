# podshell

A resilient remote terminal, a mosh alternative for strict networks. `podshell` survives IP roaming, high latency, proxy-only egress and UDP-blocked firewalls as a single static binary built on `PodUtils/podcrates`.

## Status

Skeleton: design and work record only (T-001, T-002). No binary or release exists as of 2026-12-01.

## Planned capabilities

* Synchronize terminal screen state and resize/signal events across disconnects and IP changes using `pod-term`, `pod-session`, `pod-e2e` and `pod-tty` (coordinated with `podcrates`) (T-002, T-003).
* Traverse strict firewalls and proxy-only networks where mosh fails via `pod-link`, `pod-relay`, `pod-proxy`, `pod-ws`, `pod-quic`, `pod-derp` and `pod-iroh` (T-004).
* Support speculative local echo, scrollback safety, clean terminal restoration on exit, and zero-root operation (T-003).
* Ship one static musl binary, one generated manual (`podshell man --no-pager`), and one hermetic POSIX `sh` installer verified in `pod-lab` profiles (T-001, T-005).

## Relationship to PodUtils

* `PodUtils/podcrates`: provides `pod-term`, `pod-session`, `pod-e2e`, `pod-link`, `pod-relay`, `pod-identity`, `pod-tls`, `pod-proxy`, `pod-dns`, `pod-ws`, `pod-quic`, `pod-wormhole`, `pod-derp`, `pod-iroh`, `pod-manual`, `pod-lab`, `pod-todo`, `pod-release` and `pod-testkit`, and holds reserved `pod-tty`.
* `PodUtils/podssh`, `PodUtils/podmesh`, `PodUtils/podcat`, `PodUtils/podrelay-worker`: sibling remote-access and transport tools.

## Documents

* [AGENTS.md](AGENTS.md) — Rules for every agent session.
* [docs/HANDOFF.md](docs/HANDOFF.md) — Fresh-session onboarding and current state.
* [docs/decisions.md](docs/decisions.md) — Owner rulings and project calls.
* [docs/hosted-sessions.md](docs/hosted-sessions.md) — Harness startup, watchers and worker roles.
* [docs/maintenance.md](docs/maintenance.md) — Issue triage, COORD protocol, workflow dispatch and release checklist.
* [TODO/PROGRESS.md](TODO/PROGRESS.md) — Work order, counts and questions for the owner.
* [TODO/ROADMAP.md](TODO/ROADMAP.md) — Milestones and exit criteria.
* [SECURITY.md](SECURITY.md) — Vulnerability reporting policy.

## License

`0BSD` ([LICENSE](LICENSE)).
