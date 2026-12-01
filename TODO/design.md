Terminal synchronization protocol, PTY bridge and strict-network transports for podshell.

# T-002: Write resilient terminal protocol, state-sync and local-echo specification

**Source:** Repository skeleton (2026-12-01)
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Define the client/server session bootstrap, terminal state diffing and synchronization frames, speculative local echo rules, resize/signal propagation, and carrier handover across `pod-term`, `pod-session`, `pod-e2e`, `pod-link`, `pod-relay` and `pod-tty`.

## Premise

`PodUtils/podcrates` `v0.86.0` ships `pod-term`, `pod-session`, `pod-e2e`, `pod-link` and `pod-relay`; `pod-tty` is reserved on crates.io. No design document exists in `podshell` as of 2026-12-01.

## Approach

Write docs/design.md defining wire frames, reconnect and roaming state machines, SSH/wormhole/direct bootstrap modes, exit codes and COORD asks for `pod-tty` in `podcrates`.

## Prove

```sh
cargo todo check
```

# T-003: Implement PTY bridge, Noise XX E2E and resumable terminal session state

**Source:** Repository skeleton (2026-12-01)
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

Provide client and server terminal endpoints with raw-mode safety, PTY process lifecycle, `SIGWINCH` resize sync, Noise XX encryption (`pod-e2e`), and resumable session recovery (`pod-session`) across dropped links.

## Premise

Depends on T-001 and T-002. `pod-term`, `pod-session` and `pod-e2e` exist in `PodUtils/podcrates` `v0.86.0`; generic PTY code coordinates with `pod-tty` via COORD `(to podcrates)`.

## Approach

Build client/server state machines over `pod-term`, `pod-session` and `pod-e2e`, guarantee terminal restoration on every error or signal path, and add deterministic reconnect and packet-drop tests.

## Prove

```sh
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

# T-004: Implement strict-network transport negotiation for proxy-only and UDP-blocked hosts

**Source:** Repository skeleton (2026-12-01)
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Traditional mosh fails when UDP is blocked or an HTTP proxy is the only egress path. podshell must negotiate and fail over across direct, QUIC, WebSocket, proxy and relay carriers seamlessly.

## Premise

Depends on T-003. `pod-link`, `pod-relay`, `pod-proxy`, `pod-ws` and `pod-quic` exist in `PodUtils/podcrates` `v0.86.0`.

## Approach

Integrate carrier racing and fallback via `pod-link`, `pod-relay`, `pod-proxy`, `pod-ws` and `pod-quic`, keeping the terminal session alive across carrier switches, with offline `pod-testkit` fault injection.

## Prove

```sh
cargo test --workspace --all-features
```
