# ADR-018: Attention flags are fixed, measured rules

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

"Quietly unfinished" is the measured counterpart of the model's reading: things a
machine can notice without judging the code.

## Decision

`atlas.prepare` raises four flags per project, each with a severity:

- **warning**: uncommitted changes (`git status --porcelain` line count);
- **serious**: a Git repo with no `origin` remote, or a non-Git folder with more than 500 lines;
- **critical**: no commits for more than 90 days.

The section lists up to 22, sorted by severity then by lines of code behind each,
and the rest stay visible in the table. The thresholds are constants in code, not
configuration. Let go (ADR-006) reuses the same measurements with its own weights
and a name pattern that treats ambiguous words (`old`, `copy`, `tmp`, ...) as
verdicts only when they are a suffix.

## Consequences

Positive:
- Flags are reproducible from `survey.json` alone and do not need a model.

Negative:
- The thresholds have no recorded rationale (A-011); "no remote" is not proof of
  a missing backup, and a remote is not proof of one (README Limits).

## Alternatives considered

Not recorded.

## Evidence

- `atlas.py` `prepare`, `build_rest` ("Quietly unfinished"), `LETGO_NAME`, `let_go`
- `README.md` (What it measures; Limits)
- `test_repos_atlas.py` `TestLetGo`; `test_public_release.py` `test_temp_git_repo_to_html_without_index_changes`
- Commits a4a1dec, d29c6bc
