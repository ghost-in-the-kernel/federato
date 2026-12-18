# Automated site review: `www.federato.ai`

74 pages of `https://www.federato.ai`, read on 2026-12-18 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (2)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `https://research.federato.ai/federato/panelsurvey?origin=website` answered 404; linked from /research; broken (SITE-33)
- `http://www.frederickmutual/` its name did not resolve, twice, at least 10 seconds apart: the site is gone; linked from /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato; broken (SITE-33)

**2 major, 5 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 39 ran on this crawl; 2 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (12 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 281 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (5 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 277 addresses. 94 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/articles/*` 172 listed, 22 read, 63 linked but not read, 87 not seen; e.g. `/articles/3-key-insights-2025-state-of-underwriting-report`, `/articles/3-strategies-attract-next-generation-underwriters`, `/articles/3-ways-transforming-insurance-ai-native-future`, `/articles/4-ways-federato-works-with-mga-aggregators`, `/articles/5-ways-to-grow-your-margin-with-an-ai-native-platform`
- `/*` 22 listed, 15 read, 0 linked but not read, 7 not seen; e.g. `/iti-europe`, `/insurtech-ny`, `/target-markets-mid-year`, `/insurance-leadership-summit`, `/insurance-innovators-usa`
- `/library/post/*` 46 listed, 10 read, 36 linked but not read, 0 not seen
- `/library/subcategory/*` 13 listed, 3 read, 10 linked but not read, 0 not seen
- `/resources/*` 8 listed, 3 read, 5 linked but not read, 0 not seen
- `/library/category/*` 4 listed, 3 read, 1 linked but not read, 0 not seen
- `/platform/*` 6 listed, 6 read, 0 linked but not read, 0 not seen
- `/icp/*` 3 listed, 3 read, 0 linked but not read, 0 not seen
- `/webinars/*` 2 listed, 2 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 At least 39 links and buttons on 46 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details>
<summary>39 links and buttons listed</summary>

- `/blog` \`\<a href="/articles/insurance-product-configuration-tools"\>\`, on 14 pages: /blog, /articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems, /articles/agentic-ai-insurance-use-cases and 11 more
- `/blog` \`\<a href="/articles/sapiens-competitors"\>\`, on 13 pages: /blog, /articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems, /articles/agentic-ai-insurance-use-cases and 10 more
- `/articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems` \`\<a href="/articles/majesco-competitors"\>\`, on 13 pages: /articles/why-insurance-billing-reconciliation-breaks-down-on-legacy-systems, /articles/agentic-ai-insurance-use-cases, /articles/build-reinsurer-confidence-ai-native and 10 more
- `/contact` \`\<a href="/"\>\`, on 10 pages: /contact, /demo, /guide/2026-state-of-p-c-insurance-technology-what-it-costs-the-p-l and 7 more
- `/london-market` \`\<a href="/articles/76-of-london-market-firms-expect-core-sy…\`, on 9 pages: /london-market, /about, /resources/media and 6 more
- `/about` \`\<a href="/articles/federato-in-2026-insurtech-50"\>\`, on 8 pages: /about, /resources/media, /articles/carrier-management-agentic-ai-control-tower-launch and 5 more
- `/about` \`\<a href="/articles/federato-named-to-the-insurtech100-for-t…\`, on 7 pages: /about, /resources/media, /articles/carrier-management-agentic-ai-control-tower-launch and 4 more
- `/resources/case-studies` \`\<a href="/articles/propeller-streamlines-surety-bonding-wit…\`, on 5 pages: /resources/case-studies, /articles/how-qbe-na-is-digitally-transforming-underwriting-with-federato, /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato and 2 more
- `/resources/case-studies` \`\<a href="/articles/redline-deploys-federato-to-secure-cover…\`, on 5 pages: /resources/case-studies, /articles/how-qbe-na-is-digitally-transforming-underwriting-with-federato, /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato and 2 more
- `/resources/case-studies` \`\<a href="/articles/video-how-redline-runs-on-federato-to-br…\`, on 4 pages: /resources/case-studies, /articles/how-qbe-na-is-digitally-transforming-underwriting-with-federato, /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato and 1 more
- `/blog` \`\<a href="/articles/introducing-federato-claims"\>\`, on 3 pages: /blog, /platform/claims, /articles/goldman-sachs-100m-series-d
- `/platform/policy-administration` \`\<a href="/resources/state-of-pc-insurance-technology"\>\`, on 3 pages: /platform/policy-administration, /platform/control-tower, /platform/partner-portals
- `/blog` \`\<a href="/articles/why-most-insurers-are-spending-more-on-a…\`, on 2 pages: /blog, /platform/product-studio
- `/platform/policy-administration` \`\<a href="/articles/shadow-ai-pc-insurance-employee-usage"\>\`, on 2 pages: /platform/policy-administration, /platform/partner-portals
- `/platform/policy-administration` \`\<a href="/articles/why-ai-wont-ruin-insurers-secret-sauce-a…\`, on 2 pages: /platform/policy-administration, /platform/product-studio
- `/resources/case-studies` \`\<a href="/articles/video-how-velocity-reinvented-submission…\`, on 2 pages: /resources/case-studies, /articles/video-how-redline-runs-on-federato-to-bring-new-technology-and-capacity-to-latin-america-with-lloyds
- `/resources/media` \`\<a href="/articles/federato-releases-2026-state-of-p-c-insu…\`, on 2 pages: /resources/media, /articles/federato-named-to-the-insurtech100-for-the-fourth-time
- `/london-market` \`\<a href="/guide/london-market-platform-brief"\>\`
- `/london-market` \`\<a href="/resources/london-market-execution-gap-report"\>\`
- `/events` \`\<a href="/webinars/frankensteins-monster"\>\`
- `/events` \`\<a href="/london-markets-conference"\>\`
- `/events` \`\<a href="/connected-claims-usa-2026"\>\`
- `/events` \`\<a href="/webinars/transforming-insurance-ai-native-future"\>\`
- `/events` \`\<a href="/dwic"\>\`
- `/blog` \`\<a href="/articles/why-insurance-ai-hasnt-transformed-the-w…\`
- `/platform/billing-payments` \`\<a href="/guide/billing-payments"\>\`
- `/platform/billing-payments` \`\<a href="/articles/why-insurance-billing-reconciliation-bre…\`
- `/platform/billing-payments` \`\<a href="/articles/billing-payments"\>\`
- `/platform/claims` \`\<a href="/guide/federato-claims-solution-brief"\>\`
- `/platform/claims` \`\<a href="/articles/what-your-claims-system-misses-while-cla…\`
- `/platform/product-studio` \`\<a href="/articles/product-studio"\>\`
- `/platform/control-tower` \`\<a href="/articles/introducing-control-tower"\>\`
- `/platform/control-tower` \`\<a href="/articles/carriers-underwriting-portfolio-visibili…\`
- `/platform/partner-portals` \`\<a href="/articles/the-agentic-ai-foundation"\>\`
- `/resources/case-studies` \`\<a href="/articles/how-hdvi-moves-faster-with-federato"\>\`
- `/resources/media` \`\<a href="/articles/federato-named-to-the-worlds-top-fintech…\`
- `/articles/goldman-sachs-100m-series-d` \`\<a href="/articles/federato-verisk-bringing-market-standard…\`
- `/articles/goldman-sachs-100m-series-d` \`\<a href="/articles/keep-pedaling-the-culture-behind-federat…\`
- `/articles/sapiens-competitors` \`\<a href="/articles/sapiens-vs-guidewire"\>\`

Up to 50 more may not be listed: the crawl notes the first 5 different ones on each page \(/blog showed 27, 5 listed; /resources/media showed 24, 5 listed; /resources/case-studies showed 11, 5 listed; and 1 more page\).

</details>

## major SITE-33 2 links to other sites lead nowhere: the pages are gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>2 links</summary>

- `https://research.federato.ai/federato/panelsurvey?origin=website` answered 404; linked from /research
- `http://www.frederickmutual/` its name did not resolve, twice, at least 10 seconds apart: the site is gone; linked from /articles/frederick-mutual-insurance-embarks-on-ai-powered-transformation-with-federato

</details>

## minor SITE-15 39 pages have no main heading; 1 page has several main headings \(h1\)

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details>
<summary>40 pages</summary>

- `/library` no h1 with words shown
- `/london-market` 2 h1: \`The AI-native core for the London Market\`, \`The London Insurance Market's Execution Gap: AI Ambition and Core Technology\`
- `/platform-overview` no h1 with words shown
- `/events` no h1 with words shown
- `/blog` no h1 with words shown
- `/contact` no h1 with words shown
- `/demo` no h1 with words shown
- `/research` no h1 with words shown
- `/terms-of-use` no h1 with words shown
- `/icp/carrier` no h1 with words shown
- `/icp/mga` no h1 with words shown
- `/icp/mgaa` no h1 with words shown
- `/platform/policy-administration` no h1 with words shown
- `/platform/billing-payments` no h1 with words shown
- `/platform/claims` no h1 with words shown
- `/platform/product-studio` no h1 with words shown
- `/platform/control-tower` no h1 with words shown
- `/platform/partner-portals` no h1 with words shown
- `/resources/case-studies` no h1 with words shown
- `/resources/media` no h1 with words shown
- `/resources/guides` no h1 with words shown
- `/library/category/underwriting-guidelines-by-policy-type` no h1 with words shown
- `/library/subcategory/workers-compensation-compliance` no h1 with words shown
- `/library/subcategory/auto-transportation-underwriting` no h1 with words shown
- `/library/subcategory/geospatial-environmental-risk` no h1 with words shown
- `/library/post/parcel-level-intelligence-the-missing-element-in-traditional-underwriting` no h1 with words shown
- `/library/post/supplemental-apps-by-line-elevating-underwriting-precision-across-industries` no h1 with words shown
- `/library/post/osha-violations-the-direct-impact-on-insurance-premiums` no h1 with words shown
- `/library/category/policy-specific-compliance-regulation` no h1 with words shown
- `/webinars/transforming-insurance-ai-native-future` no h1 with words shown
- `/security-standards` no h1 with words shown
- `/library/category/risk-classification-exposure-analysis` no h1 with words shown
- `/webinars/frankensteins-monster` no h1 with words shown
- `/library/post/next-generation-underwriting-for-hybrid-business-models` no h1 with words shown
- `/library/post/modernizing-risk-assessment-for-smoke-damage-underwriting` no h1 with words shown
- `/library/post/rethinking-additional-insured-endorsements-for-modern-risk-management` no h1 with words shown
- `/library/post/legacy-system-risk-modernizing-sic-to-naics-code-mapping` no h1 with words shown
- `/library/post/how-iso-fire-protection-ratings-drive-optimal-insurance-pricing` no h1 with words shown
- `/library/post/the-new-era-of-data-driven-rating-and-safety-solutions-in-commercial-auto-insurance` no h1 with words shown
- `/library/post/acord-forms-evolution-streamlining-data-processes-for-modern-insurers` no h1 with words shown

</details>

## minor SITE-17 11 pages have no description for search results; 6 pages share a description with pages that differ

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details>
<summary>17 pages</summary>

- `/library` no meta description
- `/contact` no meta description
- `/icp/carrier` no meta description
- `/icp/mga` no meta description
- `/icp/mgaa` no meta description
- `/platform/policy-administration` no meta description
- `/platform/billing-payments` no meta description
- `/platform/claims` no meta description
- `/platform/product-studio` no meta description
- `/platform/control-tower` no meta description
- `/platform/partner-portals` no meta description
- `/why-federato` shares \`Learn about Federato, an AI-native insurance technology c...\`
- `/platform-overview` shares \`Learn about Federato, an AI-native insurance technology c...\`
- `/resources/case-studies` shares \`The latest news and updates on RiskOps and Federato.\`
- `/resources/media` shares \`The latest news and updates on RiskOps and Federato.\`
- `/dwic` shares \`Meet our team and learn how Federato's AI-native platform...\`
- `/london-markets-conference` shares \`Meet our team and learn how Federato's AI-native platform...\`

</details>

## minor SITE-03 3 of the site's own links redirect before they arrive

**Why it matters.** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details open>
<summary>3 links</summary>

- `/privacy` 301 to /privacy-policy
- `/product-tour` 301 to /demo
- `/articles/grow-the-right-business-how-to-mitigate-adverse-risk-selection` 301 to /articles/mitigate-adverse-risk-selection

</details>

## minor SITE-41 1 form field on 1 page has no visible label, only a placeholder

**Why it matters.** A screen reader reads the placeholder out, so the field is named; but the placeholder vanishes once typing starts, so a visitor who looks back cannot see what the field was for, and placeholder text is often too faint to read. Accessibility audits flag it.

**Likely fix.** Give each field a visible \<label for="its id"\>; keep the placeholder, if at all, as an example of what to type.

<details open>
<summary>1 form field</summary>

- `/blog` \`\<input name="Search-articles"\>\`

</details>

## minor SITE-13 1 image on 1 page has no alt text

**Why it matters.** A screen reader reads the file name instead, or nothing; search engines lose the words that say what the image shows.

**Likely fix.** Add alt="what the image shows"; for an image that is decoration only, alt="".

<details open>
<summary>1 image</summary>

- `/articles/why-most-insurers-are-spending-more-on-ai-but-not-getting-more-value` \`\<img `` src="https://cdn.prod.website-files.com/68d409d44c6888…` ``

Each line stands for every one alike on a page: /articles/why-most-insurers-are-spending-more-on-ai-but-not-getting-more-value has 2 like the one listed.

</details>

## info SITE-42 2 pages do not scroll for a script or a test: the content is taller than the window, and what is below the first screen moves only with the wheel

**Why it matters.** Each page keeps its document as tall as the window and moves the content itself as the wheel turns: scrolling an element into view, as a test or a link to a part of the page does, moves nothing, so a test reaches only what the first screen shows.

**Likely fix.** Let the document scroll and move the content with the page's own scroll position \(smooth-scroll scripts can be set to\); until then, the links below the first screen are followed by the crawl but are no test's route.

<details open>
<summary>2 pages</summary>

- `/dwic` no link is below the first screen
- `/london-markets-conference` no link is below the first screen

</details>

## minor SITE-24 3 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Strict-Transport-Security.

<details open>
<summary>3 missing headers</summary>

- `/` no page of the site sends Strict-Transport-Security \(without it, browsers are not told to keep to https\)
- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## info SITE-39 4 links to other sites did not answer the crawler, or did not resolve from this computer: unconfirmed \(many sites block automated visitors\); open each in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact. A name that did not resolve may be this computer's name lookup failing for a while, not the site gone.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>4 links</summary>

- `https://simpli.fi/site-privacy-policy/` its name did not resolve from this computer \(try again later\); linked from /, /privacy-policy, /library, /why-federato, /london-market and 69 more; only in a closed part of the page
- `https://www.socotra.com/` no answer in time, asked twice; linked from /articles/sapiens-competitors, /articles/guidewire-competitors
- `https://www.businesswire.com/news/home/20251118957886/en/Federato-Raises-%24100-Million-Series-D-Led-by-Growth-Equity-at-Goldman-Sachs-Alternatives` no answer in time, asked twice; linked from /articles/goldman-sachs-100m-series-d
- `https://www.lloyds.com/market-resources/delegated-authorities/market-knowledge/oversight-and-monitoring-of-contracts` its name did not resolve from this computer \(try again later\); linked from /articles/agentic-ai-insurance-use-cases

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
