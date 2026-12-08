# ADR-011: Model transport: literal loopback, no proxies, no redirects

- **Status:** Accepted (retrospective, inferred 2026-12-08)
- **Date:** 2026-09-25 (date of the evidencing commit; the decision itself is not separately dated)
- **Deciders:** Nicolas Cravino (inferred from commit authorship; see A-001)
- **Recorded by:** ADR Steward, retrospective pass over `main` at d29c6bc

---

## Context

ADR-004 promised that reading private repos with a model would not become
uploading them. A URL check alone does not keep that promise: an environment
proxy, a redirect, or a hostname that resolves somewhere else would each move the
evidence off the machine without the URL looking remote.

## Decision

- `review.local_url` accepts only `http`/`https` URLs whose host is a literal
  loopback IP address (`localhost` is normalised to `127.0.0.1`), with no
  userinfo, query or fragment. `0.0.0.0`, `127.1`, LAN addresses and hostnames
  such as `localhost.example.com` are refused before any I/O.
- Every request goes through an opener built with `ProxyHandler({})` (system
  and environment proxies ignored) and a `NoRedirect` handler that raises on any
  redirect.
- The endpoint is validated once in `main` and again in `_post`/`_get`.
- ADR-007 later added exactly one remote host on top of this, through the same
  `endpoint_url` chokepoint, with the API key attached only for that host.

## Consequences

Positive:
- A mistyped or hostile base URL fails closed; tests assert no request is opened.
- A local server never receives the OpenAI key.

Negative:
- Servers on another machine on the LAN (for example a GPU box) cannot be used
  without code changes.
- Hostname aliases for loopback other than `localhost` are refused.

## Alternatives considered

Not recorded. Resolving hostnames and checking the resolved address is not used;
why literal addresses were preferred is inferred (A-005).

## Evidence

- `review.py` `local_url`, `cloud_host`, `endpoint_url`, `auth_headers`, `NoRedirect`, `local_open`, `_post`, `_get`, `main`
- `test_public_release.py` `TestLocalTransport` (loopback, rejected endpoints, proxies, redirects, key routing)
- `SECURITY.md` (Data handling); `docs/adr/ADR-007-openai-endpoint.md`
- Commits a4a1dec (loopback, proxies, redirects), d29c6bc (OpenAI host and key routing)
