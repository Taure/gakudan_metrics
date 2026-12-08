# Security

## Reporting a vulnerability

Open a private security advisory on GitHub or email the maintainer.

## Dependency audit ignores

`gakudan_metrics` runs `rebar3 audit` against the GitHub Advisory Database on
every CI run. No advisories are skipped. That database does not carry every
EEF record for cowboy and cowlib, so bumps of either are also checked against
OSV.

## Patched advisories

Fixed by bumping `cowboy` from 2.15.0 to 2.22.0 (cowlib 2.16.1 to 2.23.0):

- CVE-2026-43966 / GHSA-w4f7-4cxr-rv3c: HTTP request/response splitting
  (cowboy < 2.16.0, cowlib < 2.22.0).
- CVE-2026-43969 / GHSA-g2wm-735q-3f56: cookie request-header injection in
  `cow_cookie:cookie/1` (cowlib < 2.21.0). The `audit-ignores` entry for it is
  removed.
- CVE-2026-113431: unbounded decoded HTTP/2 header-list size (cowlib < 2.22.0).
  Reachable here: the standalone listener speaks h2c.
- CVE-2026-59248: unbounded HPACK prefixed-integer decoding (cowlib < 2.19.0).
- CVE-2026-65624: HTTP/1.1 `max_headers` bypass via duplicate header names
  (cowboy < 2.18.0).
- CVE-2026-43971: link header directive smuggling in `cow_link:link/1`
  (cowlib < 2.20.0).

Fixed by bumping `cowboy` from 2.13.0 to 2.15.0:

- GHSA-jfc2-q6qh-g5x8 (CVE-2026-8466): Unbounded buffer accumulation
  in multipart header parsing. Fixed in cowboy 2.15.0.
