---
title: Website SEO and branding backlog
type: project
status: growing
tags: [seo, branding]
---

# Website SEO and branding backlog

Canonical trackable tasks extracted from the full reports. The reports retain the original recommendations as historical prose and lists; mark progress here (or in the execution board), not in the reports. Similar but differently worded tasks are preserved to avoid losing requirements; consolidate when executing. Unverified issues are investigations, not confirmed defects. P0 denotes confirmed blockers once validated; P1 high-impact foundations, P2 improvements, P3 optional experiments.

## Tecnofreak

Source: [[reports/seo-branding/tecnofreak|full Tecnofreak report]].


### P0 investigations — protect search visibility

- [ ] Crawl legacy URLs, including historical /blog/, archive and product routes; map every valuable URL to its equivalent destination. Use single-hop permanent redirects, not blanket homepage redirects.
- [ ] Verify production/staging separation, canonical host, HTTPS, robots, sitemap and index directives. Ensure any staging site is access-controlled and excluded from indexing.
- [ ] Inspect Search Console coverage, top landing pages and backlink destinations before changing URLs.
- [ ] Verify status codes, soft 404s, redirect chains, pagination and duplicate archives.
- [ ] Compare raw and rendered HTML; confirm indexable content is accessible without fragile client rendering.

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

### P2/P3 — platform opportunities

- [ ] Evaluate structured VST catalog and verified free-plugin/deal tracker as optional reusable data platform features; establish data rights, official links, price timestamps, deduplication and maintenance budget.
- [ ] Consider console compatibility reference, retro handheld comparison and home studio tools only after validating user demand.
- [ ] Enable affiliate-link configuration and expiration checks without coupling commercial logic to article rendering.
- [ ] Instrument content discovery, search, outbound clicks and subscriptions with consent-aware analytics.
- [ ] Add CI checks for canonical, sitemap, schema, links, accessibility and performance.

### Acceptance criteria

| ID | Priority | Task | Done when |
| --- | --- | --- | --- |
| TF-01 | P0 investigation | Legacy redirects | Inventory exists; representative URLs reach equivalent destinations in one hop or return justified 404/410 |
| TF-02 | P0 investigation | Staging and indexing | Staging inaccessible to public crawlers; production index directives verified |
| TF-03 | P1 | SEO metadata engine | Every indexable template passes canonical/title/description checks; editor override tested |
| TF-04 | P1 | Publisher/author schema | Real bylines and matching JSON-LD validate |
| TF-05 | P1 | Slug normalization | Spanish accent, collision, punctuation and legacy permalink tests pass |
| TF-06 | P1 | Brand system | Approved tokens, logos, favicon, accessible responsive layouts and social templates |
| TF-07 | P1 | Article UX | Breadcrumbs, byline, dates, related links and accessible images verified on sample pages |
| TF-08 | P1 | Taxonomy and hubs | Existing routes retained; useful hubs reachable in navigation; thin filters not indexed |
| TF-09 | P1 | Publishing validation | Invalid dates/prices, missing sources, broken links and metadata surfaced as errors or editorial warnings |
| TF-10 | P2 | Distribution | RSS and OG previews validated; subscription UI accessible |
| TF-11 | P2 | Measurement | Search Console baseline plus consent-aware events; no invented metrics |
| TF-12 | P2 | Quality gates | CI fails on regressions in canonical, schema, sitemap and key routes |
| TF-13 | P3 | Directory prototype | Stakeholder-approved data source, quality threshold, update process and useful MVP |


### Expanded roadmap

- [ ] Days 1–14: export URL inventory, Search Console baseline, verify staging/redirects, review slug and metadata implementation, confirm historical validation concerns.
- [ ] Days 15–30: deliver reusable SEO engine, actual author/publisher metadata, brand tokens and article template refinements; test mobile and social previews.
- [ ] Days 31–60: release curated topic hubs, internal linking, category feeds, content validation, measurement and approved subscription features.
- [ ] Days 61–90: compare indexing and organic trends, fix regressions, review real-user performance, assess optional VST directory/deal tracker with stakeholders.
## MetalOps

Source: [[reports/seo-branding/metalops|full MetalOps report]].


### P0 investigations

- [ ] Verify raw metadata, robots, sitemap, canonical host, Search Console and index coverage.
- [ ] Verify deployment version and capture mobile/desktop screenshots and lab performance.
- [ ] Review PostgreSQL/Traefik article against official documentation: distinguish sslmode from SSL negotiation, and explain certificate validation and verify-full. Correct only verified errors.

### Homepage

- [ ] Retain tagline and add concise description: “Independent infrastructure engineering, from bare metal to distributed systems. Technical deep dives, reproducible experiments and practical research.”
- [ ] Candidate title: MetalOps — Infrastructure & Systems Engineering.
- [ ] Candidate description: Independent technical research and practical engineering articles on distributed systems, infrastructure, data platforms, reliability and systems programming.
- [ ] Make recent articles and newsletter/RSS easy to discover; avoid unnecessary CTAs.
- [ ] Validate wordmark, favicon, contrast, type scale and mobile navigation.

### Writing and article pages

- [ ] Centralize title, description, canonical, OG/Twitter metadata and BlogPosting JSON-LD.
- [ ] Add related articles and contextual internal links where meaningful.
- [ ] Preserve code readability, TOC, diagrams, accessible image captions, byline and dates.
- [ ] Link to source code, experiment setup, versions, measurements and limitations.
- [ ] Establish correction and meaningful updated-date conventions.
- [ ] Generate branded social images; verify actual previews.

### About and author

- [ ] Clarify audience: systems, platform and infrastructure engineers.
- [ ] Maintain independent, practical, reliability-oriented identity.
- [ ] Link actual author profile and public project repositories; use consistent Person identifier shared with personal site.
- [ ] Avoid claiming unsupported qualifications or publishing employer-confidential material.

### Research, topics and projects

- [ ] Add curated topic hubs only once there is enough substantive material: infrastructure, distributed systems, data infrastructure, reliability, systems/AI infrastructure.
- [ ] Introduce research and project pages when real experiments exist; preserve existing URLs.
- [ ] Publish one canonical article on MetalOps; personal website should link with concise excerpt, not duplicate it.
- [ ] Consider technical resources or free tools only when useful and maintainable.

### Acceptance criteria

| ID | Priority | Task | Acceptance |
| --- | --- | --- | --- |
| MO-01 | P0 investigation | Crawl/index baseline | Raw headers, sitemap, robots, GSC and canonical sample recorded |
| MO-02 | P1 | Article accuracy | Technical review against official docs; corrections recorded where needed |
| MO-03 | P1 | Homepage and metadata | Approved copy; unique titles/descriptions and canonical/OG tags verified |
| MO-04 | P1 | Author identity | Actual author visible; stable Person ID referenced from valid article schema |
| MO-05 | P1 | Brand assets | Consistent tokens, favicon, social card and responsive accessibility verified |
| MO-06 | P1 | Internal links | Related articles appear only where genuinely relevant; no broken targets |
| MO-07 | P1 | Subscription | RSS/newsletter discoverable; real subscription flow and error handling tested |
| MO-08 | P2 | Research publication template | Repro steps, environment, versions, evidence and limitations supported |
| MO-09 | P2 | Topic hubs | Each launched hub contains substantive curated content, no empty landing pages |
| MO-10 | P2 | Regression tests | Metadata, links, accessibility and performance budgets run in CI |


### Detailed execution backlog

- [ ] Days 1–14: verify release, raw metadata, index coverage, performance and technical accuracy of sampled article.
- [ ] Days 15–30: implement metadata/author entity, social cards, homepage refinements, related articles and subscription discovery.
- [ ] Days 31–60: publish original experiments, establish research template and relevant cross-links.
- [ ] Days 61–90: review GSC and engagement; add topic hubs only if justified, improve CI and verify regression budgets.

### 1. Homepage — P1

- [ ] Retain the existing tagline.
- [ ] Clarify what MetalOps publishes.
- [ ] Feature the strongest technical articles.
- [ ] Display recent publications.
- [ ] Introduce curated engineering topics.
- [ ] Make RSS and newsletter discovery straightforward.
- [ ] Link to About and author identity.
- [ ] Validate desktop and mobile hierarchy.
- [ ] Optimize homepage metadata.

### 2. Blog and archive — P1

- [ ] Provide a complete chronological article index.
- [ ] Display titles, descriptions, topics and publication dates.
- [ ] Distinguish tutorials, research, experiments and engineering notes.
- [ ] Add search when the content library warrants it.
- [ ] Implement meaningful topic filtering.
- [ ] Ensure pagination is crawlable.
- [ ] Prevent duplicate archive and filter pages.
- [ ] Maintain stable article URLs.

### 3. Article pages — P1

- [ ] Add contextual related articles.
- [ ] Validate titles, descriptions and canonical URLs.
- [ ] Display actual author and publication information.
- [ ] Support meaningful last-updated dates.
- [ ] Preserve readable code blocks and syntax highlighting.
- [ ] Ensure architecture diagrams work on mobile.
- [ ] Provide direct links to source code and references.
- [ ] Introduce reproducibility sections for experiments.
- [ ] Add corrections and limitations sections where appropriate.
- [ ] Generate article-specific social sharing images.
- [ ] Provide an unobtrusive RSS or newsletter CTA.
- [ ] Review existing articles for technical accuracy.

### 4. About and author — P1

- [ ] Explain MetalOps' purpose and engineering philosophy.
- [ ] Clearly define its intended audience.
- [ ] Describe the Build–Measure–Break–Understand methodology.
- [ ] Link to the author's personal website and GitHub.
- [ ] Explain the relationship with independent engineering projects.
- [ ] Add a short editorial and corrections policy.
- [ ] Implement accurate publisher and author metadata.

### 5. Topics — P2

- [ ] Define a controlled topic taxonomy.
- [ ] Consolidate synonymous tags.
- [ ] Add introductory descriptions to substantive topic pages.
- [ ] Create useful links between related articles.
- [ ] Keep empty and low-value archives out of the sitemap.
- [ ] Introduce topic hubs only when enough original content exists.

### 6. Research and projects — P2

- [ ] Create an experiment report template.
- [ ] Define a consistent benchmark methodology.
- [ ] Link research to reproducible configurations and source code.
- [ ] Document environment, versions and test conditions.
- [ ] Publish limitations and unsuccessful experiments.
- [ ] Introduce a research index once several reports exist.
- [ ] Link public projects to related articles.

### 7. Distribution — P1/P2

- [ ] Validate RSS feed and stable article identifiers.
- [ ] Improve newsletter subscription visibility.
- [ ] Test subscription and unsubscribe flows.
- [ ] Create branded social sharing templates.
- [ ] Distribute substantial articles through relevant engineering communities.
- [ ] Track referrals without unnecessary personal tracking.

### 8. Technical SEO

- [ ] Verify robots.txt.
- [ ] Validate XML sitemap.
- [ ] Configure Google Search Console.
- [ ] Configure Bing Webmaster Tools if useful.
- [ ] Verify canonical domain and redirects.
- [ ] Validate canonical URLs for every indexable page.
- [ ] Check raw HTML rendering.
- [ ] Centralize metadata generation.
- [ ] Implement WebSite structured data.
- [ ] Implement BlogPosting structured data.
- [ ] Implement consistent Person author identifiers.
- [ ] Implement BreadcrumbList where applicable.
- [ ] Validate structured data.
- [ ] Check internal and external links.
- [ ] Optimize image accessibility and delivery.
- [ ] Validate heading hierarchy and semantic HTML.
- [ ] Measure Core Web Vitals.
- [ ] Add automated SEO regression checks.

### 9. Brand system

- [ ] Standardize logo and wordmark usage.
- [ ] Create recognizable favicon variants.
- [ ] Define brand color tokens.
- [ ] Define editorial typography and spacing.
- [ ] Standardize article cards and topic labels.
- [ ] Design architecture diagram conventions.
- [ ] Create benchmark chart conventions.
- [ ] Support readable light and dark themes.
- [ ] Create consistent social sharing templates.
- [ ] Verify accessibility and contrast.
## Personal website

Source: [[reports/seo-branding/personal-site|full Personal website report]].


### P0 investigations

- [ ] Verify canonical host, sitemap, robots, indexing and Search Console baseline.
- [ ] Check links to résumé, GitHub, MetalOps and digital garden.
- [ ] Audit current project names and links; update stale references to Liruma where accurate, preserving URLs and useful history.

### Homepage

- [ ] Candidate visible copy: “I build data platforms, infrastructure, and tools that make complex systems easier to operate.”
- [ ] Candidate title: Adrian Villanueva — Software & Data Platform Engineer.
- [ ] Candidate description: Software engineer working on data infrastructure, developer platforms and distributed systems. Explore engineering projects and technical writing.
- [ ] Make Work, Writing, Résumé and Contact easy to find without sacrificing minimalism.
- [ ] Verify logo/wordmark, favicon, typography, social preview and mobile accessibility.

### About

- [ ] Add concise factual professional specialization, engineering principles and links to public evidence.
- [ ] Implement accurate ProfilePage and Person JSON-LD if appropriate; use https://adrianvillanueva.com/#person consistently across sites.
- [ ] Only add verified official profile URLs as sameAs; do not expose unnecessary personal details.

### Work

- [ ] Replace brief project cards with case studies when evidence exists.
- [ ] Case study template: problem, constraints, architecture, trade-offs, implementation, measured results, limitations and source links.
- [ ] Prioritize Liruma and other public projects; do not invent outcomes or disclose internal employer details.
- [ ] Provide unique metadata, stable URLs and relevant MetalOps links.

### Writing

- [ ] Keep full articles canonical on MetalOps; show concise summaries and original links here.
- [ ] Synchronize via RSS or existing integration; handle timeouts, duplicates and stale items gracefully.
- [ ] Avoid indexing duplicated article bodies; make external destination clear.

### Résumé

- [ ] Check link health and mobile/accessible rendering.
- [ ] Keep factual experience and public achievements current.
- [ ] Decide whether subdomain and main-site résumé overlap; prefer one canonical version for identical content.
- [ ] Avoid exposing private contact details.

### Now and Contact

- [ ] Keep Now dated and update when meaningful; avoid empty or stale content.
- [ ] Ensure Contact offers a clear, functional professional contact path; validate anti-spam and accessibility.
- [ ] Provide distinct page titles and descriptions.

### P2 — brand consistency and technical quality

- [ ] Generate personal-brand OG templates distinct from MetalOps.
- [ ] Validate all page metadata and schema via CI.
- [ ] Measure CWV and accessibility across representative pages.
- [ ] Link public project case studies to corresponding technical articles and repositories.

### Acceptance criteria

| ID | Priority | Task | Acceptance |
| --- | --- | --- | --- |
| AV-01 | P0 investigation | Crawl and index baseline | Canonical host, robots, sitemap and GSC verified |
| AV-02 | P1 | Project naming and links | Stale names corrected where applicable; old links remain functional |
| AV-03 | P1 | Homepage positioning | Specific approved copy; key navigation accessible on mobile and desktop |
| AV-04 | P1 | Metadata per route | All primary pages unique title/description, correct canonical and preview |
| AV-05 | P1 | About and author entity | Accurate public identity and verified links; schema validates |
| AV-06 | P1 | Work case studies | At least one meaningful public case study with real evidence and stable URL |
| AV-07 | P1 | Writing integration | Original URLs, deduplication and graceful feed failure verified |
| AV-08 | P1 | Résumé | Accessible rendering, valid links and duplication policy confirmed |
| AV-09 | P2 | Now/contact | Meaningful date, functional accessible contact route, anti-spam tested |
| AV-10 | P2 | Brand assets | Consistent favicon, typography, social cards and responsive layouts |
| AV-11 | P2 | Quality gates | Automated route, metadata, links, accessibility and performance checks |


### Detailed execution backlog

- [ ] Days 1–14: establish index baseline, verify project names and all outbound links.
- [ ] Days 15–30: refine homepage, About, metadata, structured identity and social previews.
- [ ] Days 31–60: publish substantive project case study and verify writing synchronization and résumé consistency.
- [ ] Days 61–90: review branded queries, professional discovery, performance and quality gates.

### 1. Homepage — high priority

- [ ] Improve the main headline and professional positioning.
- [ ] Make engineering specializations explicit.
- [ ] Show two or three selected engineering projects.
- [ ] Display recent MetalOps articles.
- [ ] Make résumé and contact links prominent.
- [ ] Optimize homepage title and meta description.

### 2. Work page — very high priority

- [ ] Replace outdated Zenthos references with Liruma where applicable.
- [ ] Create dedicated project detail pages.
- [ ] Include architecture diagrams and technical decisions.
- [ ] Document engineering challenges and trade-offs.
- [ ] Include actual results and lessons learned.
- [ ] Link projects to GitHub and related MetalOps articles.

### 3. About page — high priority

- [ ] Describe professional engineering experience.
- [ ] Explain data platform and infrastructure expertise.
- [ ] Retain the existing engineering philosophy.
- [ ] Introduce MetalOps and independent engineering projects.
- [ ] Add relevant verified professional profile links.

### 4. Writing page — medium priority

- [ ] Automatically synchronize MetalOps article metadata.
- [ ] Display article descriptions, dates and topics.
- [ ] Keep original articles canonical on MetalOps.
- [ ] Handle synchronization failures gracefully.
- [ ] Link to the digital garden and RSS feeds.

### 5. Résumé page — high priority

- [ ] Check consistency between the main website and résumé subdomain.
- [ ] Highlight engineering ownership and measurable impact without inventing results.
- [ ] Verify mobile readability.
- [ ] Provide a downloadable résumé suitable for public distribution.
- [ ] Resolve duplicate-content risks if identical versions exist.

### 6. Now and Contact pages — low to medium priority

- [ ] Keep the Now page dated and current.
- [ ] Show active public engineering projects and learning interests.
- [ ] Make professional contact straightforward.
- [ ] Check external links and contact functionality.

### 7. SEO improvements

- [ ] Verify robots.txt and XML sitemap.
- [ ] Configure Google Search Console.
- [ ] Configure Bing Webmaster Tools.
- [ ] Validate canonical URLs on every indexable page.
- [ ] Implement centralized metadata generation.
- [ ] Implement Person structured data.
- [ ] Implement WebSite structured data.
- [ ] Implement ProfilePage structured data where appropriate.
- [ ] Implement project-specific structured data where appropriate.
- [ ] Add verified sameAs links to professional profiles.
- [ ] Generate branded Open Graph images.
- [ ] Validate favicon and social card previews.
- [ ] Check internal and external links.
- [ ] Validate semantic HTML and heading hierarchy.
- [ ] Measure Core Web Vitals.
- [ ] Check mobile accessibility.
- [ ] Add automated SEO regression tests to CI/CD.

### 8. Personal branding

- [ ] Standardize typography across every page.
- [ ] Establish reusable design tokens.
- [ ] Ensure consistent spacing and layout hierarchy.
- [ ] Maintain a recognizable wordmark or personal logo.
- [ ] Create consistent social sharing templates.
- [ ] Improve project architecture diagram presentation.
- [ ] Validate light and dark themes.
- [ ] Remove unnecessary decorative components.
- [ ] Maintain consistent tone of voice across pages.
## Engineering ecosystem

Source: [[reports/seo-branding/engineering-ecosystem|full Engineering ecosystem report]].


### Engineering flywheel

- [ ] Select one bounded experiment from current learning or public projects.
- [ ] Record the question, hypothesis, scope and non-goals.
- [ ] Implement and test it; keep source and reproducibility instructions.
- [ ] Publish actual findings with limitations on MetalOps.
- [ ] Add a concise portfolio case study only when evidence exists.
- [ ] Link the notes, code and canonical article naturally; avoid duplicate article bodies.

### Brand recognition beyond websites

- [ ] Inventory public profile links, names, logos, favicons and social previews.
- [ ] Use consistent, accurate author identity across sites and verified profiles.
- [ ] Maintain distinct brand assets and consistent typography within each site.
- [ ] Check cross-links and social sharing previews after releases.
- [ ] Do not invent credentials, affiliations or authority signals.

### MetalOps evolution: journal, lab and tools

- [ ] Start with articles and a reusable experiment format.
- [ ] Add a research index only when it improves discovery.
- [ ] Evaluate a recovery-planning or storage-capacity tool after publishing foundations and demand validation.
- [ ] Preserve existing URLs and apply the shared SEO checks to any new routes.

### Technical publishing standards

- [ ] Record environment, software versions, assumptions and configuration.
- [ ] Explain hypothesis, methodology, workload, measurement units and results.
- [ ] Include limitations, failed experiments and alternative interpretations.
- [ ] Link reproducible source/configurations and versioned artifacts; publish datasets only when appropriate and licensed.
- [ ] Use credible primary references and consistent citations.
- [ ] Maintain correction and meaningful revision history.
- [ ] Distinguish measured findings, inference and opinion.
- [ ] Establish AI-assisted writing policy: human technical verification, no fabricated measurements or references.
- [ ] Review content for secrets, confidential work, licenses and personal information before publication.

### Long-term operational protection

- [ ] Enable automatic domain renewal and verify payment/contact continuity.
- [ ] Enable MFA on registrar, DNS and hosting accounts.
- [ ] Back up articles, media and configuration.
- [ ] Test recovery from infrastructure failure.
- [ ] Keep deployments reproducible and rollback documented.
- [ ] Monitor uptime and certificate expiration.
- [ ] Prevent accidental production noindex directives.
- [ ] Preserve historical article URLs and redirects.
- [ ] Monitor broken links.
- [ ] Protect newsletter subscriber information.
- [ ] Use privacy-conscious analytics.
- [ ] Review licenses for published code, images and datasets.
- [ ] Maintain consistent copyright and content policies.

### Immediate implementation sequence

- [ ] Review the existing site-specific reports and choose the next few tasks rather than tackling every checkbox simultaneously.
- [ ] Week 1: establish SEO baselines, verify production metadata and indexability, fix confirmed blockers and stale links.
- [ ] Week 2: refine positioning, author identity, metadata and social previews; preserve current URLs.
- [ ] Weeks 3–4: improve article and case study templates, choose the first experiment, establish publishing standards.
- [ ] Month 2: publish an evidence-backed study and link code, notes and portfolio.
- [ ] Month 3: evaluate metrics, add regression checks and review the next research topic.
- [ ] Quarterly: review the strategy and retire unnecessary work.
## Shared SEO engineering


### Baseline and evidence

- [ ] Record date, deployment revision, tested URL, HTTP response and evidence.
- [ ] Fetch raw HTML and headers using cache-control and a unique query when safe; check Age/ETag and deployment markers. A cache-busting query alone does not prove origin freshness.
- [ ] Crawl representative homepage, article, category, author, project, pagination and 404 routes.
- [ ] Export Search Console impressions, clicks, CTR, queries, landing pages and indexing coverage; compare equivalent periods.
- [ ] Use PageSpeed Insights/Lighthouse and real-user CrUX where available; distinguish lab vs field metrics.

### Technical SEO

- [ ] Canonical HTTPS host, valid permanent redirects, meaningful HTTP statuses.
- [ ] XML sitemap includes only intended canonical indexable URLs and accurate lastmod.
- [ ] Robots directives match indexability policy. Access-control staging; do not rely on robots.txt to remove indexed pages.
- [ ] Unique descriptive titles, descriptions, semantic headings, language, accessible content and internal links.
- [ ] Handle thin archives, pagination and filters intentionally; avoid redirect/canonical blanket rules.
- [ ] Validate structured data against visible content using Schema.org and Google tools; no fabricated ratings or credentials.
- [ ] Preserve public URL equity and test old-to-new mappings before deployment.
- [ ] RSS valid with stable IDs and canonical URLs.

### Brand and page templates

- [ ] Define logo usage, favicon variants, semantic colors, typography, spacing and responsive components.
- [ ] Distinct identity for each site; consistent author identity where genuine.
- [ ] Provide OG images (1200 × 630 is a practical default), title, description, image alt and social preview validation.
- [ ] Accessible contrast, focus states, keyboard operation and readable layouts.
- [ ] Publisher/author links, genuine trust signals and stable entity identifiers.

### Performance and release gates

- [ ] Aim for field p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 where sufficient data exists.
- [ ] Optimize responsive images, dimensions, fonts, scripts, caching and rendering.
- [ ] CI: verify canonical, metadata, robots, sitemap, structured data, redirects, internal links and key page rendering.
- [ ] Add accessibility and lab performance regression budgets; prevent production deployment of noindex mistakes.
- [ ] Test rollback and preserve existing URLs; review before production deployment.

### Central SEO module contract

- [ ] Define typed page input: title, description, canonical path, language, index policy, image, authors, dates, content type, breadcrumbs and optional override.
- [ ] Resolve absolute canonical and image URLs against validated production origin; avoid request-host injection.
- [ ] Render metadata server-side in initial HTML; test title suffix and escaping; avoid duplicated tags.
- [ ] Derive sitemap from the same route inventory and index policy; exclude redirects, errors, private and noindex pages.
- [ ] Generate JSON-LD using safe serialization; schema matches content, date semantics, author and publisher.
- [ ] Allow editorial overrides without silently allowing invalid canonical targets.
- [ ] Ensure staging cannot accidentally inherit public production indexing policy.
- [ ] Validate social images, alt text, MIME, dimensions and absolute URLs; use fallback when rendering fails.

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
## Cross-site foundations


### Next actions

- [ ] Capture current deployment versions and Search Console baselines for each domain.
- [ ] Audit raw HTML, headers, canonical URLs, sitemap and robots directives.
- [ ] Fix confirmed indexability and migration defects before redesigning anything.
- [ ] Transfer selected implementation tasks to the execution board; keep these notes as reference.

### Master execution checklist

- [ ] Establish a dated baseline for all three domains.
- [ ] Complete confirmed migration/indexing fixes before URL or branding changes.
- [ ] Implement reusable SEO modules independently where needed; avoid premature shared service.
- [ ] Approve visual directions based on real screenshots and accessibility.
- [ ] Implement metadata, author entities, social images and page-level improvements.
- [ ] Execute site-specific work from TF/MO/AV backlog tables.
- [ ] Measure changes, automate regression checks, record completed evidence.
- [ ] Review optional growth tools separately from committed SEO/branding work.

See [[projects/website-seo-branding/seo-engineering|shared engineering specification]] for verification criteria.
