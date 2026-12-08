# ADR-008: Three standard-library scripts, no packaging

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

ADR-001 lists "a packaged CLI, a `pyproject.toml`, an entry point" and "any
dependency beyond the standard library" as non-goals of the one-file page. The
same rule is applied to the whole tool, not only the renderer: the survey, the
renderer and the model client each run as a plain script.

## Decision

repos-atlas is three Python scripts (`survey.py`, `atlas.py`, `review.py`) that
import only the standard library, need Python 3.10+ and Git on PATH, and are run
from the checkout. There is no `pyproject.toml`, no `requirements.txt` and no
entry point. The HTTP client in `review.py` is `urllib.request`; JSON parsing,
hashing and HTML escaping use `json`, `hashlib` and `html`. Outputs are written
beside the scripts (`HERE`). CONTRIBUTING asks contributors to keep new runtime
dependencies out "unless there is a concrete reason the standard library cannot
do the job".

## Consequences

Positive:
- Clone and run; nothing to install, no virtualenv, nothing to go stale in a lock file.
- CI needs only `actions/setup-python` and `python -m unittest`.

Negative:
- No HTTP client niceties (retries, connection pooling, streaming); `review.py`
  carries its own retry loop and brace-scanning JSON extractor.
- Outputs land in the checkout, so the checkout itself holds private data
  (mitigated by `.gitignore`, see ADR-010).
- `review.py` imports `atlas` for its grouping, so the scripts are coupled by
  module import rather than by a package.

## Alternatives considered

Not recorded in the repository. The obvious alternatives (a packaged CLI with an
entry point, or using `requests`/an OpenAI SDK) are named only as non-goals in
ADR-001 and CONTRIBUTING; why they were rejected beyond "nothing to install" is
inferred (A-002).

## Evidence

- `docs/adr/ADR-001-one-static-file.md` (Non-goals)
- `CONTRIBUTING.md` ("three Python scripts using only the standard library")
- `README.md` (Requirements; "runtime dependencies: none" badge)
- `review.py` docstring ("Stdlib only"), imports; `survey.py`, `atlas.py` imports
- `setup_and_run.sh` (checks Python 3.10+ and Git only)
- Commit a4a1dec (initial public release)
