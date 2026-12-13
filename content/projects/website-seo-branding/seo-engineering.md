---
title: Shared SEO engineering checklist
type: project
status: growing
tags:
  - seo
  - web-engineering
---

# Shared SEO engineering checklist

Reusable checks for Tecnofreak, MetalOps and the personal website. Adapt to each repository; do not introduce a shared service unless justified.

## Baseline and evidence
- [ ] Record date, deployment revision, tested URL, HTTP response and evidence.
- [ ] Fetch raw HTML and headers using cache-control and a unique query when safe; check Age/ETag and deployment markers. A cache-busting query alone does not prove origin freshness.
- [ ] Crawl representative homepage, article, category, author, project, pagination and 404 routes.
- [ ] Export Search Console impressions, clicks, CTR, queries, landing pages and indexing coverage; compare equivalent periods.
- [ ] Use PageSpeed Insights/Lighthouse and real-user CrUX where available; distinguish lab vs field metrics.

## Technical SEO
- [ ] Canonical HTTPS host, valid permanent redirects, meaningful HTTP statuses.
- [ ] XML sitemap includes only intended canonical indexable URLs and accurate lastmod.
- [ ] Robots directives match indexability policy. Access-control staging; do not rely on robots.txt to remove indexed pages.
- [ ] Unique descriptive titles, descriptions, semantic headings, language, accessible content and internal links.
- [ ] Handle thin archives, pagination and filters intentionally; avoid redirect/canonical blanket rules.
- [ ] Validate structured data against visible content using Schema.org and Google tools; no fabricated ratings or credentials.
- [ ] Preserve public URL equity and test old-to-new mappings before deployment.
- [ ] RSS valid with stable IDs and canonical URLs.

## Brand and page templates
- [ ] Define logo usage, favicon variants, semantic colors, typography, spacing and responsive components.
- [ ] Distinct identity for each site; consistent author identity where genuine.
- [ ] Provide OG images (1200 × 630 is a practical default), title, description, image alt and social preview validation.
- [ ] Accessible contrast, focus states, keyboard operation and readable layouts.
- [ ] Publisher/author links, genuine trust signals and stable entity identifiers.

## Performance and release gates
- [ ] Aim for field p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 where sufficient data exists.
- [ ] Optimize responsive images, dimensions, fonts, scripts, caching and rendering.
- [ ] CI: verify canonical, metadata, robots, sitemap, structured data, redirects, internal links and key page rendering.
- [ ] Add accessibility and lab performance regression budgets; prevent production deployment of noindex mistakes.
- [ ] Test rollback and preserve existing URLs; review before production deployment.

## Ongoing review

Monthly: compare search metrics, inspect indexing anomalies and check content discovery. Quarterly: review taxonomy, brand consistency, performance and technical debt. Keep sensitive metrics outside public notes. Track action execution separately.

## References

- [Marketing Skills](https://github.com/coreyhaines31/marketingskills)
- [Google Search Essentials](https://developers.google.com/search/docs/essentials)
- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Web Vitals](https://web.dev/articles/vitals)
- [Schema.org](https://schema.org/)
- [Open Graph protocol](https://ogp.me/)

See [[projects/website-seo-branding/index|Website SEO and branding]].

## Detailed technical implementation specification

### Evidence and issue format

For each task record ID, affected URL/template/file, current behavior, expected behavior, evidence, priority, effort (XS/S/M/L/XL), confidence, risk, dependencies, acceptance test and status. Use P0 only for confirmed blockers; an investigation is not a defect. Keep raw sensitive analytics in private storage. The earlier audit verified accessible public text and navigation, not raw HTML metadata, robots, sitemap, canonical tags, JSON-LD, OG images, index coverage, mobile visual quality or CWV.

### Central SEO module contract

- [ ] Define typed page input: title, description, canonical path, language, index policy, image, authors, dates, content type, breadcrumbs and optional override.
- [ ] Resolve absolute canonical and image URLs against validated production origin; avoid request-host injection.
- [ ] Render metadata server-side in initial HTML; test title suffix and escaping; avoid duplicated tags.
- [ ] Derive sitemap from the same route inventory and index policy; exclude redirects, errors, private and noindex pages.
- [ ] Generate JSON-LD using safe serialization; schema matches content, date semantics, author and publisher.
- [ ] Allow editorial overrides without silently allowing invalid canonical targets.
- [ ] Ensure staging cannot accidentally inherit public production indexing policy.
- [ ] Validate social images, alt text, MIME, dimensions and absolute URLs; use fallback when rendering fails.

### Verification matrix

| Test | Acceptance |
| --- | --- |
| Homepage and each content template | 200, appropriate language, one descriptive main heading, unique title and intended canonical |
| Legacy URL | Single permanent redirect to relevant destination; no loops |
| Missing page | Real 404/410, not indexable soft 404 |
| Sitemap | Parses, canonical 200 indexable entries, no duplicates or staging URLs |
| Robots | Accessible, intentional crawler rules; sitemap reference correct |
| Pagination/filter | Crawl/index policy documented and tested; no unbounded crawl space |
| Schema | Parses, correct type and actual visible facts, no misleading properties |
| Social cards | Correct branded preview for representative pages |
| Internal links | Zero known broken crawlable internal targets |
| Accessibility | Keyboard, contrast, headings, labels, images and mobile layout tested |
| Performance | Lab budgets documented; field p75 CWV assessed when data available |

### Branding engineering

- [ ] Audit current screenshots at representative mobile and desktop sizes before proposing changes.
- [ ] Inventory logos, wordmarks, icons, fonts, color tokens, spacing, buttons, cards, links, nav, footer and article components.
- [ ] Define semantic tokens with accessibility tests across supported themes; ensure recognizable favicon.
- [ ] Build separate social templates for Tecnofreak (editorial), MetalOps (technical), and personal site (professional).
- [ ] Keep page copy and brand assets configurable; obtain stakeholder approval on Tecnofreak editorial identity.
- [ ] Test image generation for long titles, accented Spanish, missing imagery, overflow and fallbacks.
- [ ] Avoid new dependencies and heavy animations unless justified; compare performance before/after.

### Search measurement and AI discoverability

- [ ] Verify Google Search Console domain ownership and sitemap submission; optionally Bing Webmaster Tools.
- [ ] Compare branded vs non-branded impressions and clicks by site and page type; record CTR and indexing exclusions.
- [ ] Segment changes by release date and compare equivalent periods; control for seasonality and low-volume uncertainty.
- [ ] Measure actual reading, internal discovery, subscriptions/contact where appropriate and consent permits.
- [ ] Use semantic HTML, accessible textual content, clear entities, accurate author/source information and stable URLs for search and AI discoverability.
- [ ] Do not prioritize experimental AI-specific files or unproven ranking tactics above established SEO.
- [ ] For Tecnofreak, verify current official requirements for Google News/Discover and relevant article features; never promise inclusion.

### Codex implementation workflow

For each site, read AGENTS.md and repository conventions, inspect stack, routes, content schema, deployment and existing tests. Load the installed Marketing Skills relevant to SEO audit, site architecture, copywriting, content strategy, structured data and analytics. Begin read-only. Report verified findings with evidence, classify uncertainty, propose smallest changes and tests. Obtain approval before URL migrations, redesign, dependencies, database changes or deployments. Implement selected tasks on short-lived branches; review diffs and regression tests. Track acceptance against the matrix above.

Suggested output documents in each application repository: docs/seo/audit.md, docs/seo/strategy.md, docs/seo/site-architecture.md, docs/branding/audit.md, docs/branding/design-system.md and docs/roadmap/seo-branding.md. Adapt to actual conventions; don't create empty scaffolding.

Additional references: [Google News policies](https://support.google.com/news/publisher-center/answer/6204050), [Google Discover guidance](https://developers.google.com/search/docs/appearance/google-discover), [Rich Results Test](https://search.google.com/test/rich-results), [Schema validator](https://validator.schema.org/), [PageSpeed Insights](https://pagespeed.web.dev/), [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/).
