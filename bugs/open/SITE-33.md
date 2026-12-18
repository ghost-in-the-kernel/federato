<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-33: 2 links to other sites lead nowhere: the pages are gone

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix:** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

**Where:**

- https://research.federato.ai/federato/panelsurvey?origin=website: answered 404; linked from /research
- http://www.frederickmutual/: its name did not resolve, twice, at least 10 seconds apart: the site is gone; linked from /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato

## Items expected open

- `SITE-33-3f9189ee` http://www.frederickmutual/: gave no answer (linked from /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato) (since 2026-12-18)
- `SITE-33-d9509cdd` https://research.federato.ai/federato/panelsurvey?origin=website: answers 404 (linked from /research) (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
