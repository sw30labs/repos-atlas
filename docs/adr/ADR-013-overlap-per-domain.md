# ADR-013: Overlap is asked one group at a time

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

The overlap question ("which projects do the same work?") over fifty projects is,
per the code comment, 1,225 pairs, and a model asked that in one prompt tries to
consider them all.

## Decision

- The synthesis pass groups read briefs by the same `domains.json` grouping the
  page uses (unlisted projects fall in "Meta & Tooling") and asks one call per
  group with at least three read briefs, smallest group first.
- The prompt limits the answer to at most three clusters, allows zero, and lists
  "keep-separate" as a legitimate call.
- Members the model invents, or that belong to another group, are dropped in
  `review.py`; `atlas.py` filters members against the current survey again
  before rendering, and drops clusters left with fewer than two members.
- At most one note per group is kept.

## Consequences

Positive:
- Smaller prompts, one cache entry per group, and a name on the page is always a real directory.

Negative:
- Duplicates that sit in different groups are never compared.
- Without a `domains.json` every project is in one group, so the pass degenerates
  to the single large prompt this decision was meant to avoid (A-007).

## Alternatives considered

- One call over all projects: rejected in the code comment for prompt size and
  answer quality.
- Embeddings or similarity search: rejected in ADR-004 ("a reasoning question").

## Evidence

- `review.py` `SYNTH_SYSTEM`, synthesis block in `main` (comment on 1,225 pairs)
- `atlas.py` `build_rest` (re-filtering clusters against the survey)
- `atlas.py` `load_domains`, `DOMAIN_OF`
- Commit a4a1dec
