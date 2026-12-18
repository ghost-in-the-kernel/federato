<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 3 of the site's own links redirect before they arrive

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://www.federato.ai/privacy: 301 to /privacy-policy
- https://www.federato.ai/product-tour: 301 to /demo
- https://www.federato.ai/articles/grow-the-right-business-how-to-mitigate-adverse-risk-selection: 301 to /articles/mitigate-adverse-risk-selection

## Items expected open

- `SITE-03-76032867` /product-tour: redirects (301) to https://www.federato.ai/demo (since 2026-12-18)
- `SITE-03-9eb38dd8` /articles/grow-the-right-business-how-to-mitigate-adverse-risk-selection: redirects (301) to https://www.federato.ai/articles/mitigate-adverse-risk-selection (since 2026-12-18)
- `SITE-03-e2ad8d46` /privacy: redirects (301) to https://www.federato.ai/privacy-policy (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
