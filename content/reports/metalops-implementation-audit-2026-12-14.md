---
title: MetalOps — Source Code, Technical SEO and Publishing Architecture Audit (2026-12-14)
type: project
status: growing
tags: [metalops, reports, seo, marketing, architecture]
---

# MetalOps — Source Code, Technical SEO and Publishing Architecture Audit

**Reviewed:** 2026-12-14 · [metalops-dev/web @ 8b6c6c21aecf](https://github.com/metalops-dev/web/commit/8b6c6c21aecf6062ebabddc407aa7757cbfd3196).

**Companion report:** [[reports/metalops-marketing-audit-2026-12-14|MetalOps — Website and Marketing Audit]]. This is a standalone source-grounded follow-up, not a replacement or modification of that report.

## 1. Executive assessment

MetalOps is already a capable static engineering publication. The repository confirms that the original positioning audit is aligned with its product intent: independent infrastructure engineering, practical evidence, operator control and technical learning. Astro + Markdown/MDX + static Nginx delivery are appropriate for a solo author. A CMS, database or new frontend framework would add maintenance rather than fix the main constraints.

The production-intended corpus at this snapshot has **17 article source files, 4 non-draft articles and 13 explicitly marked drafts**. Three non-draft pieces are technical articles and one is an introduction. This reconciles the four articles observed in the initial public-site audit. It does not certify the deployed commit or public traffic. The existing platform already includes substantial search and reader infrastructure: canonical URLs, sitemap/robots generation, structured Article and BreadcrumbList data, social image generation, RSS, author cards, related posts, Substack and Giscus integration, analytics and CI.

The highest priorities are:

1. Correct the PostgreSQL TLS article's connection terminology and server-identity verification guidance. Editorial accuracy is the central product promise.
2. Apply a single publication policy across article routes, tags, RSS and generated social assets. The social-image generator includes drafts even though production article routes exclude them.
3. Align the edge/server cache policy with asset fingerprinting so stable social-image URLs can actually refresh.
4. Extend CI with artifact-level publication and SEO contracts, not another collection of UI features.
5. Build a small evidence-backed writing/projects/lab architecture incrementally, preserving all existing article paths and publishing only populated destinations.

No redesign is recommended. No runtime performance, analytics, revenue, readership or build success claim is made.

## 2. Scope and method

Reviewed the GitHub main tree and selected files at immutable snapshot 8b6c6c21aecf6062ebabddc407aa7757cbfd3196: product and identity documents, static build configuration, content schema and frontmatter for all 17 Markdown/MDX article files, homepage, article route/layout, shared metadata, series/tag implementation, RSS, social image generation, newsletter, comments, footer, 404, Docker/Nginx and CI. Reviewed key excerpts of the TLS, parser and photo-pipeline articles against the companion audit. This is a targeted engineering/marketing audit, not an exhaustive code/security review or an execution of every test.

The original report applied Corey Haines [Marketing Skills](https://github.com/coreyhaines31/marketingskills/tree/main), particularly positioning, copywriting, CRO, content strategy, site architecture, SEO, AI discoverability and analytics. This report uses the same lens, but emphasizes implementation evidence, contracts and acceptance criteria rather than repeating the marketing analysis.

Evidence vocabulary:
- **Implemented**: relevant source exists; deployment and runtime behavior may differ.
- **Confirmed source gap**: a mismatch is directly visible in reviewed code.
- **Risk / validation required**: plausible effect, not a measured incident.
- **Proposed**: decision or future work, not implemented.

No local build, Docker image, test suite, live HTTP crawl, browser/keyboard audit, subscriber signup, comment submission or analytics query was run. No private infrastructure, account IDs, secrets, subscriber data or drafts' substantive unpublished text are reproduced. The source repository is public, but the publication policy is still worth respecting. No website code was changed.

## 3. Source-grounded maturity

| Area | Source assessment | Implication |
| --- | --- | --- |
| Brand and product intent | Strong; consistent product documentation and homepage | Keep existing identity |
| Content pipeline | Typed Markdown/MDX, draft flag, tags, optional series | Extend lightly rather than replace |
| SEO foundation | Canonical, description, OG, Article and breadcrumbs, sitemap/robots integration | Validate output rather than rebuild |
| Reader experience | TOC, navigation, related articles, author, newsletter, theme, reading progress | Refine accessibility and relevance |
| Retention | RSS, Substack outbound CTA, Giscus | Verify real operation, no new newsletter stack |
| Measurement | Shared third-party analytics configuration | Validate events, privacy and environment filtering |
| Publication isolation | Inconsistent between article routes and OG generator | Fix shared policy, assert artifact inventory |
| Architecture expansion | Proposed documents exist, not corresponding live routes | Incrementally publish real evidence |
| Operational delivery | Static build, Nginx, Docker, GitHub Actions | Test cache and status contracts |
| Quality assurance | Build/tests and container build in PR workflow | Add content/SEO/HTTP coverage |
| Runtime and growth outcomes | Unmeasured | No numeric score or traffic forecast |

## 4. Positioning and future architecture

[PRODUCT.md](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/PRODUCT.md) defines experienced practitioners and technical learners as the audience. [metalops-identity-proposal.md](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/metalops-identity-proposal.md) is a coherent proposal for five technical pillars and future sections. It explicitly distinguishes topics (systems, infrastructure, distributed data, reliability, AI infrastructure) from formats (writing, projects, lab, engineering, infra, notes, reading). This is a useful information architecture. Treat it as a proposal rather than a completed portfolio.

[src/pages/index.astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/pages/index.astro) already implements the brand-first headline and operator-control positioning, followed by a five-post chronological list. Keep the headline and motto. The next improvement should be editorial selection: add a small Start Here block pointing to the three actual technical articles, with accurate one-line reader outcomes. A recent-post list alone is weak discovery when publishing is infrequent. Include a low-pressure follow link to RSS/Substack. Do not fill the home page with cards for five pillars when several have no published evidence.

Recommended implementation sequence:
- Retain /blog/ and /blog/{slug}/ as working canonical routes. If adding /writing/, choose one canonical index, link directly to existing articles and redirect or deliberately differentiate the old index. No duplicate copy of every article.
- Introduce /projects/ only when one or more public projects have a real README, status, source/release and demonstrable usage. The existing parser article offers a natural starting point; verify project links and scope.
- Introduce /lab/ when the first reproducible investigation exists, with methods, environment, dataset, results and limitations. A new category is not itself evidence.
- Add /engineering/ for real design decisions or RFCs, not fabricated organizational processes. /infra/ should describe principles and sanitized examples without hostnames, credentials or live operational details.
- Keep private notes in private workspaces; public curated notes and reading lists may be added only when useful and appropriately licensed. Do not ship empty routes for the proposal.

A single Astro collection can support format differentiation initially with an optional type and pillar; keep existing URLs. Separate collections only when schemas or publishing workflows genuinely diverge. Avoid a taxonomy rewrite at four posts. Prefer a small controlled vocabulary and reader-facing curated hubs over treating every keyword as an SEO landing page.

The personal site should remain the author identity and selected professional work; MetalOps should be durable technical evidence; Brain can hold evolving knowledge and reports. Link selectively with correct author/project context rather than cross-publishing identical content.

## 5. Editorial accuracy — P0

### PostgreSQL TLS article

[src/content/blog/securing-postgresql-with-tls-via-traefik.mdx](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/content/blog/securing-postgresql-with-tls-via-traefik.mdx) still contains the terminology mismatch identified in the initial report. It names sslmode=postgres and sslmode=direct, whereas in libpq the negotiation parameter is sslnegotiation (postgres/direct); sslmode controls whether and how TLS and certificate verification are required. Direct negotiation has version and compatibility constraints. Treat driver/server/proxy support as a tested matrix, not a universal property.

The example and recommendation use sslmode=require. This establishes encryption under supported conditions but normally does not establish hostname identity verification (libpq has historical CA-file behavior that is not equivalent to verify-full). Recommend sslmode=verify-full with appropriate trust configuration for identity-verified connections. Test actual certificate chain, hostname and driver-specific semantics before publishing a replacement. The proxy-to-database leg is described as plaintext: call out that trust boundary explicitly and recommend network isolation or encryption of that leg where required. Avoid equating TLS termination with end-to-end encryption.

Revise the article with tested PostgreSQL/libpq and Traefik versions, source references, known limitations, certificate and wrong-host negative tests, failure behavior and a correction note with actual updatedDate. Avoid universal TLS 1.3 claims without measured negotiation. Never expose a live database to test documentation. Use isolated fixtures and non-secret examples. This is an accuracy priority, not an assertion that a live service is vulnerable.

Validation references: [PostgreSQL libpq connection parameters](https://www.postgresql.org/docs/current/libpq-connect.html), [libpq SSL support](https://www.postgresql.org/docs/current/libpq-ssl.html), [Traefik TCP routers](https://doc.traefik.io/traefik/routing/routers/). Verify version-specific behavior against actual installed versions.

### Fail2Ban parser series

[src/content/blog/fail2ban-log-parser-intro.mdx](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/content/blog/fail2ban-log-parser-intro.mdx) advertises a Python bindings guide in description while its body explicitly promises the bindings in Part 2. Correct the metadata to describe what Part 1 actually contains; publish the sequel when tested. The article links GitHub, PyPI and benchmark material. Preserve those links and qualify the throughput comparison with measured environment, corpus, concurrency, build features, exact release/commit, repetitions and caveats. Do not imply a general 2x guarantee. Turn these into a reproducible benchmark entry when the artifacts are ready. A named series with one published part is legitimate, but label continuation as planned.

### Photo pipeline

[src/content/blog/data-engineering-for-photo-editing.mdx](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/content/blog/data-engineering-for-photo-editing.mdx) has an effective real-world architecture story. Make the article and frontmatter accurately distinguish raw decoding, format conversion, EXIF and YAML stages, and state what source formats/inputs have actually been tested. Explain the incremental-workflow invalidation rule: presence of a thumbnail is not necessarily evidence that every derivative and metadata artifact is current. Describe partial failures, changed source files, settings/version invalidation and re-run semantics if verified. Publish a small reproducible sample using authorized images; do not expose personal EXIF location data.

## 6. Content model and publication contract

[src/content.config.ts](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/content.config.ts) validates title, description, dates, optional hero, tags, draft and series. This is a useful start. It defaults draft to false, so a newly created article without the draft field is publication-intended. In the reviewed corpus one actual article relies on that default. A default-public workflow is reasonable for a deliberate publish PR, but can unintentionally publish newly created rough material.

Source findings:
- [src/pages/blog/[...slug].astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/pages/blog/%5B...slug%5D.astro), home, series and tag route filter draft entries in production; development intentionally shows drafts.
- [src/pages/rss.xml.js](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/pages/rss.xml.js) unconditionally excludes drafts.
- [src/pages/og/[...slug].ts](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/pages/og/%5B...slug%5D.ts) queries all posts and uses them for article and tag social-image paths, with no draft filter. This means a production build is intended to generate OG assets containing draft titles/descriptions and draft-only tag names even when the HTML routes are omitted. The exact emitted artifact list has not been built here.
- Public Git history already exposes committed drafts; fixing the generator is not a confidentiality guarantee. Keep embargoed or genuinely private material outside public Git entirely.

P1: centralize publication policy in a reusable helper for all public surfaces, including article/tag/series routes, sitemap expectations, related cards, RSS and OG assets. Preview behavior must be explicit. Make the production artifact build the enforcement boundary. Consider requiring an explicit draft or publication status for newly authored content after normalizing the existing corpus. Validate pubDate and updatedDate order, nonempty title/summary, slug uniqueness and reserved path conflicts. Decide whether scheduled dates are supported; current draft checks alone are not a publication schedule. If scheduling is implemented, use an explicit build-time policy and scheduled rebuilds. Do not silently change historical URLs.

Acceptance: given a synthetic published article, draft and draft-only tag, the production build produces only approved public HTML, RSS entries, sitemap URLs and OG images. Assert against an inventory of dist files, XML and rendered metadata. No real drafts needed in fixtures.

## 7. Technical SEO and social images

[astro.config.mjs](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/astro.config.mjs) configures static output, production site origin, Astro sitemap and robots integrations. [src/components/BaseHead.astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/components/BaseHead.astro) provides canonical pathname, metadata, RSS autodiscovery, OG/Twitter tags and JSON-LD. This confirms the infrastructure exists, resolving the first audit's uncertainty about raw metadata implementation. Do not add a second SEO plugin or hand-authored duplicate sitemap.

### Concrete gaps and validation
- The OG route's static page map covers home, about, archive, series and tags, but not /blog/ or /404/. BaseHead mechanically generates a path-specific OG URL for every page. The blog index therefore references a likely missing /og/blog.png; the 404 page similarly references an unregistered image. Verify built route names, including home /og.png, and add entries or an intentional default image. Use a shared registry rather than maintaining page strings independently. Test image status and actual dimensions; do not assert these URLs return 404 until built/served.
- BaseHead always emits 1200x630 metadata. Ensure custom image dimensions are accurate if custom images are later wired up. BlogPost accepts the article data but does not pass heroImage to BaseHead; choose explicit article social image policy (generated card or approved hero), not accidental fallback. Add descriptive OG image alt and stable site name/author identity as appropriate.
- JSON-LD has Article, dates, author, publisher and main entity. Keep it; validate serialized output and correct types/absolute URLs. Use WebSite for site-level identity, WebPage for appropriate individual non-article pages if expanding markup; don't invent organizational size or additional credentials. Safely serialize embedded JSON including less-than characters; frontmatter is trusted source but build robustness matters.
- 404 should have true HTTP 404 and optionally noindex, rather than relying on template branding. No need to include it in sitemap or require a bespoke social card. Verify actual status from Nginx or edge.
- Current title/description strings should reflect intent and avoid overpromising. For home consider "MetalOps — Independent infrastructure engineering" rather than domain alone. For blog and archive use clear differentiating descriptions. Preserve article titles unless correction warrants change.
- Tag routes are generated from published tags and have generic titles/descriptions. With four articles, most tags may be thin. Keep navigation useful; merge genuine synonyms carefully and consider deliberate noindex for low-value tags after checking search/backlink data. A controlled set of substantive topic hubs is better than dozens of near-empty index pages. Do not remove existing paths blindly.
- Ensure canonical trailing slash conventions match actual Nginx responses, sitemap and internal links. Some links use /blog without slash and others /blog/. Test preferred origin, www/HTTP redirects at the real edge and the correct final path. The repo cannot establish external proxy behavior.
- RSS maps published posts but does not explicitly sort them; verify Astro RSS output ordering or sort before serialization, with a deterministic tie-breaker. Validate canonical URLs, GUID continuity, XML and real reader behavior. Keep existing feed path.

Acceptance: parse every indexable HTML artifact, require one meaningful title/description and one production canonical, validate JSON-LD, compare canonical inventory with sitemap, resolve every internal anchor/OG resource and validate feed XML. Sample public deploy after release. Search Console/field performance remain unknown.

## 8. Article experience, series and retention

[src/layouts/BlogPost.astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/layouts/BlogPost.astro) already has a table of contents, publication/update dates, reading time, tags, author card, related posts, newsletter, comments and chronological navigation. These are positive and should be retained. Avoid expanding feature count at the expense of readable technical material.

Related posts are scored by exact tag overlap and then recency in the article route. With only four pieces, zero-score unrelated articles fill slots. Prefer manual relationships or a minimum relevance threshold, then a clearly labeled latest-writing fallback. Label series navigation separately from chronological previous/next. The series archive sorts by seriesPart but displays index+1, which can mislabel gaps or non-one-based sequences; use actual validated seriesPart. Validate unique positive integer parts, consistent series naming and missing part handling. [src/components/SeriesBanner.astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/components/SeriesBanner.astro) exists for contextual navigation; derive links from the published registry rather than manually promising unpublished parts. Ensure series status and numbering reflect published evidence.

BlogPost hides a duplicate leading MDX H1 with visually-hidden CSS. Remove duplicate headings at authoring/build validation instead; visually hiding text does not necessarily remove it from the accessibility tree. Check TOC against actual headings and duplicate anchors. Reading time counts raw Markdown/MDX tokens, including code/markup; use a parsed prose estimate or label approximate. Test code horizontal scrolling, long command lines, diagrams, alt text, headings, keyboard focus, mobile TOC, light/dark contrast, reduced motion and font loading. These are validation tasks, not claims of current accessibility failure.

[src/components/Newsletter.astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/components/Newsletter.astro) confirms an outbound Substack subscribe CTA on every article (not just the welcome post). Keep it and add RSS as an alternative for technical readers. Confirm destination ownership, successful subscription and publishing workflow using authorized test accounts only. Do not double-publish full duplicate articles with competing canonicals; use excerpts with a link to the primary article or configure canonical attribution where possible. Track outbound newsletter click separately from actual provider-confirmed subscriber count.

[src/components/Comments.astro](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/components/Comments.astro) integrates Giscus lazily, with title-based mapping. Titles may change during correction and create new discussion associations; document stable mapping strategy such as pathname or specific discussion IDs and migrate existing threads carefully if needed. Test actual GitHub Discussions setup, reactions, theme synchronization and keyboard/iframe UX. Consider click-to-load to reduce external requests, but do not remove a working community channel without reason.

## 9. Performance, delivery and reproducibility

Astro static output and Nginx are appropriate. [Dockerfile](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/Dockerfile) builds the site then copies dist into a static server image. [infra/nginx.conf](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/infra/nginx.conf) applies gzip, security headers, cache rules, RSS handling and a custom 404. These are implementation foundations; there is no measured LCP/INP/CLS or real cache evidence.

P1 cache correctness: one-year immutable cache applies broadly to images/CSS/JS by extension and /static/. This is suitable only for content-addressed filenames. Generated /og/...png and public favicon/badge paths are stable across content updates and should not receive immutable year-long caching unless versioned. Social platforms have their own caches too. Separate immutable fingerprinted assets from stable assets; use short freshness/validators or versioned URL for changing social previews. Test deployed response headers and changed-image retrieval after release.

Astro Vite config generates gzip and Brotli sidecars, while Nginx enables dynamic gzip; it does not explicitly configure gzip_static or Brotli serving. Do not count sidecar generation as delivered compression. Check Accept-Encoding and Content-Encoding through actual delivery; either configure supported precompression or remove unnecessary output to simplify image size. Preserve proper Vary. Validate content type for RSS, XML, JS and images.

Nginx add_header inheritance can differ in locations that define their own headers (static and RSS locations). Validate actual response headers per asset/HTML/404 and use explicit shared policy or version-appropriate inheritance where needed. Do not label missing header a verified production vulnerability. Edge TLS/HSTS and proxy behavior are outside the reviewed app. No probing beyond static source.

[src/pages/og/[...slug].ts](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/pages/og/%5B...slug%5D.ts) fetches fonts from CDN URLs with @latest during image generation. Docker and PR CI also install pnpm@latest while dependencies are frozen. Pin compatible package-manager version, maintain reproducible build dependencies and cache or vendor properly licensed font assets if appropriate. Do not distribute fonts through reports. Google Fonts in BaseHead also adds external network dependencies at reader time; self-host licensed fonts or retain a sensible system fallback after measuring privacy/performance tradeoffs.

Use performance budget as acceptance target, not score prediction: lab test representative article with code/diagram and home, compare mobile with third-party embeds on/off, inspect layout shifts and field Core Web Vitals when available (p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1). Static generation can be fast but actual assets/network/third-party behavior matter.

## 10. Analytics, privacy and conversion

[src/config/site.ts](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/config/site.ts) and BaseHead confirm third-party analytics integration, not a missing measurement implementation. No account ID or tracking configuration values are reproduced. Existing code loads the script globally without an evident environment or consent gate in BaseHead. Confirm actual provider behavior (cookies/storage, identifiers, destination, data retention, third-party requests), legal requirements for audience and hosting, and whether deployment previews use the same property. Do not infer a legal violation from a script. Make analytics opt-in or configure privacy-preserving behavior as required, document choices and add a concise privacy/third-party services explanation. Verify theme local storage and Giscus/Google Fonts independently. Do not introduce an additional analytics service merely for marketing metrics.

For a personal engineering publication, reader outcomes matter more than pageview optimization. Primary goals:
- Organic discovery of technical answers (Search Console clicks/impressions by query and page).
- Engaged reading proxy, source/repository clicks and internal series continuation.
- RSS clicks, outbound Substack clicks and provider-confirmed subscriptions separately.
- Reproducibility and corrections: useful feedback, issue reports, successful reproduction where readers voluntarily report it.

Instrument only privacy-appropriate events with article slug, content format, placement and destination category; no email, comment body, raw search strings containing personal data or credentials. Exclude local/preview traffic. Establish a 28-day closed-period baseline and annotate article releases; at low traffic avoid claiming statistical conversion uplift from tiny samples. A small qualitative reader review (can a practitioner find the answer, understand limitations and reproduce the steps?) is more useful than A/B tooling. No metrics were accessed.

## 11. CI and publication QA

[.github/workflows/pr.yaml](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/.github/workflows/pr.yaml) already runs frozen dependency install, Astro build, Vitest and a separate Docker build; [.github/workflows/latest.yaml](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/.github/workflows/latest.yaml) publishes a container on main. Action references are pinned. [src/data/__tests__/pr-workflow.test.js](https://github.com/metalops-dev/web/blob/8b6c6c21aecf6062ebabddc407aa7757cbfd3196/src/data/__tests__/pr-workflow.test.js) tests workflow independence and concurrency. Existing data tests cover reading/now/bookmarks/talks/uses YAML, but the reviewed tree does not show a dedicated rendered SEO/publication test suite. These are positive engineering foundations, not a pass result.

Proposed quality gate (small, repeatable, no external account needed):

| Check | Acceptance |
| --- | --- |
| Type/schema | astro check and build; explicit publication state for new entries; valid unique slugs and date/series metadata |
| Artifact inventory | Published article URLs equal intended production corpus; drafts excluded across all public outputs |
| HTML | Canonical, nonempty unique title/description, correct language, one visible main H1, valid headings |
| Links | Internal route/anchor resolution, OG image existence and dimensions; external link checks advisory with retry |
| Sitemap | XML parse, approved URL set, canonical origin and no private/draft routes |
| RSS | XML parse, published entries only, valid dates and stable URL/GUID |
| Containers | Nginx serves representative article, assets, feed, sitemap, robots and true 404 with expected MIME/cache behavior |
| Accessibility | Automated smoke plus manual keyboard, contrast, mobile code/diagram and reduced motion checks |
| Reproducibility | Pin tool versions, document build inputs and artifact/image digest; no mutable latest-only rollback dependency |

Keep existing parallel CI jobs. Add artifact tests after a single production build and container smoke after image build. Use fixtures with synthetic drafts and intentionally missing OG route to prove checks catch regressions. Do not run ad/analytics calls from tests. Avoid brittle tests that assert article counts forever; derive expected inventory from approved content policy. Use external links as non-blocking unless a critical first-party resource is missing. Record test outputs in implementation PR, not public client data. An implementation release should be traceable to commit and immutable image digest; keep known-good rollback image/config. Current workflow publishes a latest tag; verify deployment independently and add immutable version reference where needed.

## 12. Content architecture and editorial plan

Recommended first public evidence assets:
- Finish the parser series, documenting the Rust/Python interface, packaging and actual performance measurements.
- Correct and supplement TLS guide with an isolated reproducible verification lab.
- Publish one recovery-oriented experiment, such as restore validation using non-sensitive synthetic data, with failure cases and limits.
- Curate one real project page linking code, release, writeup, status and lessons. No unsupported claims of professional employer work or private infrastructure.

The user-facing value is a practitioner learning from methods and failures, not a broad technology news stream. Format suggestions: explanation, practical guide, experiment, engineering decision, project. Add a version/environment/assumptions block, conclusion and reproducibility links as reusable MDX components if used repeatedly. Keep plain prose and code first; do not require every post to use every decorative component. A feasible cadence is one substantial piece per month or a series milestone, with corrections and smaller notes when genuinely useful. This cadence is a proposal, not an obligation or guarantee.

Distribution: share original technical findings in relevant communities, submit reproducible projects or benchmarks with context, link upstream documentation and solicit critique. Do not buy backlinks, mass generate AI posts or build thin landing pages for every tool. The site-wide human-authorship badge is a statement of policy; ensure it accurately reflects actual publication workflow and disclose meaningful assistance when appropriate. Do not imply human verification solely from the badge.

## 13. Prioritized implementation register

| ID | Priority | Task | Acceptance |
| --- | --- | --- | --- |
| MO01 | P0 | Correct TLS article | Verified terminology, certificate/hostname guidance, trust boundary, version/test notes and correction date |
| MO02 | P1 | Central publication policy | No draft HTML/OG/RSS/sitemap or draft-only tag artifacts in production build |
| MO03 | P1 | OG registry and fallback | Every page's advertised image resolves; stable branded home/blog card and deliberate error-page policy |
| MO04 | P1 | Static cache/header contract | Fingerprinted immutable only; stable assets refresh; actual container smoke evidence |
| MO05 | P1 | Artifact CI checks | Canonical, metadata, sitemap/feed, link, draft and 404 assertions pass |
| MO06 | P1 | Parser summary and benchmark context | Metadata matches Part 1; real methods and sequel labeled correctly |
| MO07 | P1 | Curated homepage and reader follow | Start Here links to real work, RSS/Substack choices verified |
| MO08 | P1 | Series and related logic | Valid actual part numbers; no irrelevant unlabeled fallback |
| MO09 | P1 | Measurement and third-party privacy | Authorized baseline, provider/network validation and preview separation |
| MO10 | P2 | Accessibility and mobile review | Actual representative manual + automated results, prioritized corrections |
| MO11 | P2 | Build reproducibility | Pinned pnpm, licensed stable font strategy, immutable release reference |
| MO12 | P2 | Writing/project/lab rollout | Existing URLs preserved; only useful populated pages |
| MO13 | P2 | Editorial cadence and evidence | One reproducible result or completed series increment, actual source links |

P0 = urgent reader-facing correctness; P1 = next release foundation; P2 = follow-on engineering/editorial work. Priorities are judgment, not measured ROI. If drafts contain genuinely private material, treat moving them out of public Git and preventing generated disclosure as immediate P0; this source review does not assert they do.

## 14. Roadmap

Next release: TLS correction, parser description, centralized publication filter and OG fallback, targeted artifact tests. Verify actual cache and response behavior in container. These are small, bounded improvements with clear acceptance, not a redesign.

Next month: curated home, stable series/navigation, privacy and measurement review, test actual RSS/Giscus/Substack and complete one substantive article/experiment. Keep existing theme and route contract.

Months 2–3: introduce a populated projects page and/or a lab entry using the existing Astro architecture, add useful internal links, review actual search/referral data and decide which topic has traction. Add reading/notes only if it complements rather than duplicates Brain.

Months 4–12: iterate on evidence-led technical publishing, restore and reproducibility habits, curate a few substantive topic hubs, and evaluate whether site formats should become separate collections. Do not assume commercial monetization or organizational growth as a goal. Preserve author independence and technical substance.

## 15. Final recommendation and outstanding verification

MetalOps has already built more infrastructure than its current content volume requires. The next return is from correctness, trust, stronger reproducible technical writing and small artifact checks, not a larger web application. Use the proposed architecture to organize actual output rather than designing destinations in anticipation of it.

Unverified: deployed commit, generated dist, actual HTTP redirects/cache/security headers/OG assets, current robots/sitemap/feed contents, Core Web Vitals, accessibility, actual analytics/subscriber/comment operation, CI outcomes and deployment/rollback. All code observations above are pinned to the reviewed source snapshot. No claim that the original marketing PR or site implementation was modified. This separate report is intended for review before opening implementation-specific PRs.

