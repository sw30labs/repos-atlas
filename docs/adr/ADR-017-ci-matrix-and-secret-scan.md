# ADR-017: CI on three OSes with pinned actions and a verified Gitleaks scan

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

The tool is public, promises to run on Linux, macOS and Windows, and handles API
keys in a git-ignored `.env`.

## Decision

- `.github/workflows/ci.yml` runs on every push, PR and manual dispatch with
  `contents: read`: unit tests, `atlas.py --demo`, and `--help` for all three
  scripts, on Ubuntu (Python 3.10 and 3.14), macOS (3.14) and Windows (3.14),
  `fail-fast: false`.
- Third-party actions are pinned by commit SHA with a version comment.
- `.github/workflows/secrets.yml` downloads Gitleaks v8.30.1, verifies its
  SHA-256 before extracting, and scans all fetched history with `--redact`.
- Dependabot proposes GitHub Actions updates monthly.

## Consequences

Positive:
- Secrets committed by mistake are caught on push without printing them.
- Pinned SHAs plus a checksummed binary limit supply-chain drift.

Negative:
- The Windows job currently fails on `main` (see ADR-009); because `main` has no
  branch protection, the failure does not block merges, and it makes PRs report
  an UNSTABLE merge state.
- Dependabot PRs #2 and #3 (checkout 7.0.1, setup-python 7.1.0) are open and
  unmerged as of 2026-12-08; whether the pins are deliberately held is unknown (A-012).

## Alternatives considered

Not recorded.

## Evidence

- `.github/workflows/ci.yml`, `.github/workflows/secrets.yml`, `.github/dependabot.yml`
- GitHub check runs on d29c6bc (gitleaks success; Windows job failure)
- GitHub PRs #2 and #3 (open)
- Commit a4a1dec
