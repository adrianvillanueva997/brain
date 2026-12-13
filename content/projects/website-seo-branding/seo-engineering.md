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
