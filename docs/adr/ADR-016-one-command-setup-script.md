# ADR-016: A POSIX setup_and_run.sh that tests before it scans

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-26 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

Running the tool takes two or three commands in order (survey, optional review,
render, open). A first-time user also needs to know whether their Python and Git
are good enough.

## Decision

`setup_and_run.sh` (bash, `set -euo pipefail`) checks for Python 3.10+ (or
`PYTHON_BIN`) and Git, runs the unit tests by default, then surveys, optionally
runs `review.py` (`--review`, or anything after `--`), renders and opens the
page with `open`/`xdg-open`/`start`. `--demo` renders only the fictional page
and refuses `--root` and `--review`. Unknown options exit 2 before any scan.
The script only orchestrates; the Python scripts stay the interface.

## Consequences

Positive:
- One command from clone to page; broken environments fail before reading any repos.

Negative:
- POSIX only. Windows users run the Python scripts directly (README); the script
  tests skip when `bash` is not on PATH.
- Running the full unit suite on every invocation adds time (`--no-tests` skips it).
- The `--review` step prints "Reading projects with the local model" even when
  `.env` points at OpenAI; `review.py` itself prints the `CLOUD:` line.

## Alternatives considered

Not recorded.

## Evidence

- `setup_and_run.sh`
- `test_public_release.py` `TestSetupScript`
- `README.md` (Try the demo; Map your projects)
- Commit b529565
