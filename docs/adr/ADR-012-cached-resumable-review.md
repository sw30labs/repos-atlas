# ADR-012: Model readings are cached by evidence fingerprint and saved after every batch

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

A full review is long (ADR-005 measured ~27-80 s per project on a local reasoning
model; ADR-007 mentions an hour for 170 projects). Runs get interrupted, budgets
run out, and most projects have not changed since the last run.

## Decision

- Each brief stores a `fingerprint`: the first 16 hex characters of SHA-256 over
  `BRIEF_SCHEMA` + the project's last commit time + commit count + the exact
  evidence text sent. A project is re-read only when that changes or `--refresh`
  is given.
- `BRIEF_SCHEMA` is bumped when the brief prompt asks for new fields (it is "2"
  since d29c6bc added next step, distance and blocker), so old briefs re-read.
- Evidence shorter than 220 characters is not sent; the brief is stored as
  `skipped: "too little on disk to read"`.
- `review.json` is rewritten after every batch, after every overlap group and
  after every goal-fit chunk, so an interrupted run loses at most one call.
- Goal fit is cached per brief fingerprint under a hash of `goals.md` (ADR-006);
  the Focus call is cached on a hash of its whole prompt.

## Consequences

Positive:
- Runs are resumable and cheap when little changed; `--limit` and `--budget` can
  chip away at a large inventory over several runs.

Negative:
- Overlap synthesis is not fingerprinted. From reading `review.py`: once a domain
  has clusters or is recorded in `empty`, it is skipped on later runs, and neither
  `--refresh` nor `--synthesis-only` clears that, so overlap results can go stale
  while briefs refresh (A-008).
- A comment in the brief loop says the HTTP timeout is shrunk to the remaining
  budget, but `deadline` stays `None` and the full `--timeout` is used, which
  matches README and ADR-005 point 2 rather than the comment (A-009).

## Alternatives considered

Not recorded beyond ADR-005 (no concurrency, `--batch` default 1).

## Evidence

- `review.py` `fingerprint`, `BRIEF_SCHEMA`, `main` (queue, skip threshold, save after each batch, synthesis loop), `fit_pass`, `focus_pass`
- `test_repos_atlas.py` `TestFingerprint`, `test_new_schema_invalidates_old_briefs`
- `docs/adr/ADR-004-reading-is-not-measuring.md` (Consequences), `ADR-005`, `ADR-006`
- Commits a4a1dec, d29c6bc
