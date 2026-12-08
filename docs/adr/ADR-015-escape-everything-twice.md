# ADR-015: Repository text is untrusted in the page: escape for the tooltip and again for the attribute

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

The page embeds text the tool does not control: directory names, README blurbs,
commit subjects, branch names and model output. Tooltips are built as HTML and
stored in `data-tip` attributes, then assigned to `innerHTML` by the inline JS.

## Decision

- Every interpolated value goes through `atlas.esc` (`html.escape`).
- Tooltip HTML is assembled from escaped parts and then escaped once more as a
  whole for the attribute ("One escape for the tooltip HTML and another for its
  data attribute"), so after the browser decodes the attribute the text is still text.
- No external assets or requests are added to the page (ADR-001), so there is no
  CDN script to trust.

## Consequences

Positive:
- A hostile repo name or README cannot inject markup; a regression test feeds
  `<img src=x onerror=...>` through name, blurb and language and parses the result.

Negative:
- Every new tooltip must remember the double escape; there is no templating layer that enforces it.

## Alternatives considered

Not recorded. Building tooltips with `textContent` in JS instead of `innerHTML` is not used.

## Evidence

- `atlas.py` `esc`, `build` (tile tooltip comment), `focus_html`, `build_rest`; inline `JS` (`showTip`)
- `test_public_release.py` `test_tooltip_text_stays_text_after_attribute_decoding`; `test_repos_atlas.py` `test_panels_render_and_ignore_invented_picks`
- `SECURITY.md` ("Repository and model text are untrusted")
- Commit a4a1dec
