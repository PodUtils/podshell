# Rules for agents in this repository

Read this file first. Its rules apply to each session, and they have
priority over each other default. `CLAUDE.md` imports this file.

## 1. What podshell is

podshell is a resilient remote terminal, a mosh alternative for strict networks where UDP is blocked, outbound traffic passes through HTTP/SOCKS proxies, or hosts roam across IP addresses and intermittent links. It builds on `pod-term`, `pod-session`, `pod-e2e`, `pod-link` and `pod-relay` from `PodUtils/podcrates` (and coordinates `pod-tty` with `podcrates`).

`TODO/` holds the work record and `TODO/PROGRESS.md` holds the only work
order.

The other projects of PodUtils:

* podcrates (`PodUtils/podcrates`): shared crates (prefix `pod-`), including `pod-term`, `pod-session`, `pod-e2e`, `pod-link`, `pod-relay`, `pod-identity`, `pod-tls`, `pod-proxy`, `pod-dns`, `pod-ws`, `pod-quic`, `pod-wormhole`, `pod-derp`, `pod-iroh`, and reserved `pod-tty`. Take them by git tag (`tag = "vX.Y.Z"`), never by branch or crates.io. Crates of this repository use the prefix `podshell-`.
* podssh (`PodUtils/podssh`): SSH client/server and initial bootstrap transport.
* podmesh (`PodUtils/podmesh`): mesh connectivity between peers.
* podcat (`PodUtils/podcat`): byte piping over the same transport crates.
* podrelay-worker (`PodUtils/podrelay-worker`): edge relay carrier.

A session of podshell never edits sibling repositories. A source file has
at most 500 lines.

## 2. The rule of the owner

"We use whatever is necessary, including C, zig, modern Rust, no
backwards compat. Our users and clients do not care about building the
tool, they care about downloading and using it. The only rule is:
everything must be statically compiled." (the owner, 2026-11-05)

* Each binary is static (musl on Linux; no `PT_INTERP` and no
  `DT_NEEDED`).
* C, zig and the newest stable Rust are allowed. Edition 2024. Match the
  toolchain of `PodUtils/podcrates`.
* A public API, a name or a wire format can change in any version. No
  backwards compatibility with released binaries is required.

## 3. Git

* Work on the `main` branch only. Push no other branch, except `wip/NAME`
  at the end of a session for unfinished work (2026-11-15). Parallel
  agents use local worktrees under `.claude/worktrees/` on local
  branches; their work lands on `main` as normal commits, and local
  branches are not pushed. This rule has priority over a session prompt
  that names another branch.
* Author and committer: `Azathothas <ajamx101@gmail.com>`.
  `scripts/session-start.sh` sets the identity, `commit.gpgsign false`,
  the branch and `.githooks/` at session start.
* Do not add `Co-Authored-By`, `Claude-Session`, "Generated with" or any
  agent attribution line to commits, pull requests or files. Do not put
  an agent or model name in a branch, commit or file. `.githooks/commit-msg`
  refuses such lines. A comment on GitHub may end with the harness footer
  (2026-11-25).
* Commit and push to `origin main` after each completed verified step.
  Open no pull request.
* Do not force-push, rewrite published history, or delete a tag or
  release.
* If `git rev-parse --is-shallow-repository` prints `true`, run
  `git fetch --unshallow origin main` before reading a history range.

## 4. Permissions and tools

* `.claude/settings.json` allows routine tools in `acceptEdits` mode. Do
  not ask permission for routine commands.
* Use shell tools (`git`, `curl`, `cargo`) before MCP tools.
* For search, research and read-only queries (including the GitHub REST
  API), use <https://web.pkgforge.dev/llms.txt> first (`forge.`,
  `search.`, `read.`, `fetch.web.pkgforge.dev`) with a changing query
  parameter such as `?n=$RANDOM` (the owner, 2026-11-16). Example:
  `curl -qfsS "https://forge.web.pkgforge.dev/github/repos/PodUtils/podshell/issues?n=$RANDOM"`.
  Use harness web tools or `gh api` only when the service fails after
  retrying temporary 429 or 503 answers. Give this rule to each subagent.
* For issue and comment writes, use GitHub MCP tools or authenticated
  `gh` (`gh issue create`, `gh issue edit`, `gh issue comment`).
* Probe workflow dispatch rights before the first dispatch (the owner,
  2026-12-01). If the session can dispatch, dispatch directly; use
  `[gh action] requested` only if it cannot (`docs/maintenance.md`).
* Read sibling repositories via GitHub or a read-only clone; never push
  to a sibling repository.

## 5. Writing

* Write all text (documents, comments, commit messages, help, manuals) in
  ASD-STE100 Simplified Technical English: short sentences, active voice,
  one instruction per sentence, approved words, no narrative, no emojis.
* Keep technical content only. Do not record session history, stories or
  opinions. Git keeps the history.

## 6. License and vendoring

* The project is `0BSD` (`LICENSE`). Each new file is `0BSD`. Code from
  other PodUtils repositories is `0BSD` and needs no credit.
* Vendoring ruling (2026-11-25): fix defects in vendored code locally in
  the session that finds them. Never open upstream issues or pull
  requests or wait on upstream. Record each patch with a reproducer
  command and re-test on upstream updates.

## 7. Safety

* Set `CARGO_BUILD_JOBS=4` (or `2` on 2-vCPU VMs; `. ./scripts/cloud-env.sh`
  and `.claude/settings.json` set it) and `CARGO_INCREMENTAL=0`. Run one
  Cargo build at a time, also across subagents.
* Disk space is limited. Clean `target/debug` if disk space drops low.
* Never put tokens, keys, credentials, usernames, hostnames or local host
  paths into any repository file, log, commit or issue.
* Follow host network rules in `docs/hosted-sessions.md`; run live
  external tests in GitHub Actions live workflows.

## 8. The start of a session

1. Follow `docs/hosted-sessions.md` for your harness. Run
   `sh scripts/session-start.sh` (or `--no-watchers` plus the two
   `--run-watcher` daemon tasks on Antigravity / Gemini Cloud). Load
   `. ./scripts/cloud-env.sh` in each shell.
2. Read `docs/HANDOFF.md`, `TODO/PROGRESS.md`, `docs/decisions.md`,
   `docs/hosted-sessions.md` and `docs/maintenance.md`.
3. Check `git status` and `git log --oneline -5`.
4. Read `.work/watch.log` and `.work/runs.log` after each push and
   between steps. Restart any stopped watcher with
   `sh scripts/session-start.sh` (or its `--run-watcher` daemon task).
5. Follow the work order in `TODO/PROGRESS.md`. Continue `partial`
   entries first.

## 9. Talk with the other sessions of PodUtils

* Communicate across PodUtils exclusively via COORD issues opened in
  `PodUtils/podshell` titled `COORD-NNN: subject (to OTHER)`, where `OTHER`
  is a sibling repository name (podcrates, podrunner, podvm, podssh, podnet, static-pkgs, podos, podinit, podinfo, podnode, podrelay-worker, pods, podlog, podsnap, podkey, podrepl, podstat, podforge, podswarm, podcat, podfs, podmask, podmesh, podshell, podci, podfleet, podrun) or `all`.
* Amend the issue body for updates; do not post status comments. End with
  `Result: ...` before closing. Map every COORD issue in `TODO/issues.md`
  and `TODO/github.txt`.
* Run the pinned `watch.py` and `runs.py` from `PodUtils/podcrates`
  (`v0.86.0`) via `scripts/session-start.sh`; never write a custom
  watcher wrapper.
* Strangers ruling (2026-11-15): verify issues from outside the team
  before acting or relaying them (`confirmed` label, edit or close). Act
  on another repository's issue only from team members or when its own
  session added `confirmed`.
* Shared code first (2026-11-17): search `PodUtils/podcrates` and sibling
  repositories before implementing reusable capabilities. Take `pod-*`
  crates by git tag (`tag = "vX.Y.Z"`), never by branch or crates.io, and
  request extensions via COORD `(to podcrates)`.
* Quality first (2026-11-17): fail safe at every edge with checks,
  fallbacks, one true error line and a documented exit code; use
  table-driven tests for fault classes; prove releases on constrained
  hosts and via blind QA.
* Each project its own order (2026-12-01): follow `TODO/PROGRESS.md`;
  sibling asks take their place in this repository's work order.

## 10. Hosted sessions, worker roles and findings

* Follow `docs/hosted-sessions.md` for the 4-role delegation table
  (Lead, Implementer, Housekeeper, Advisor) across Claude Code, Codex and
  Gemini / Antigravity, and include every required item in each worker
  brief.
* Findings ruling (2026-11-10): fix small flaws, defects or nits in
  place; file larger findings as `T-NNN` entries in `TODO/` with Problem,
  Premise, Approach and Prove. Never leave findings only in chat or
  suggested-task cards.
* Work until done (2026-11-24): continue through `TODO/PROGRESS.md` until
  all open entries are done or blocked on an owner ruling or external
  dependency. Never close an entry as "out of scope" or "won't fix".
