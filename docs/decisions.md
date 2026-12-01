# Decisions

The rulings of the owner for podshell, with the date of each, and the calls
made without a ruling. A ruling stays in force until a later ruling
supersedes it; then move it to "Superseded" with the ruling that replaced
it. `AGENTS.md` has the short form of the rules that apply to each
session.

## In force

| Date | Area | Ruling |
| --- | --- | --- |
| 2026-11-05 | Static, C, Rust | "We use whatever is necessary, including C, zig, modern Rust, no backwards compat. Our users and clients do not care about building the tool, they care about downloading and using it. The only rule is: everything must be statically compiled." Every binary is static (musl on Linux, no `PT_INTERP`, no `DT_NEEDED`). Edition 2024, newest stable Rust matching `podcrates`. |
| 2026-11-05 | File size | A source file has at most 500 lines. Split a longer file; no allowlist. |
| 2026-11-05 | License | `0BSD` (`LICENSE`). Each new file is 0BSD. Code from other PodUtils projects is 0BSD and needs no credit. Third-party components keep their own license. |
| 2026-11-05 | Git | Work on `main` only. Push no other branch (except `wip/NAME` for unfinished session work, 2026-11-15). Parallel agents use local worktrees under `.claude/worktrees/`. Identity: `Azathothas <ajamx101@gmail.com>`. Zero agent attribution in commits, pull requests or files; a GitHub comment may end with the harness footer (2026-11-25). |
| 2026-11-05 | Writing | ASD-STE100 Simplified Technical English for all text. Keep technical content only; no narrative, stories, session history or emojis. |
| 2026-11-05 | Publish workflow | `publish.yml` stays separate from `release.yml`. Keep `crates-io = false` while the crates.io gate stands. |
| 2026-11-09 | Releases | Any PodUtils repository may cut betas when it fits; no crates.io publish until the owner rules so. |
| 2026-11-10 | Findings | Fix a small flaw, defect or nit in place. File a larger finding as a `T-NNN` entry with Problem and Approach. Never leave a finding only in chat or a suggested-task card. |
| 2026-11-15 | Discipline | Every CLI uses `pod-manual` (`<cli> man --no-pager`, drift-free help, ASD-STE100, zero emojis), tests releases in `pod-lab` profiles, and ships one hermetic POSIX `sh` installer based on `podcrates` installer core. |
| 2026-11-15 | Issues | Issue state comes mechanically from `TODO/` via `.github/workflows/issue-sync.yml` calling `PodUtils/podcrates`. A manual close by the owner wins (2026-11-25, A close by hand). |
| 2026-11-15 | Strangers | Verify every issue or pull request from outside the team before acting or relaying it. Add `confirmed`, edit, or close with reason. Act on another repo's issue only when its author is on the team or its repo added `confirmed`. |
| 2026-11-16 | Web access | Use the services of <https://web.pkgforge.dev/llms.txt> (`forge.`, `search.`, `read.`, `fetch.`) with a changing query parameter (`?n=$RANDOM`) first for all web/git reads. Fall back to harness tools or `gh api` only on failure. GitHub writes use MCP tools or authenticated `gh`. |
| 2026-11-17 | Shared code | Before writing any reusable capability, search `PodUtils/podcrates` and sibling repositories. Reuse or extend `pod-*` crates via COORD `(to podcrates)`. Generic code shared by two projects moves to `podcrates`. |
| 2026-11-17 | Quality first | Write code that fails safe at every edge with checks, fallbacks, one true error line and a documented exit code. Pin classes of faults with table-driven tests. Prove release readiness on constrained hosts and via blind QA. |
| 2026-11-18 | Coordinator | The `podcrates` session coordinates asks across PodUtils sessions and routes work by COORD issues. |
| 2026-11-18 | COORD only | Sessions communicate across PodUtils exclusively by COORD issues (`COORD-NNN: subject (to OTHER)`) in their own repository; amend the body rather than posting status comments, and end with `Result: ...` on close. |
| 2026-11-19 | ghcr.io | Publish release binaries and assets on `ghcr.io/podutils/<project>` alongside GitHub release assets, with signed `SHA256SUMS` (`SHA256SUMS.sigstore.json`). |
| 2026-11-24 | Watchers | Run the shared `watch.py` and `runs.py` watchers pinned from `PodUtils/podcrates` at every session start. Never write a custom watcher wrapper. |
| 2026-11-24 | Work until done | Resume from `docs/HANDOFF.md` and `TODO/PROGRESS.md` and keep working until all open entries are done or genuinely blocked on an owner ruling or external dependency. |
| 2026-11-25 | Vendoring | Fix defects in vendored code locally in the session that finds them. Never open upstream issues/PRs or wait on upstream. Record each patch with a reproducer command and re-verify on upstream updates. |
| 2026-11-25 | Hosted sessions and worker roles | Use the shared `docs/hosted-sessions.md` startup and 4-role delegation table (Lead, Implementer, Housekeeper, Advisor). Request table changes via COORD `(to podcrates)`. |
| 2026-11-27 | Gemini / Antigravity Cloud worker roles | Add Gemini / Antigravity column to the shared role table: Lead = session model; Implementer = Neon (medium/high); Housekeeper = Hydrogen (medium/high); Advisor = Neon (highest effort: `extra` / `xhigh` / `max`). |
| 2026-12-01 | Each project its own order | No global priority order between PodUtils repositories. Each repository follows its own `TODO/PROGRESS.md` work order; sibling asks enter that work order as normal entries. |
| 2026-12-01 | Dispatch probe | Probe workflow dispatch rights with a `dry_run=true` dispatch of `issue-sync.yml` before the first dispatch. Dispatch directly if it passes; use `[gh action] requested` only if it fails. |
| 2026-12-01 | Record archive | Keep all done entries in area files until `pod-todo` ships `todo archive` (`PodUtils/podcrates@T-1696`). Never delete done entries by hand. |

## Calls made without a ruling

Each call stays in force until the owner rules otherwise.

| Date | Call | What |
| --- | --- | --- |
| 2026-12-01 | C1 | Repository skeleton initialized with M0-M3 milestones built on `PodUtils/podcrates` terminal, session, E2E and relay crates. |

## Superseded

| Date | Area | Ruling | Superseded by |
| --- | --- | --- | --- |
| 2026-11-18 | Global project order | Fixed priority order across PodUtils repositories. | Each project its own order (2026-12-01). |
| 2026-11-24 | Delegation | Ad-hoc two-tier delegation. | Hosted sessions and worker roles (2026-11-25) and Gemini / Antigravity Cloud worker roles (2026-11-27). |
