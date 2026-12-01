# Security

## Report a vulnerability

Do not open a public issue for a vulnerability. Use the private report of
GitHub: open <https://github.com/PodUtils/podshell/security/advisories/new>
and write these items:

* the component and its version (or the commit);
* the steps that show the fault;
* what an attacker can do, and what the attacker must have first.

The maintainer replies in the report. A fix comes in a new release, and the
report becomes a public advisory after the release. The maintainer tells
each sibling project that uses the affected component.

## Supported versions

Only the latest release and `main` get fixes.

## Dependencies

* Once the Rust workspace exists (T-001), a workflow runs `cargo deny` on
  each push and each day: advisories, licenses, bans and sources.
* An advisory stops CI. Update the crate, or replace it. If no fixed
  version exists and no code uses the affected part, record the advisory
  in the workspace deny configuration with the reason and the date it was
  read.
