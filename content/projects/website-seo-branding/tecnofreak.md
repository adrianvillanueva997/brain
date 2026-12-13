---
title: Tecnofreak SEO and branding audit
type: project
status: growing
tags:
  - seo
  - branding
  - tecnofreak
---

# Tecnofreak SEO and branding audit

Site: https://tecnofreak.net/ — review 2026-12-14.

## Scope and assessment

Technical role only: enable editorial discoverability, consistent branding, trust and performance. Editorial direction and commercial decisions require stakeholder approval. Public snapshots showed a substantial Spanish-language archive, featured stories, guides, topic navigation, RSS, related articles, affiliate disclosures and moderated comments. Console scene and digital audio are established content areas; generic technology positioning risks weak differentiation. A retrieved tagline, “Tecnología para explorar, crear y jugar”, is a useful candidate; verify current deployment and obtain brand approval.

Historical snapshots suggested legacy WordPress routes, a future-dated article, a commercial price formatting anomaly and inconsistent certainty in a news headline. These may be resolved; verify privately with the editorial team before acting. No raw metadata or traffic measurements were available.

## P0 investigations — protect search visibility

- [ ] Crawl legacy URLs, including historical /blog/, archive and product routes; map every valuable URL to its equivalent destination. Use single-hop permanent redirects, not blanket homepage redirects.
- [ ] Verify production/staging separation, canonical host, HTTPS, robots, sitemap and index directives. Ensure any staging site is access-controlled and excluded from indexing.
- [ ] Inspect Search Console coverage, top landing pages and backlink destinations before changing URLs.
- [ ] Verify status codes, soft 404s, redirect chains, pagination and duplicate archives.
- [ ] Compare raw and rendered HTML; confirm indexable content is accessible without fragile client rendering.

## P1 — page-specific implementation

### Homepage
- [ ] Validate unique Spanish title and description, one descriptive main heading, publisher identity, clear navigation and canonical.
- [ ] Preserve featured stories, guides and latest news; make major existing topics easy to reach.
- [ ] Review mobile hierarchy, logo, typography, spacing, contrast, favicon and dark/light modes. Keep brand decisions with stakeholders.

### Article templates
- [ ] Implement centralized title, description, canonical and social card defaults with editor overrides.
- [ ] Render actual author byline, author link, publication/updated dates, breadcrumbs, sources, related articles and readable code blocks.
- [ ] Validate Article/NewsArticle JSON-LD against visible content; add BreadcrumbList where applicable.
- [ ] Normalize Spanish accents in new slugs; retain historical URLs. Test collisions and redirects.
- [ ] Add responsive images, explicit dimensions, descriptive alt text, meaningful headings and optional long-article TOC.
- [ ] Add editorial metadata warnings for unsupported dates, missing sources, disclosures and invalid product prices; avoid automated editorial judgments.

### Categories, tags and search
- [ ] Separate topics, manufacturers, platforms, products and content types in the taxonomy.
- [ ] Prototype useful hubs for scene/homebrew, audio, computing and technology using existing content.
- [ ] Preserve category routes; canonicalize only genuinely equivalent pages; avoid indexing thin tags or combinatorial filters.
- [ ] Test Spanish full-text search, accents, pagination and related-content relevance.

### About, authors and contact
- [ ] Provide reusable publisher and author profile templates, article archives and official social links.
- [ ] Enable editorial policy, corrections, source attribution and disclosures; request real content from stakeholders, never invent credentials.

### RSS and social distribution
- [ ] Validate RSS and category feeds, stable article identifiers and canonical URLs.
- [ ] Generate consistent branded OG cards with title, category and appropriate imagery; test previews.
- [ ] Expose accessible subscription controls; consider segmented newsletter support only after approval.

## P2/P3 — platform opportunities

- [ ] Evaluate structured VST catalog and verified free-plugin/deal tracker as optional reusable data platform features; establish data rights, official links, price timestamps, deduplication and maintenance budget.
- [ ] Consider console compatibility reference, retro handheld comparison and home studio tools only after validating user demand.
- [ ] Enable affiliate-link configuration and expiration checks without coupling commercial logic to article rendering.
- [ ] Instrument content discovery, search, outbound clicks and subscriptions with consent-aware analytics.
- [ ] Add CI checks for canonical, sitemap, schema, links, accessibility and performance.

## Roadmap

Days 1–14: migration and indexing verification, baseline, editorial validation risks. Days 15–30: metadata, article templates, publisher identity and brand tokens. Days 31–60: topic hubs, related content, social previews, RSS and analytics. Days 61–90: measure organic trends, automate checks, assess optional directory MVP with stakeholders.

Success: no known broken internal links or unintended indexable duplicates; verified legacy redirects; consistent metadata, brand assets and valid structured data; track organic clicks, impressions, branded queries and CWV without promising ranking gains.

See [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]] and [[projects/website-seo-branding/index|Website SEO and branding]].
