# ADR-009: A project is a Git repo at any depth

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-10-08 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

The first release treated each top-level folder under the root as a project. A
folder that only groups repos (`clients/acme-api`, `clients/acme-web`) then
showed up as one project with the combined numbers of everything inside it.

## Decision

`survey.find_projects` returns every Git repo under the root at any depth, as a
path relative to the root:

- a top-level folder that is a repo is one project;
- otherwise it is a container and is walked (with the same `prune()` rules as the
  line count); every repo found inside becomes its own project, named
  `group/sub/repo`;
- once a repo is found its subtree is not searched further: nested repos and
  submodules count toward the parent;
- `.git` as a file (worktrees, submodules) counts as a repo;
- a top-level folder with no repo inside it is still listed as a project, so
  loose non-Git work stays visible;
- dot-folders at the top level and repos-atlas's own folder are skipped.

`review.evidence` accepts these nested names but rejects absolute paths, `..`,
`.`, empty segments and backslashes, and checks that the resolved path stays
inside the surveyed root.

## Consequences

Positive:
- Grouping folders no longer inflate one tile; each repo is measured on its own.
- Name-based logic elsewhere (Let go's "older variant of a sibling") can compare
  repos that share a parent folder.

Negative:
- Repos nested inside another repo are invisible as projects (documented in README Limits).
- On Windows, `os.path.relpath` produces `group\a`, not `group/a`. The CI job
  "Python 3.14 on windows-latest" fails on `main` at d29c6bc in
  `test_containers_searched_repos_not` for exactly this reason (CI run 37820401154).
  From reading the code (not run on Windows): `review.evidence` rejects names
  containing a backslash, so nested projects surveyed on Windows could not be
  reviewed, and `atlas.let_go` splits sibling names on `/`. See A-004.

## Alternatives considered

- Top-level folders only (the original behaviour in a4a1dec): replaced by 163d64a
  because grouping folders became one project.
- Honouring `.gitignore` or a configured project list: not discussed for discovery;
  ADR-003 rejects `.gitignore` for the line count.

## Evidence

- `survey.py` `find_projects`, `is_repo`, docstring
- `review.py` `evidence` (name and root-containment checks)
- `test_repos_atlas.py` `TestFindProjects`; `test_public_release.py` `test_evidence_cannot_escape_root`
- `README.md` (Map your projects; Limits)
- Commit 163d64a ("Survey every git repo at any depth, so folders that group repos list each one as its own project.")
- GitHub Actions CI run 37820401154 on d29c6bc (Windows job failure)
