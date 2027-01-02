# Changelog

## v0.3.6 — 2027-01-02

- Security (CodeQL): log-injection fixed — exception text in `session.py` warnings goes through
  `logfmt.clean()` (newlines/control chars escaped, length capped), same pattern as `http_common`.
  The remaining code-scanning alerts were false positives, suppressed in place: `py/path-injection`
  (all paths built from `normalize_info_hash()`-validated hashes via `cache_path()`), `py/full-ssrf`
  (`fetch.py` guarded by `checked_url()` + `PublicResolver`).

## v0.3.5 — 2026-12-30

- Dependency updates (merged in PR #28).
