# Chapter 5: Technical SEO and Indexation

## Purpose
Make sure pages **can be found, fetched, understood and kept in the index**, and that the site loads and works well enough not to lose people. Technical SEO is a prerequisite, not a ranking trick: it removes blockers so that content and links can count. Three separate things happen, and they fail separately: **crawling** (the engine fetches the page), **indexing** (it stores and considers the page), **ranking** (it shows the page for queries).

## 5.1 Order of work
**Practitioner consensus**: fix indexation and technical blockers first, then keywords, content, on-page, links and experience. A beautifully written page that is blocked or excluded earns nothing.

Triage an audit by severity:
1. **Blockers**: pages cannot be crawled or indexed; the whole site or key sections are excluded; server errors; broken redirects.
2. **Warnings**: missing or duplicate titles and descriptions, heading problems, thin or duplicate pages, redirect chains.
3. **Notices**: speed opportunities, image weight, minor markup.
Fix in that order, and annotate every change with its date.

## 5.2 Indexation checklist
- **Is the site (or section) set to "do not index"?** A leftover noindex instruction from development is a classic cause of a site that "disappeared". Check page-level meta and response headers.
- **Does the crawl file block key paths?** A single "disallow everything" line left from staging blocks the entire site. The crawl file controls crawling, not indexing, and it must **not** be used to do redirects or to hide a page you also want removed from the index (the engine needs to fetch the page to see a noindex).
- **Is there a sitemap?** The content system usually generates one. Submit it once in the search engine's webmaster tool (and the second major engine's tool, since several smaller engines draw on it); declare it in the crawl file; keep it to canonical, indexable URLs only. Submission invites a crawl; it does not guarantee traffic or indexing.
- **Quick test**: search the site operator with the domain; a handful of results for a large site means a problem. Use the URL inspection tool to see whether a given page is indexed and which canonical the engine chose.
- **Status "discovered / crawled but not indexed"**: usually quality, duplication or weak internal links, not a bug. Improve the page and link to it from strong pages; do not request indexing repeatedly.
- **Request indexing** for new or *substantially* changed important pages; not for every edit. A new page needs a prepared home page and clear links first. Updates in the tool can take days to a few weeks to reflect.
- **Manual actions and security issues**: check the reports before chasing anything else if traffic has dropped sharply.

## 5.3 Duplicates, canonicals and redirects
- **Canonical tag** tells the engine which URL is the master among near-identical ones (tracking parameters, with/without slash, sorted lists, same product in two categories). The engine may choose a different one; compare declared and chosen versions in URL inspection. An "alternate page with canonical" notice is not a penalty.
- **Redirect rules of thumb**: use a permanent redirect when a page moves for good, and map each old URL to its closest equivalent. A temporary redirect does not pass the same signals. Do not send everything to the home page: that discards the value of the old pages. Avoid chains and loops. Redirect in the server or via a plugin; never by crawl file.
- **Check the destination** of a bulk redirect plan on a copy of the site, and **decide case by case** on a client's live site; automatic mass redirects can delete a page the owner wanted.
- **Before you delete content**, check which URLs have inbound links and traffic; merge, update, or redirect to a relevant page.
- **Migration and redesign**: crawl before and after; keep a redirect map; verify noindex, crawl file, sitemap, canonical and analytics tags after launch; expect temporary dips. Domain changes can reduce traffic for a period.
- **Duplicate content** is a diluted-link problem more than a penalty: consolidate.

## 5.4 Security and delivery
- **HTTPS** everywhere: valid certificate (usually the host's responsibility), redirect HTTP to HTTPS, no mixed content, internal links pointing to the HTTPS versions. A basic certificate is enough for most sites.
- **Server errors** (the 5xx family): fix the server cause first, then ask the tool to re-validate.
- **Mobile-first**: the engine mostly judges the mobile version; make sure the mobile page has the same content, links and markup as the desktop page.
- **JavaScript sites**: check that the content appears in the rendered page. Test by disabling JavaScript or by comparing "view source" with the rendered page and the URL inspection output. If key content only exists after scripts run, consider server-side rendering or static output.

## 5.5 Speed and Core Web Vitals
- **Measure before and after** every change; record both lab results and field data (real-user data) for mobile and desktop.
- **Core Web Vitals** measure loading, interactivity and visual stability. The published "good" thresholds and the interaction metric have changed over time (an older interactivity measure was replaced): **verify the current documentation** before quoting numbers. As a ranking factor it is best understood as a **tie-breaker**, with a bigger effect on conversion and bounce. **Practitioner consensus**, with the size of the ranking effect **Contested**.
- **Common wins**: compress and correctly size images, lazy-load below the fold, cache, a lightweight theme, fewer and deferred scripts, a content-delivery network for global audiences. Test after minification or script deferral; combining files can hurt on modern server protocols. Each added plugin or app has a cost: test it.
- **Pick a theme or builder** only after measuring.
- **Do not trade usability for a score.**

## 5.6 Structured data
- **Use schema types that match the visible content** (product, article, local business, breadcrumb, organisation, FAQ-style content where the guidelines allow). Validate with the official testing tool and re-check after theme changes.
- **Do not mark up content that is not on the page.** Misleading markup can lose eligibility for enhanced results.
- Support for some types changes over time; check the current documentation. For AI answers, structured data is a modest help and not a substitute for content: see `geo-ai-visibility`.

## 5.7 Crawl access for AI systems
Do not block legitimate AI crawlers by accident; some edge services block them by default, so check. Bots that gather training data and bots that fetch pages to cite are different; decide the policy on purpose. Everything beyond that (how answer engines cite, how to measure it) is in `geo-ai-visibility`; classic SEO is the base it builds on.

## 5.8 Platform checks (any system)
Confirm that you can control: the crawl file, sitemap, per-page title/description, canonical, noindex, redirects, structured data, image alternative text, and URL structure. Permalink structure is chosen at the start. Limit plugins to one per purpose; note that plugins can conflict. Keep a staging site for risky changes, and keep backups.

## 5.9 Search Console basics
Verify the domain property, submit the sitemap, read the coverage/indexing report, URL inspection, performance and the manual actions and security reports. Read monthly for trends; check weekly during projects. Set up analytics with one tag per page, and verify it in a real-time view before trusting reports. See [chapter 7](ch07-measurement-audit-and-reporting.md).

## Common Mistakes
- Forgetting noindex or disallow after launch.
- Blocking pages in the crawl file *and* expecting them to leave the index.
- Redirecting everything to the home page, or using a temporary redirect for a permanent move.
- Letting parameters, filters and print pages multiply URLs.
- Installing speed plugins that conflict, with no measurement.
- Marking up content that is not visible.
- Relying on lab scores while real users are slow.

## When NOT to Apply
- **Do not chase a perfect audit score**: a green report with the wrong content ranks nothing; and a score on a tool is not a Google metric.
- **Small brochure sites** need the basics only: HTTPS, mobile, speed, one sitemap, correct titles.
- **Do not apply a platform tutorial blindly**: interfaces change; use the vendor's current documentation.

## Handoffs
- System design, rendering strategy, hosting and caching: `software-architecture`, `software-engineering-practice`.
- Accessibility overlaps (alternative text, headings, contrast): `ux-ui-expert` ch21, ch22.
- Performance and implementation inside a CMS or a code base: the relevant engineering skills in the repo; building and testing agents that automate audits: `coding-with-agents`.
- Next: [ch06](ch06-link-building-and-outreach.md).
