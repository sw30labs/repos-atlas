# Architecture Decision Records

ADR-001 to ADR-007 were written by the author with the code. ADR-008 to ADR-018
are retrospective records added on 2026-12-08 from a full read of `main` at
d29c6bc (every tracked file, the demo fixture by structure, and all four
commits). They describe decisions the code and history show; where the reason is
inferred, the record says so and the inference is listed in
[../assumptions.md](../assumptions.md).

| ADR | Title | Status |
|---|---|---|
| [ADR-001](ADR-001-one-static-file.md) | One static HTML file, no server | Accepted |
| [ADR-002](ADR-002-survey-does-not-mutate.md) | The survey must not mutate the repos it reads | Accepted |
| [ADR-003](ADR-003-prune-environments-by-marker.md) | Prune environments by marker file, not by name | Accepted |
| [ADR-004](ADR-004-reading-is-not-measuring.md) | A model may read the code; it may never be quoted as measurement | Accepted; "Local only" superseded by ADR-007 |
| [ADR-005](ADR-005-local-reasoning-server-contract.md) | What a local reasoning server actually does | Accepted |
| [ADR-006](ADR-006-focus-is-arithmetic.md) | Where to focus is arithmetic over readings, not a model's ranking | Accepted |
| [ADR-007](ADR-007-openai-endpoint.md) | OpenAI as the one remote endpoint | Accepted |
| [ADR-008](ADR-008-standard-library-only.md) | Three standard-library scripts, no packaging | Accepted (retrospective) |
| [ADR-009](ADR-009-project-discovery-any-depth.md) | A project is a Git repo at any depth | Accepted (retrospective) |
| [ADR-010](ADR-010-private-outputs-public-demo.md) | Generated outputs stay private; the public face is a fictional demo | Accepted (retrospective) |
| [ADR-011](ADR-011-loopback-literal-transport.md) | Model transport: literal loopback, no proxies, no redirects | Accepted (retrospective) |
| [ADR-012](ADR-012-cached-resumable-review.md) | Model readings are cached by evidence fingerprint and saved after every batch | Accepted (retrospective) |
| [ADR-013](ADR-013-overlap-per-domain.md) | Overlap is asked one group at a time | Accepted (retrospective) |
| [ADR-014](ADR-014-bounded-evidence.md) | The model sees a bounded, fixed-shape evidence packet | Accepted (retrospective) |
| [ADR-015](ADR-015-escape-everything-twice.md) | Repository text is untrusted in the page: escape twice | Accepted (retrospective) |
| [ADR-016](ADR-016-one-command-setup-script.md) | A POSIX setup_and_run.sh that tests before it scans | Accepted (retrospective) |
| [ADR-017](ADR-017-ci-matrix-and-secret-scan.md) | CI on three OSes with pinned actions and a verified Gitleaks scan | Accepted (retrospective) |
| [ADR-018](ADR-018-measured-attention-flags.md) | Attention flags are fixed, measured rules | Accepted (retrospective) |

New records keep this repository's format (`ADR-NNN-slug.md`, header bullets),
with **Alternatives considered** and **Evidence** sections added.
