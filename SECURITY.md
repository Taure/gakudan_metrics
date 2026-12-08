# Security

## Reporting a vulnerability

Open a private security advisory on GitHub or email the maintainer.

## Dependency audit ignores

`gakudan_metrics` runs `rebar3 audit` against the GitHub Advisory Database on
every CI run. No advisories are skipped: cowboy 2.22.0 with cowlib 2.23.0 and
ranch 2.5.0 clears every advisory known for the locked versions.

## Patched advisories

Fixed by bumping `cowboy` from 2.15.0 to 2.22.0 (cowlib 2.16.1 to 2.23.0):

- GHSA-w4f7-4cxr-rv3c (CVE-2026-43966): HTTP request/response splitting.
  Fixed in cowboy 2.16.0.
- GHSA-g2wm-735q-3f56 (CVE-2026-43969): cowlib cookie request-header
  injection in `cow_cookie:cookie/1`. Affected cowlib <= 2.16.1; the
  `audit-ignores` entry for it is removed.

Fixed by bumping `cowboy` from 2.13.0 to 2.15.0:

- GHSA-jfc2-q6qh-g5x8 (CVE-2026-8466): Unbounded buffer accumulation
  in multipart header parsing. Fixed in cowboy 2.15.0.
