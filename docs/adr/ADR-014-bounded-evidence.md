# ADR-014: The model sees a bounded, fixed-shape evidence packet

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

Projects range from a README to tens of thousands of lines. Sending source would
cost in proportion to size and, with ADR-007, would send code off the machine.

## Decision

`review.evidence` builds the same packet for every project, capped "so a huge
repo and a tiny one cost about the same":

- project name;
- the first 1,400 characters of the README (or "README: none");
- up to six languages by line count, and the survey's markers;
- the last five commit subjects (capped at 500 characters);
- a two-level file tree (at most 14 non-dot files per folder, 27 lines, 1,000 characters).

No source file contents are sent. The prompts ask for short JSON judgements and
say "describe what the code does, not what the README claims", even though code
is not in the packet.

## Consequences

Positive:
- Predictable cost per project; what leaves the machine is documented in README and SECURITY.md.

Negative:
- The model judges code it has not seen; one-liners and stage are readings of
  README, tree and commit subjects, which is why ADR-004 labels them "read".

## Alternatives considered

Not recorded. Sending source or summaries of source is not discussed.

## Evidence

- `review.py` `evidence`, `tree`, `BRIEF_SYSTEM`
- `README.md` ("It sends a bounded README excerpt, a short file tree, recent commit subjects, and summary metadata")
- `SECURITY.md`; `docs/adr/ADR-007-openai-endpoint.md` ("What is sent is unchanged")
- Commit a4a1dec
