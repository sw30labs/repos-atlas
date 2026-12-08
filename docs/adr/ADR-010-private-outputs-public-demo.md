# ADR-010: Generated outputs stay private; the public face is a fictional demo

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

The tool is published as a public Apache-2.0 repository, but everything it
produces about a real machine (project names, local paths, authors, README
excerpts, commit subjects, remote URLs) is private. Screenshots, issues and
examples still need something to show.

## Decision

- `survey.json`, `review.json`, `index.html`, `demo.html`, `domains.json`,
  `goals.md` and `.env` are git-ignored at the repo root; only `*.example`
  templates are tracked.
- Remote URLs are reduced to scheme, host, port and path before they are saved
  (`survey.redact_origin`): userinfo, query strings and fragments are dropped.
- `atlas.py --demo` renders `examples/survey.demo.json` (12 fictional projects,
  root `/example/projects`) with `domains.example.json`, never loads
  `review.json`, and pins "now" to the fixture's `generated` time.
- README, CONTRIBUTING, SECURITY and the issue/PR templates all tell people to
  use the demo or fictional data and not to attach real inventories.
- Generated files are explicitly described as **not anonymised**.

## Consequences

Positive:
- A public example exists that cannot leak the author's inventory; CI renders it on every push.
- The demo page is stable over time because recency is computed against the fixture date.

Negative:
- Privacy depends on the user not committing or sharing the ignored files; the
  tool does not scrub README text, filenames or commit messages (SECURITY.md says so).
- Grouping (`DOMAINS`) is loaded at import time from `domains.json`; `--demo`
  swaps globals at run time, so the demo path and the real path differ in how
  module state is set.

## Alternatives considered

Not recorded. An anonymiser for real surveys is implicitly rejected by SECURITY.md
("this is not a general secret scrubber").

## Evidence

- `.gitignore`; `.env.example`, `domains.example.json`, `goals.example.md`
- `survey.py` `redact_origin`; `atlas.py` `main` (`--demo`), `load(include_review=False)`
- `examples/survey.demo.json` (read by structure: 12 records, fictional names)
- `SECURITY.md`, `CONTRIBUTING.md`, `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/pull_request_template.md`
- `test_public_release.py` `TestPrivacy`, `test_demo_ignores_private_review_and_has_matching_table_columns`
- `LICENSE` (Apache-2.0); commit a4a1dec
