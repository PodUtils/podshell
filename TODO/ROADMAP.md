# Roadmap

The milestones of the work record for podshell, in order. Open work is an
entry in `TODO/`: this page names entries by id under the milestone of
their row and has no open checkbox.

## M0: Bootstrap and design

Workspace, static musl CI, `podshell-todo`, `pod-manual`, `pod-lab`, POSIX installer scaffold, `publish.yml` (`crates-io = false`) and terminal sync protocol spec (T-001, T-002).

## M1: PTY bridge, E2E and resumable sessions

Client/server PTY handling (`pod-term`, `pod-tty`), Noise XX E2E (`pod-e2e`), resumable session sync (`pod-session`) and local echo (T-003).

## M2: Strict-network transport negotiation

Direct, proxy, WebSocket, QUIC and relay carrier negotiation (`pod-link`, `pod-relay`, `pod-proxy`, `pod-ws`, `pod-quic`) for UDP-blocked networks (T-004).

## M3: QA and beta release

`pod-lab` lossy and proxy-only profiles, terminal conformance checks, blind QA bundle pass, signed `SHA256SUMS` and `ghcr.io/podutils/podshell` beta release (T-005).
