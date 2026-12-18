<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-07: At least 39 links and buttons on 46 pages have nothing for a screen reader to say

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 (Name, Role, Value), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix:** Give each one words: visible text, an aria-label, or an alt on the image inside it (an icon link to a cart: aria-label="Cart").

**Where:**

- https://www.federato.ai/blog: `<a href="/articles/insurance-product-configuration-tools">`, on 14 pages: /blog, /articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems, /articles/agentic-ai-insurance-use-cases and 11 more
- https://www.federato.ai/blog: `<a href="/articles/sapiens-competitors">`, on 13 pages: /blog, /articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems, /articles/agentic-ai-insurance-use-cases and 10 more
- https://www.federato.ai/articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems: `<a href="/articles/majesco-competitors">`, on 13 pages: /articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems, /articles/agentic-ai-insurance-use-cases, /articles/build-reinsurer-confidence-ai-native and 10 more
- https://www.federato.ai/contact: `<a href="/">`, on 10 pages: /contact, /demo, /guide/2026-state-of-p-c-insurance-technology-what-it-costs-the-p-l and 7 more
- https://www.federato.ai/london-market: `<a href="/articles/76-of-london-market-firms-expect-core-sy…`, on 9 pages: /london-market, /about, /resources/media and 6 more
- https://www.federato.ai/about: `<a href="/articles/federato-in-2026-insurtech-50">`, on 8 pages: /about, /resources/media, /articles/carrier-management-agentic-ai-control-tower-launch and 5 more
- https://www.federato.ai/about: `<a href="/articles/federato-named-to-the-insurtech100-for-t…`, on 7 pages: /about, /resources/media, /articles/carrier-management-agentic-ai-control-tower-launch and 4 more
- https://www.federato.ai/resources/case-studies: `<a href="/articles/propeller-streamlines-surety-bonding-wit…`, on 5 pages: /resources/case-studies, /articles/how-qbe-na-is-digitally-transforming-underwriting-with-federato, /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato and 2 more
- https://www.federato.ai/resources/case-studies: `<a href="/articles/redline-deploys-federato-to-secure-cover…`, on 5 pages: /resources/case-studies, /articles/how-qbe-na-is-digitally-transforming-underwriting-with-federato, /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato and 2 more
- https://www.federato.ai/resources/case-studies: `<a href="/articles/video-how-redline-runs-on-federato-to-br…`, on 4 pages: /resources/case-studies, /articles/how-qbe-na-is-digitally-transforming-underwriting-with-federato, /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato and 1 more
- https://www.federato.ai/blog: `<a href="/articles/introducing-federato-claims">`, on 3 pages: /blog, /platform/claims, /articles/goldman-sachs-100m-series-d
- https://www.federato.ai/platform/policy-administration: `<a href="/resources/state-of-pc-insurance-technology">`, on 3 pages: /platform/policy-administration, /platform/control-tower, /platform/partner-portals
- https://www.federato.ai/blog: `<a href="/articles/why-most-insurers-are-spending-more-on-a…`, on 2 pages: /blog, /platform/product-studio
- https://www.federato.ai/platform/policy-administration: `<a href="/articles/shadow-ai-pc-insurance-employee-usage">`, on 2 pages: /platform/policy-administration, /platform/partner-portals
- https://www.federato.ai/platform/policy-administration: `<a href="/articles/why-ai-wont-ruin-insurers-secret-sauce-a…`, on 2 pages: /platform/policy-administration, /platform/product-studio
- https://www.federato.ai/resources/case-studies: `<a href="/articles/video-how-velocity-reinvented-submission…`, on 2 pages: /resources/case-studies, /articles/video-how-redline-runs-on-federato-to-bring-new-technology-and-capacity-to-latin-america-with-lloyds
- https://www.federato.ai/resources/media: `<a href="/articles/federato-releases-2026-state-of-p-c-insu…`, on 2 pages: /resources/media, /articles/federato-named-to-the-insurtech100-for-the-fourth-time
- https://www.federato.ai/london-market: `<a href="/guide/london-market-platform-brief">`
- https://www.federato.ai/london-market: `<a href="/resources/london-market-execution-gap-report">`
- https://www.federato.ai/events: `<a href="/webinars/frankensteins-monster">`
- https://www.federato.ai/events: `<a href="/london-markets-conference">`
- https://www.federato.ai/events: `<a href="/connected-claims-usa-2026">`
- https://www.federato.ai/events: `<a href="/webinars/transforming-insurance-ai-native-future">`
- https://www.federato.ai/events: `<a href="/dwic">`
- https://www.federato.ai/blog: `<a href="/articles/why-insurance-ai-hasnt-transformed-the-w…`
- https://www.federato.ai/platform/billing-payments: `<a href="/guide/billing-payments">`
- https://www.federato.ai/platform/billing-payments: `<a href="/articles/why-insurance-billing-reconciliation-bre…`
- https://www.federato.ai/platform/billing-payments: `<a href="/articles/billing-payments">`
- https://www.federato.ai/platform/claims: `<a href="/guide/federato-claims-solution-brief">`
- https://www.federato.ai/platform/claims: `<a href="/articles/what-your-claims-system-misses-while-cla…`
- https://www.federato.ai/platform/product-studio: `<a href="/articles/product-studio">`
- https://www.federato.ai/platform/control-tower: `<a href="/articles/introducing-control-tower">`
- https://www.federato.ai/platform/control-tower: `<a href="/articles/carriers-underwriting-portfolio-visibili…`
- https://www.federato.ai/platform/partner-portals: `<a href="/articles/the-agentic-ai-foundation">`
- https://www.federato.ai/resources/case-studies: `<a href="/articles/how-hdvi-moves-faster-with-federato">`
- https://www.federato.ai/resources/media: `<a href="/articles/federato-named-to-the-worlds-top-fintech…`
- https://www.federato.ai/articles/goldman-sachs-100m-series-d: `<a href="/articles/federato-verisk-bringing-market-standard…`
- https://www.federato.ai/articles/goldman-sachs-100m-series-d: `<a href="/articles/keep-pedaling-the-culture-behind-federat…`
- https://www.federato.ai/articles/sapiens-competitors: `<a href="/articles/sapiens-vs-guidewire">`

## Items expected open

- `SITE-07-0544acb1` `<a href="/articles/shadow-ai-pc-insurance-employee-usage">`: has nothing for a screen reader to say (on 2 pages) (since 2026-12-18)
- `SITE-07-1425d1ba` `<a href="/articles/federato-verisk-bringing-market-standard…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-1dec0e7f` `<a href="/articles/federato-releases-2026-state-of-p-c-insu…`: has nothing for a screen reader to say (on 2 pages) (since 2026-12-18)
- `SITE-07-2d62429a` `<a href="/articles/sapiens-vs-guidewire">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-2d6838f1` `<a href="/articles/76-of-london-market-firms-expect-core-sy…`: has nothing for a screen reader to say (on 9 pages) (since 2026-12-18)
- `SITE-07-336cbc63` `<a href="/articles/majesco-competitors">`: has nothing for a screen reader to say (on 13 pages) (since 2026-12-18)
- `SITE-07-3696f054` `<a href="/guide/billing-payments">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-3741e99b` `<a href="/guide/london-market-platform-brief">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-3abf07f9` `<a href="/articles/federato-in-2026-insurtech-50">`: has nothing for a screen reader to say (on 8 pages) (since 2026-12-18)
- `SITE-07-417f5179` `<a href="/connected-claims-usa-2026">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-54d5edd6` `<a href="/resources/london-market-execution-gap-report">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-5a325243` `<a href="/dwic">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-5cba1a01` `<a href="/articles/insurance-product-configuration-tools">`: has nothing for a screen reader to say (on 14 pages) (since 2026-12-18)
- `SITE-07-5d9ca6cf` `<a href="/guide/federato-claims-solution-brief">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-67237b65` `<a href="/articles/sapiens-competitors">`: has nothing for a screen reader to say (on 13 pages) (since 2026-12-18)
- `SITE-07-6760bd75` `<a href="/articles/federato-named-to-the-worlds-top-fintech…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-6b601087` `<a href="/articles/why-insurance-ai-hasnt-transformed-the-w…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-6fa0f494` `<a href="/">`: has nothing for a screen reader to say (on 10 pages) (since 2026-12-18)
- `SITE-07-74346181` `<a href="/articles/carriers-underwriting-portfolio-visibili…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-7bbd182d` `<a href="/articles/billing-payments">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-7f34cee7` `<a href="/articles/why-insurance-billing-reconciliation-bre…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-86e6ee36` `<a href="/articles/federato-named-to-the-insurtech100-for-t…`: has nothing for a screen reader to say (on 7 pages) (since 2026-12-18)
- `SITE-07-92f702e4` `<a href="/resources/state-of-pc-insurance-technology">`: has nothing for a screen reader to say (on 3 pages) (since 2026-12-18)
- `SITE-07-93f98ce1` `<a href="/articles/video-how-velocity-reinvented-submission…`: has nothing for a screen reader to say (on 2 pages) (since 2026-12-18)
- `SITE-07-9543187b` `<a href="/webinars/frankensteins-monster">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-955be789` `<a href="/webinars/transforming-insurance-ai-native-future">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-a539209a` `<a href="/articles/redline-deploys-federato-to-secure-cover…`: has nothing for a screen reader to say (on 5 pages) (since 2026-12-18)
- `SITE-07-a8e3a9df` `<a href="/articles/how-hdvi-moves-faster-with-federato">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-d4d5f0da` `<a href="/articles/keep-pedaling-the-culture-behind-federat…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-d58bb0e3` `<a href="/london-markets-conference">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-d62b5cb8` `<a href="/articles/propeller-streamlines-surety-bonding-wit…`: has nothing for a screen reader to say (on 5 pages) (since 2026-12-18)
- `SITE-07-da5080c3` `<a href="/articles/introducing-control-tower">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-ddbba093` `<a href="/articles/video-how-redline-runs-on-federato-to-br…`: has nothing for a screen reader to say (on 4 pages) (since 2026-12-18)
- `SITE-07-df23e88a` `<a href="/articles/product-studio">`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-e577ffb2` `<a href="/articles/introducing-federato-claims">`: has nothing for a screen reader to say (on 3 pages) (since 2026-12-18)
- `SITE-07-ec9f13e1` `<a href="/articles/what-your-claims-system-misses-while-cla…`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-f78e0959` `<a href="/articles/why-most-insurers-are-spending-more-on-a…`: has nothing for a screen reader to say (on 2 pages) (since 2026-12-18)
- `SITE-07-f901a72f` `<a href="/articles/why-ai-wont-ruin-insurers-secret-sauce-a…`: has nothing for a screen reader to say (on 2 pages) (since 2026-12-18)
- `SITE-07-f9b7576b` `<a href="/articles/the-agentic-ai-foundation">`: has nothing for a screen reader to say (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
