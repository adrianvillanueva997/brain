---
title: MisCositasYmas — Pre-launch, Marketing and SEO Migration Audit (2026-12-14)
type: project
status: growing
tags:
  - miscositasymas
  - marketing
  - seo
  - migration
  - reports
---

# MisCositasYmas — Pre-launch, Marketing and SEO Migration Audit (2026-12-14)

Full Spanish equivalent: [[reports/miscositasymas-prelaunch-audit-2026-12-14-es|Español]].

**Source review update:** Section 16 contains the subsequent implementation repository review, concrete code findings and revised priorities. Earlier unknowns refer to the original production-only assessment; deployment and runtime tests remain unverified.

## 1. Executive assessment

MisCositasYmas has an established Spanish-language creator identity and a substantial historical archive of handmade projects. The refactor should preserve the archive, photographs, designer attribution and existing discovery paths while making it easier for readers to find a suitable project, understand its provenance and follow the creator. The website is not necessarily an original pattern shop: several representative posts showcase finished pieces made from other designers' patterns. Distinguish inspiration, original tutorials, curated external patterns and commercial recommendations at the data-model and presentation levels.

The production homepage currently lists 291 Amigurumi and 59 Crochet category assignments, plus seven smaller categories. Some sampled entries belong to both major categories, so these counts cannot establish 350 distinct posts. The newest visible homepage entry is dated January 1, 2025, and the following entries February 2024. The site has therefore accumulated a useful evergreen archive but shows a long visible publishing gap, not proof that the creator has stopped creating. Existing view counters and external social links suggest historical engagement, not audited traffic.

Recommendation: launch a faithful, accessible, fast migration on miscositasymas.es first; curate a searchable collection and restore editorial activity second; test voluntary retention and rights-cleared monetization third. Avoid changing the domain, redesigning all content and starting an online shop simultaneously. No revenue, traffic or growth forecast is claimed. Launch readiness is undetermined because staging could not be retrieved.

## 2. Method, scope and evidence

Assessment date: 2026-12-14. Production: https://miscositasymas.es/. Client-declared staging: https://test.adrianvillanueva.com/. Retrieved production home, Amigurumi and Crochet archives, New Year 2025 post, Encanto Amigurumi, Pip the Panda and a crochet hook product page. Search extracts also surfaced Mario Bros, Horóscopo Acuario, Nene León and Hama Beads. Sample-based review, not a complete crawl. Direct staging request returned a retrieval error. Search results for the staging hostname instead contain older Tecnofreak pages, including an earlier template title; these are historical search evidence, not proof that Tecnofreak is currently deployed there. Direct retrieval of production robots.txt, wp-sitemap.xml, sitemap_index.xml, /feed/ and /tienda/ was unsuccessful. A retrieval error does not establish a live HTTP status, missing route or security issue.

Method adapted from [Corey Haines Marketing Skills](https://github.com/coreyhaines31/marketingskills/tree/main): product-marketing, copywriting, CRO, content-strategy, site-architecture, seo-audit and technical/on-page/title references, ai-seo, analytics, marketing-plan and link-building. No claim that every skill or supporting reference was executed. The focus is a pre-launch marketing and SEO migration specification, not a visual audit of an unseen implementation. Business goals, original pattern ownership, current commercial arrangements, hosting/CMS choice, timeline and resources require owner confirmation. No raw HTML, screenshots, mobile interaction tests, Lighthouse, Search Console, backlinks, analytics, merchant reports, CMS exports or server logs. No private information, credentials, comment records or client financial data included in this public Brain report. No website modification, purchase or comment submission performed.

Labels: observed = public evidence; proposed = recommendation; unknown = must be validated; launch gate = condition to satisfy before deployment. A launch gate is not an assertion that the implementation presently fails it.

## 3. Maturity and production/staging comparison

Scores are editorial judgments (1 weak, 3 functional, 5 mature), not performance measurements.

| Area | Production | New implementation |
| --- | --- | --- |
| Creator positioning | 4/5 — distinct identity and subject | Unverified |
| Archive depth | 4/5 — hundreds of category assignments | Inventory parity unverified |
| Editorial recency | 2/5 — newest visible post Jan 2025 | Unverified |
| Discovery/navigation | 3/5 — category pages, chronological pagination | Unverified |
| Content utility | 3/5 — project inspiration and credited patterns, uneven detail | Unverified |
| Product experience | 2/5 — old product copy, unclear purchase journey | Unverified |
| Social distribution foundation | 3/5 — multiple social links | Unverified |
| Localization | 2/5 — mixed interface language in samples | Unverified |
| Technical SEO, mobile and accessibility | Unmeasured | Unmeasured |
| Revenue, traffic and retention | Unmeasured | Unmeasured |

Do not assign a higher score to the new stack solely for being new. The comparison can be completed by capturing the same URL families on both environments with a controlled browser/device and running a deterministic content reconciliation. Use the production evidence as baseline and the acceptance criteria below as target. A side-by-side visual assessment, performance comparison and feature parity check remain outstanding.

## 4. Positioning, audience and market

The creator's warm, imaginative voice is a defensible asset. Keep the personal brand rather than replacing it with generic craft-store language. The public description promises inspiration and easy-to-follow crochet projects. Clarify which pieces contain instructions and which link to third-party patterns. A more accurate promise is a personal crochet and amigurumi collection, with inspiration, project notes and clearly identified pattern sources.

Audience hypotheses:
- Beginners: want understandable terms, material lists, stitch basics, difficulty and a legitimate starting pattern.
- Intermediate makers: want inspiration, accurate source links, yarn/hook choices, adaptations and finishing tips.
- Seasonal gift makers: want ideas by occasion, effort and recipient, plus safety considerations where relevant.
- Existing followers: want new work, the creator's process and access to older collections.

Suggested Spanish positioning: “Amigurumi y crochet con cariño. Descubre mis proyectos, ideas para tus próximas creaciones y los patrones que me inspiran.” If the creator actually publishes original step-by-step tutorials, add that as a separate promise. Do not label a showcase a free pattern simply to capture a query.

Reference sites for editorial comparison, not measured competitors: [Amigurumi.com](https://www.amigurumi.com/), [Ravelry](https://www.ravelry.com/) and [We Are Knitters](https://www.weareknitters.com/). Compare Spanish search results for actual queries before commissioning content. Pattern platforms provide searchable catalogs; maker brands provide creator authority; large inspiration sites offer breadth. MisCositasYmas can differentiate through personal photography, honest notes about making each piece, trustworthy designer credits and a curated Spanish-language experience. Validate audience geography, goals and interest in buying before planning a shop. The .es domain and Spanish copy suggest Spain as a reasonable initial hypothesis, not a measured audience profile.

## 5. Page-by-page production review

### Homepage
Observed: recent-post feed, author introduction, category counts, social links and an empty-cart shell. The most prominent current item is a dated celebration, not a evergreen entry point. The home extraction does not establish visual layout or complete navigation. Keep recent work, but feature a curated collection independent of date. Proposed H1: “Amigurumi y crochet: ideas para crear con cariño”; supporting text from positioning; primary CTA “Explorar mis proyectos”; secondary “Empezar con amigurumi” only when a useful beginner guide exists. Keep creator identity visible and add seasonal collections that are genuine populated pages. Remove generic cart UI if direct checkout is not offered. Update copyright display if appropriate; do not alter original post dates.

### Amigurumi /category/amigurumi/
The category lists 11 entries on the sampled first page and an older-post link. It is an important existing discovery route. Preserve this URL or one-to-one redirect to a dedicated amigurumi hub. Add a short explanation, selected favorites and clear filters by theme, content type and skill level only where reliable metadata exists. Separate project showcases from instructions. Keep chronological pagination crawlable even if a new infinite scroll interface is added. Test deep pages, next/previous and stable ordering.

### Crochet /category/crochet/
The sampled page includes pincushions, wall hangings, blankets, scarves and seasonal projects, with overlap with Amigurumi. Preserve multi-category assignment and canonical article identity. Use a curated crochet hub with practical subtopics rather than an unrelated duplicate article corpus. Do not sum category counts as unique posts. Existing rare categories can stay navigable under “Otras manualidades” without thin SEO hubs until useful.

### New Year 2025
A short dated showcase credits an external snake pattern. Its URL includes percent-encoded emoji. Preserve exact incoming encoded path; do not assume a clean new ASCII slug will resolve old pins or search links. If changing slug, add explicit mapping, test encoding normalization and keep original date. Link the named designer's stable original source when verified, and do not reproduce instructions without permission. Keep festive context rather than converting old greeting into a fake current tutorial.

### Encanto Amigurumi and Pip the Panda
The collection and individual project posts credit external designers via shortened links, with previous/next navigation. Distinguish aggregate collection vs individual make. Expand with actual yarn, hook, modifications, difficulty observations and photographs only when creator confirms. Verify redirects behind shortened links and replace with stable legitimate designer source where possible. Label CTA “Ver patrón de la diseñadora” instead of “Descargar mi patrón.” If unavailable, mark unavailable rather than linking unauthorized mirrors. The panda post also contains image references to external Google/Facebook hosts; audit all media ownership and dependence before migration. The sampled comment checkbox text is in English; translate the complete interface and use accessible labels.

### Historical Mario Bros, Horóscopo Acuario and Hama Beads
Older indexed examples show credited third-party patterns, a yarn reference and legacy galleries. These are useful migration fixtures because they include multiple creators, kit provenance, mixed authorship/date metadata and image-heavy content. Verify attribution, original dates, author field, gallery order, and source links. Character-based projects can involve third-party intellectual property; do not assume permission to sell a pattern, kit or finished licensed character item.

### Product page
The crochet-hook product page contains a generic purchase button, supplier-style description, duplicate copy, related prices and zero reviews. Cart and filters are present in extraction, but purchase destination and actual checkout model are unknown. Audit every existing product route and determine if it is affiliate, direct sale, external shop link, discontinued or obsolete. Preserve valuable URLs where relevant. Rewrite recommendations in the creator's voice with use case, sizes, material and limitations; state whether actually used. Avoid unverifiable quality guarantees or invented reviews. Do not migrate old prices blindly. If the store is dormant, retain useful recommendations or appropriate redirects rather than launching broken checkout. No assumption that Amazon affiliation currently exists.

### Creator, contact, policy and shared elements
The author introduction and social links appear across sampled pages. Preserve the visible creator name with permission, consider a dedicated “Sobre mí” page explaining experience, process, pattern attribution and contact. Verify all social profiles, including old Twitter links, without assuming active posting. Find actual contact, shop and legal routes from CMS exports rather than inventing their current URLs. The sampled comments collect name/email and optional website; migrate public comments only if legally appropriate, preserve dates and moderation state, exclude private fields from public APIs. Translate all labels, validate error states and update footer policies. If comments cannot be maintained safely, discuss read-only preservation rather than silently losing historical comments.

## 6. Proposed information architecture and data model

Primary navigation: Inicio, Amigurumi, Crochet, Guías, Sobre mí. Add “Materiales recomendados” only if the commercial model is confirmed; add “Patrones” only if a meaningful rights-cleared pattern collection exists. Secondary: collections, other crafts, archive, contact, social and policies. Existing posts should keep their root slugs wherever possible. Hubs may reuse category paths. Do not create empty filter combinations as indexable landing pages.

Proposed content model (stack-agnostic):

| Entity / field | Purpose |
| --- | --- |
| Project ID, legacy ID and slug aliases | Immutable identity, deterministic migration |
| Title, summary, body, locale, status | Editorial display, language and publication |
| published_at, updated_at, imported_at | Preserve history; distinguish edits/import |
| Author and creator attribution | Site author vs original designer |
| Content kind | Showcase, original tutorial, external pattern, collection, news |
| Source URL, designer, licence/permission state | Rights-aware discovery and link maintenance |
| Difficulty, hook, yarn, materials, size | Optional structured facts; unknown allowed |
| Categories, themes and tags | Many-to-many taxonomy; stable aliases |
| Media ID, source, licence, alt, caption, position | Image rights, accessibility, reproducibility |
| Product ID, destination, model, price source and checked_at | Optional commercial module, never fabricate |
| Canonical URL, redirect aliases, SEO metadata | Deterministic routing and search parity |
| Comment public fields and moderation | Only permitted public data; private records isolated |

Use a nullable field rather than inventing a beginner label or a material quantity. Store a separate original-pattern ownership/permission decision; do not infer from author. Provide creator-friendly CMS workflows: upload photo and alt, select project type, credit designer, preview, edit and schedule. Validate URL uniqueness and prevent accidental duplicate publications. Support backup/export and media portability. Add a preview mode behind access controls; do not leak drafts. Build the smallest sustainable system, not a marketplace engine before demand.

## 7. Migration and staging isolation

### P0: shared staging hostname
Historical indexed results for test.adrianvillanueva.com relate to Tecnofreak. Verify current host routing and separate deployment, data stores, object storage, cookies, analytics, environment variables and branding between projects. Do not expose real customer/comment data or admin surfaces. Prefer authenticated staging; if public review is explicitly necessary, use noindex response headers or meta and keep it out of public sitemaps and links. robots.txt alone is not an index-removal or access-control mechanism. For previously indexed test URLs, check their actual response; serve appropriate 404/410 for retired content, or use temporary Search Console removals plus durable noindex/access controls as appropriate. Do not redirect unrelated Tecnofreak paths to craft pages. If old Tecnofreak staging URLs have genuine equivalents, handle separately with owner approval. Never redirect the production craft domain to the test hostname as a permanent destination. Verify production host canonicals, assets, Open Graph and sitemaps do not leak the test host.

### Preserve URLs
Assume the production domain stays miscositasymas.es. This is a same-domain refactor, not a domain change. Keep old paths for all retained posts where feasible. Export old CMS/database permalink inventory, sitemap, indexed landing pages, internal links, media attachment paths, RSS, product categories, tag archives, author pages, pagination, and external backlinks/social pins if available. Store private exports outside public Brain. Map one-to-one by legacy content ID. Do not rely on slugification of titles. For changes, issue direct 301/308 redirects; for intentionally removed pages without replacement, true 404/410. Never blanket redirect to home. Keep redirects long-term and update internal links to final destinations. No Search Console Change of Address when domain remains unchanged.

### Representative URL contract
These are observed legacy paths, not claims of current new routing. Test old path against staging with authorized access, then production after cutover.

| Legacy path | Expected target / check |
| --- | --- |
| / | Production home, indexable after launch |
| /category/amigurumi/ | Same path or equivalent populated hub |
| /category/crochet/ | Same path or equivalent hub |
| /pip-the-panda/ | Same project, designer credit and media |
| /encanto-amigurumi-boopsie-pip-y-graham/ | Same collection and links |
| /%F0%9F%8E%86%F0%9F%90%BE-feliz-ano-nuevo-2025-%F0%9F%8E%89%E2%9C%A8/ | Exact encoded legacy path or one-hop mapping |
| /mario-bros/ | Same showcase and creator attribution |
| /horoscopo-acuario/ | Same historical project and date |
| /hama-beads/ | Same gallery and order |
| /producto/cle-de-tous-9-agujas-de-ganchillo-del-aluminio-con-mango-tpr/ | Relevant retained product or explicit disposition |

Additionally export real older-post links, attachment paths, query variants and product categories; do not guess route syntax. Test slash/no-slash, HTTP/HTTPS, www/non-www, percent encoding and Unicode, canonical tags, query preservation when relevant, and unknown paths returning true 404. Test the final status and destination, not only the first redirect.

### Deterministic migration
1. Snapshot original records/media with restore-tested backup; record export version and counts grouped by published/draft/private type.
2. Transform via versioned, repeatable import keyed by legacy ID; preserve content, dates, taxonomy, author mapping and HTML entities; sanitize unsafe markup without stripping useful tables or captions.
3. Import images with ownership confirmation; preserve or map referenced URLs, image dimensions, alt/caption/order; use byte hashes to detect missing/corrupted files. Avoid hotlink reliance where rights permit local storage.
4. Reconcile unique published posts and products, category assignments separately, media references, and approved public comments. Counts alone are insufficient: compare normalized text, links and image references per ID. Review intentional differences.
5. Re-run import to verify idempotency; test collision cases, partial failure and rollback. Freeze editorial writes briefly or synchronize delta since snapshot; never overwrite new creator edits blindly.
6. Maintain redirect manifest as version-controlled data with old_path, canonical_target, disposition, legacy_id, reason, test_status and owner. Private source data stays private.
7. On production cutover, restore correct indexability only on production; keep staging protected. Capture a release tag, rollback image/config and database/media restore plan. Do not restore stale backups over new orders/comments without reconciliation.

The appropriate architecture depends on actual CMS/hosting; no stack-specific implementation is assumed.

## 8. Technical SEO, UX and accessibility

| Check | Current evidence | Required verification |
| --- | --- | --- |
| Public HTML | Home, two archives, sampled posts/product retrieved | Full canonical inventory and HTTP statuses |
| Staging | Retrieval failed; historical unrelated index results | Authorized real browser, access policy and host isolation |
| Robots/sitemap/feed | Tool failures | Actual HTTP, XML and rules; no blanket block in production |
| Canonical/meta robots | Unknown | Self-canonical retained indexable pages; explicit exceptions |
| Titles/descriptions | Decorative brand title and post headings extracted | Unique descriptive metadata, accurate Spanish search intent |
| Pagination | Older-post links observed | Crawlable hrefs, stable pages, no page-one canonical blanket |
| Images | Image placeholders and external links | Alt, rights, dimensions, responsive variants, no missing assets |
| Structured data | Unknown | Accurate BlogPosting/Article, BreadcrumbList, Person/Organization |
| Performance | Unmeasured | Lab mobile/desktop plus field p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 if available |
| Accessibility | Mixed English/Spanish label observed | WCAG 2.2 AA target; keyboard, contrast, focus, forms, zoom |
| Commerce | Old product UI and cart observed | Actual sales model, functional destination or remove unused flow |
| HTTPS/errors | Unknown | Correct cert, preferred host, one hop, no mixed content, true 404 |

Prioritize image performance: generate responsive srcset and sizes, AVIF/WebP where supported with fallback, explicit dimensions, sensible compression for stitch detail, lazy-load offscreen images rather than LCP image. Do not replace high-quality craft photographs with synthetic examples; use authentic media and preserve original files. Add descriptive alt for meaningful craft images, empty alt for decorative icons, avoid keyword-stuffed alt. Ensure gallery controls accessible with keyboard, touch and screen reader; avoid layout shift. Test 320px viewport, zoom to 200%, reduced motion, focus order, form errors, readable pattern tables and text not embedded solely in pictures. Provide captions and transcripts for original tutorials where practical.

For SEO, proposed titles:
- Home: “MisCositasYmas — Amigurumi, crochet e inspiración”
- Amigurumi: “Proyectos de amigurumi e ideas de ganchillo | MisCositasYmas”
- Crochet: “Proyectos de crochet y manualidades | MisCositasYmas”
- Pip showcase: “Pip el panda: proyecto de amigurumi y patrón original”
- Collection: “Amigurumis de San Valentín: conejo, panda y gato”

Titles are proposed, not verified existing tags. “Patrón original” must clearly refer to the credited external designer, not a claim of ownership; safer wording “Pip el panda: mi proyecto de amigurumi” if ambiguity persists. Use unique descriptions explaining actual page type. Keep one clear main heading and logical sections. Use accurate social preview images, canonical production links and Spanish lang attribute. Validate structured data on rendered pages; do not encode fake ratings, prices, recipes or unsupported rich-result eligibility. HowTo markup is not a guarantee of Google rich results. Test actual XML and structured data. If a page is intentionally noindexed, let crawlers see the directive unless protected by auth.

Before launch run crawl comparison, Lighthouse mobile/desktop, manual accessibility and real device tests; record settings and raw outputs privately. No claimed improvement in speed or SEO until measured.

## 9. Editorial strategy and content rights

Organize the archive around actual reader jobs, not only publication dates. Use four distinct templates:
1. My make/showcase: finished photo, original designer/source, materials actually used, modifications, what was learned, related makes.
2. Original tutorial/pattern: only where ownership/permission is documented; tested instructions, abbreviations, materials, dimensions, difficulty, step sequence, photos, corrections and license.
3. Curated external pattern: link to legitimate source, free/paid status checked at date, language, compatibility/skill observations, no reproduction of protected instructions.
4. Collection: editorial introduction and genuine links to individual projects; no thin automatically generated pages.

Never relabel third-party work as the creator's own pattern. Credit alone does not grant reproduction, translation, redistribution or commercial rights. Review licenses for patterns, photographs, magazine kits, character designs, fonts and imported product images. Obtain consent before publishing reader submissions. Do not reproduce copyrighted patterns from magazines or social posts. For character merchandise and finished pieces, verify rights and applicable law before commercial use. For safety-sensitive projects intended for infants or children, do not promise safety merely because yarn or safety eyes are marketed as safe; distinguish decorative objects from toys and obtain appropriate product compliance advice before selling.

Proposed topic plan (search hypotheses, no volume measured):

| Priority | Asset | Original contribution |
| --- | --- | --- |
| P0 | Curate existing amigurumi showcase inventory | Accurate source links, types and provenance |
| P1 | Beginner amigurumi glossary | Creator-tested explanations and photos of stitches |
| P1 | Yarn and hook selection guide | Actual swatches, size comparisons and tradeoffs |
| P1 | Animals collection | Existing works, designer sources and real material notes |
| P1 | Valentine's crochet ideas | Curated existing rabbit/panda/cat and heart projects |
| P2 | Finishing and sewing pieces | Original step photos if creator can produce them |
| P2 | Christmas/Halloween collections | Seasonal archive linked and refreshed in advance |
| P2 | Original pattern pilot | Tested rights-cleared pattern and reader feedback |
| P3 | English translation pilot | Human-reviewed one or two proven pages with permission |

Before writing, inspect actual Spanish search results; document one information gain, such as original photos, a clearer distinction, tested stitch comparison or Spanish terminology. Do not create hundreds of generated near-duplicate animal pages. Preserve personal storytelling while adding useful factual notes. Refresh old source links and captions without changing original publication dates. Proposed cadence after launch: one substantial guide or make every 2–4 weeks, one archive refresh per week if capacity allows. The creator's time is a constraint to confirm, not a commitment.

## 10. Conversion, monetization and privacy

The primary conversion before commercial validation is finding a relevant project and accessing a legitimate pattern source or following the creator. Proposed flow: discovery via search/Pinterest → project or collection → actual source or related project → optional follow/subscription. On a showcase, a link to the credited designer is more valuable than a misleading download button. Keep social follow optional, avoid intrusive popups and forced email gates. Test reader tasks with five consenting makers: find a suitable project, determine whether instructions are included, find the designer, and locate materials. Observe errors, do not infer statistically significant uplift.

Revenue options are hypotheses, not the current business model:
- Affiliate recommendations for yarn, hooks, stuffing and books actually relevant to projects. Verify merchant agreement, image/content rights, permitted price/availability sources and disclosure; use rel=sponsored, avoid stale manually copied prices. If price provenance is not verified, use “Consultar precio” without amount.
- Own PDF patterns only for original or appropriately licensed designs. Pilot one pattern with independent test crocheters, corrections policy, rights, accessible PDF and accurate preview. Validate interest before building custom checkout.
- Direct physical product sales only with approved product, shipping, returns, stock, tax and relevant safety compliance. Do not assume an empty cart establishes a shop.
- Ads later if traffic and owner goals justify them; measure readability and page performance, avoid heavy scripts.
- Sponsorships or collaborations with transparent disclosure and editorial independence.

Recommended order: clarify existing product model and retire broken flows; build useful free discovery and retention; test a small rights-cleared offer or affiliate guide; expand only from actual economics. Do not forecast revenue or build payment/subscription infrastructure until requirements are approved.

For direct digital sales in applicable EU/Spanish context, review seller identification, terms, price/tax disclosure, privacy, withdrawal rights and digital-content consent with qualified counsel. Physical handmade toys may trigger product safety and labeling obligations; no legal conclusion from public samples. For comments, newsletter, analytics and embedded social scripts, inventory actual personal data/cookies, responsible party, lawful basis, retention, vendors, notices, rights requests and consent/rejection behavior with counsel and [AEPD](https://www.aepd.es/) guidance. Do not copy live subscriber/comment email data into publicly accessible staging or Brain. Use synthetic test data. Avoid tracking personal details or content from contact forms. Legal and commercial checks require owner authorization and verification.

## 11. Distribution, social and link strategy

Existing links include Pinterest, Instagram, Facebook and Twitter. Their account activity, follower counts, reach and attribution are unknown. Prioritize Pinterest as a plausible visual discovery experiment for evergreen craft content; verify actual account access, historical pin destinations and analytics. Claim the production site only through authorized account access. Update or preserve old pin destination URLs through redirect coverage. Use authentic finished-project and process photographs, vertical mobile-friendly pins, concise Spanish descriptions and canonical links to relevant project pages. Do not reuse third-party pattern images without rights. Organize boards by animals, beginner crochet, seasonal gifts, blankets and other populated themes. Start with 2–4 original pins weekly if sustainable, then compare saves, outbound clicks and engaged landing visits. Do not confuse saves with site traffic. Official Pinterest guidance emphasizes mobile visuals and relevant context; results are not guaranteed.

Instagram can reinforce creator identity and process via finished-work photos, progress, stories or short videos with consent. Link directly to corresponding collection through an intentional profile link; avoid automatically copying all channels. Facebook and existing communities can maintain relationships if active. Do not introduce another social platform until existing channels are maintainable. Community participation should be helpful and respect rules; credit collaborators and request links only where useful.

Link earning assets: original beginner photo glossary, yarn swatch guide, properly licensed printable checklist and well-curated seasonal collections. Link to designer sources rather than demanding reciprocal links. Avoid paid ranking links, mass directories and AI-generated comments. Compare actual referring domains/target pages before outreach. Retention: optional email digest with consent and unsubscribe if creator can sustain it; RSS preserved if previously offered. No newsletter is necessary for launch.

## 12. International SEO and AI discovery

The website is Spanish-first. Mixed English project names may be legitimate names from designers; preserve them while adding Spanish descriptive context. Translate UI strings, dates and currency formatting; distinguish crochet/ganchillo and localized stitch terminology. English report is not a reason to duplicate the entire site. Validate audience data, demand and creator capacity first. If an English pilot is approved, use distinct stable URLs, human-reviewed text, explicit language selection and reciprocal hreflang including self-references; each translated version normally self-canonical, not canonicalized to Spanish solely due to translation. Avoid automatic IP redirects and partial mixed-language pages. Translate third-party patterns only with permission.

AI discovery: accurate project identity and credited designer, original photo and factual materials, clear difference between showcase and tutorial, concise summary and source link. Use semantic headings and structured data that matches visible facts. Do not add fabricated FAQ or fake original pattern instructions to win citations. llms.txt is optional, not a proven requirement. Maintain consistent brand/author and canonical URLs across social profiles. Quarterly exploratory prompts in Spanish (“ideas de amigurumi de San Valentín”, “cómo elegir aguja para amigurumi”) can reveal whether answers cite useful pages, but cannot establish broad visibility. Check source attribution and hallucinated ownership in sampled results.

## 13. Analytics and post-launch monitoring

Before cutover obtain client-authorized Search Console exports, analytics if installed, actual historic URL and social data; retain privately. Capture 28-day and prior comparable windows plus year-over-year where seasonal data exists. Displayed view counts are not equivalent to current unique visitors. Annotate launch date, content edits, campaigns and seasonal events; compare like-for-like pages using legacy-to-new map.

| Metric | Definition / use |
| --- | --- |
| Content parity | Matched retained public IDs / expected retained IDs, separately media and comments |
| Redirect integrity | Correct mapped responses / tested expected redirects |
| Indexed URL coverage | Intended canonical inventory compared with Search Console evidence |
| Organic clicks/impressions | Same closed windows by URL/query; identify migration impact |
| Broken links/media | Count by criticality, template and path |
| Engaged project reading | Defined active reading proxy; not satisfaction |
| Pattern source click rate | Eligible sessions with legitimate source click / eligible sessions |
| Related project click rate | Eligible sessions with related click / eligible sessions |
| Social referral visits | Actual attributed sessions and engagement |
| Confirmed subscriptions | Provider-confirmed if newsletter exists; no inferred opt-ins |
| Commercial results | Merchant-reported or actual orders/net revenue only if relevant |

Optional privacy-conscious events: project_view, project_engaged, related_click, pattern_source_click, material_click, search_no_results, newsletter_confirmed, checkout_complete only if verified. Properties: canonical ID, project type, theme, destination category, placement, consent state. No email, comment text, private identifiers or unnecessary full URLs. QA duplicate events, exclude test traffic, separate staging property. No paid campaign before valid conversion measurement. Review GSC daily initially for crawl errors, weekly for pages and search clicks, monthly for content/retention. Set alerts from baseline, not arbitrary guaranteed growth. Example proposed incident trigger: critical URLs returning non-expected status or sustained 5xx spike relative to baseline; triage immediately. A decline in organic traffic alone is not necessarily reason to roll back because indexing can fluctuate; examine matched URLs and technical evidence.

## 14. Pre-launch acceptance and operational cutover

All gates are proposed requirements, currently pending unless independently verified by the developer/client. Record owner, evidence link, run date and result in a private launch checklist. No launch-readiness certification in this report.

| Gate | Acceptance | Severity |
| --- | --- | --- |
| G01 Staging isolation | Auth/noindex as intended, no cross-project content or real private data, test not canonical | Blocker |
| G02 Backups and rollback | Successful restore of DB/media/config, tested traffic switch and rollback | Blocker |
| G03 Published content parity | 100% expected retained IDs matched, all deviations approved | Blocker |
| G04 URL parity | All known priority and retained legacy paths tested; direct mappings; intentional removals documented | Blocker |
| G05 Media and credit parity | No unresolved missing critical media/credits; legal exceptions approved | Blocker |
| G06 Production indexability | Correct host, robots, canonical, sitemap, no staging leakage | Blocker |
| G07 Privacy/security | No private records exposed; access controls, consent and moderation verified | Blocker |
| G08 Reader journeys | Home → hub → project → source; filters/pagination, navigation, mobile and keyboard work | High |
| G09 Commercial flow | If offered, end-to-end authorized sandbox test, disclosure and price/source checks; otherwise remove inactive cart | Blocker if commerce enabled |
| G10 Performance/accessibility | Lab and manual tests; agreed budgets; critical accessibility defects corrected | High |
| G11 Editorial operation | Creator can publish/update/credit/preview, backup/export tested | High |
| G12 Measurement | Production Search Console and optional consented analytics configured; staging separated | High |
| G13 Post-cutover smoke | Critical URLs, source links, 404, headers, media and forms retested on production | Blocker |

Suggested sequence: baseline and inventory; staging parity; dry-run migration; user acceptance; agreed change window; freeze or sync edits; deploy to production domain; activate redirects and correct indexing; smoke test and monitor; rollback only for defined technical failures. Protect old hosting until restore and redirect behavior validated. If rollback needed, reconcile any new writes and preserve URL behavior. Keep redirects available after old host retirement.

Launch no-go examples: unprotected staging with private data, wrong canonical host or sitewide noindex on production, widespread missing posts/images, broken top landing pages, restore failure, misleading or broken live purchase flow, critical accessibility or security issue. Do not delay safe migration indefinitely for optional newsletter, internationalization, new design features or SEO experiments.

## 15. Roadmap and implementation register

Pre-launch: protect staging, inventory, rights review, redirect manifest, migration rehearsal, templates, baseline and acceptance tests. Scope optional monetization out unless needed for existing live commitments. No release date assumed.

First 14 days after release: monitor errors and indexability, reconcile new writes, correct source/media failures, inspect priority landing pages and verify analytics if installed. Keep creator workflow simple. Days 15–30: curate two topic hubs and update high-value existing posts using real data. Establish Pinterest baseline and review user tasks. Days 31–60: one beginner guide and one seasonal collection, material recommendation pilot if approved. Days 61–90: review matched traffic and engagement, decide newsletter or original PDF pilot only if demand, rights and capacity support it. Months 4–12: maintain archive and content clusters; quarterly rights, links, accessibility and commercial reviews; deepen proven formats before translating or adding commerce.

| ID | Priority | Action | Acceptance |
| --- | --- | --- | --- |
| M01 | P0 | Isolate staging and clean historical index | Actual host/access/noindex verified; retired URLs treated appropriately |
| M02 | P0 | Export and reconcile unique legacy records | ID manifest and approved differences |
| M03 | P0 | Preserve old paths and media | Redirect/canonical tests including encoded URL |
| M04 | P0 | Rights and source attribution | Types/designer/license documented; no unauthorized copies |
| M05 | P0 | Restore and cutover rehearsal | Test restore and rollback documented |
| M06 | P0 | Indexing/SEO parity | Production headers, sitemap and robots verified |
| M07 | P0 | Confirm commerce/privacy model | Live flows compliant and tested or intentionally disabled |
| M08 | P1 | Curate home and two populated hubs | Clear reader task success |
| M09 | P1 | Accessible responsive project templates | Manual + lab evidence, critical fixes |
| M10 | P1 | Creator-friendly editing workflow | Actual user acceptance, no accidental publication |
| M11 | P1 | Verify external source/media links | Legitimate reachable sources or marked unavailable |
| M12 | P1 | Measurement baseline and monitoring | Closed-window data and documented incident thresholds |
| M13 | P2 | Pinterest and content pilot | Original assets and actual referral evidence |
| M14 | P2 | Newsletter/affiliate/original PDF validation | Owner approval, rights, consent, measured interest |
| M15 | P3 | Internationalization pilot | Demand and human-reviewed content proven |

P0 = migration/release risk; P1 = core reader/editorial value; P2 = growth after foundation; P3 = optional expansion. Estimate effort with engineering and creator after inventory. The report is not a commitment to build all features.

## 16. Sources, open questions and conclusion

Owner decisions needed: final domain and actual launch scope; whether old store is direct, affiliate or dormant; which patterns/photos are owned or licensed; whether comments and subscriptions should migrate; authorized staging review and analytics; creator publishing capacity and desired commercial goals. Private client annex may contain inventory, screenshots, server test outputs and commercial baseline; do not put these in public Brain.

Outstanding technical review: actual staging rendering and source code, full URL/asset inventory, raw HTTP metadata, robots/sitemap/RSS, actual purchase destination, responsive UI, performance, accessibility, data integrity and Search Console. No tests claimed as passed. Compare production and staging once accessible with identical fixtures, viewports and data. Document differences and get creator acceptance. Do not run unauthorized admin/security probes.

Final recommendation: treat the refactor as a preservation-and-discovery project before a growth project. The historical photographs, personal voice and original designer relationships are valuable. A beautiful new site that loses indexed URLs, breaks images or misrepresents pattern ownership is a regression. A faithful, accessible migration with clear project types creates the foundation for later sustainable discovery, community and optional revenue.

### Public sources and validation references

- [Production home / Portada](https://miscositasymas.es/)
- [Amigurumi archive](https://miscositasymas.es/category/amigurumi/)
- [Crochet archive](https://miscositasymas.es/category/crochet/)
- [Pip the Panda](https://miscositasymas.es/pip-the-panda/)
- [Encanto Amigurumi](https://miscositasymas.es/encanto-amigurumi-boopsie-pip-y-graham/)
- [New Year 2025 / Año Nuevo](https://miscositasymas.es/%F0%9F%8E%86%F0%9F%90%BE-feliz-ano-nuevo-2025-%F0%9F%8E%89%E2%9C%A8/)
- [Mario Bros](https://miscositasymas.es/mario-bros/), [Horóscopo Acuario](https://miscositasymas.es/horoscopo-acuario/), [Hama Beads](https://miscositasymas.es/hama-beads/) (indexed examples)
- [Crochet hooks / Agujas](https://miscositasymas.es/producto/cle-de-tous-9-agujas-de-ganchillo-del-aluminio-con-mango-tpr/)
- Staging / pruebas: https://test.adrianvillanueva.com/ (retrieval unsuccessful; historical results related to another project)
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills/tree/main)
- [Google site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Google hosting change without URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-no-url-changes)
- [Google robots meta and X-Robots-Tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)
- [Google localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Google outbound link qualification](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links)
- [Pinterest creative fundamentals](https://create.pinterest.com/fundamentals/)
- [Pinterest DIY content guidance](https://create.pinterest.com/blog/diy-content-ideas-examples/)
- [Web Vitals](https://web.dev/articles/vitals)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [AEPD](https://www.aepd.es/)


## 16. Implementation review — source-grounded addendum

**Reviewed snapshot:** [97ae1e99afd7](https://github.com/metalops-dev/miscositasymas.es/commit/97ae1e99afd71553b66bb49f66c1a58838d5ece0) on main, 2026-12-14. The public implementation repository was supplied after the original production assessment. This section supersedes the earlier statement that implementation details were entirely unknown. It does not supersede the limitation that the deployed staging website was inaccessible; no build, database migration, test suite or real-browser audit was run. Source observations are not proof of deployment, data parity or successful execution. This is a targeted review of marketing, content discovery, migration and launch behavior, not a comprehensive security audit.

### 16.1 Product direction and what is already implemented

[PRODUCT.md](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/PRODUCT.md) explicitly defines a Spanish-language personal craft archive for inspiration, preserving blog content, images and URLs. This confirms the gallery-first interpretation of the public site and makes commerce a separate optional decision, not a launch requirement. [DESIGN.md](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/DESIGN.md) describes a tactile handmade notebook with pastel tones, plum text and craft imagery. Preserve that identity; a generic shop redesign would be a step backwards. Source/docs cannot establish actual contrast, responsive behavior or perceived polish.

Stack: Next.js App Router, Payload CMS, PostgreSQL, Lexical rich text, Sharp/media variants, React and Docker standalone output. There is an explicit Works collection, separate Posts and Pages, categories, tags, media, drafts, authentication-based write access, redirect/SEO/search plugins and tests. The new architecture is more aligned with creator discovery than the old shop/blog shell. Do not replace it with a second platform. Actual deployed versions/configuration are unknown.

| Area | Source-backed status |
| --- | --- |
| Gallery homepage | Implemented: seven recent published works, primary archive link, category links and empty state |
| Archive | Implemented: server-rendered initial batch, category filters, total count, random work button, infinite loading and state restoration |
| Project detail | Implemented: root slug, hero, gallery, rich text, Spanish date, share and RSS |
| WordPress import | Implemented: exported posts → Works, taxonomy mapping, image upload, gallery and dry run |
| SEO metadata | Partial: Spanish root layout, but template branding and incomplete work-specific metadata |
| Sitemap | Partial: Posts and Pages routes; Works not included in reviewed generators |
| Search | Partial: existing plugin searches Posts, not Works; template English labels |
| About/contact | Placeholder routes, not completed content |
| Commerce/comments | No dedicated product or comment collection in reviewed Payload configuration; legacy disposition undecided |
| Backup/CI | Scripts and tests exist; actual backup restore and passing workflow not verified |

### 16.2 Homepage, navigation and discovery

[src/app/(frontend)/page.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/page.tsx) uses the distinctive headline “Una madeja de pequeñas historias.” and CTA “Entrar al costurero.” This is stronger brand storytelling than the generic proposed H1 in the production-only section. Keep it; add explicit subject words in the supporting paragraph (amigurumi, crochet and manualidades) and consider a more literal accessible CTA such as “Explorar el costurero” or “Ver todas las creaciones.” No conversion benefit is asserted without testing. The existing header ([src/Header/Component.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/Header/Component.tsx)) links Portfolio, Blog, Sobre mí and Contacto; rename visible Portfolio to “Creaciones” or “Costurero” after creator approval, retaining /portfolio/ as URL. The About and Contact pages explicitly display coming-soon text ([src/app/(frontend)/sobre-mi/page.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/sobre-mi/page.tsx), [src/app/(frontend)/contacto/page.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/contacto/page.tsx)). P1: populate with approved creator story, legitimate contact channel and pattern attribution policy before prominently promoting those routes. Footer already links social channels; validate links rather than create new accounts.

[src/app/(frontend)/portfolio/page.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/portfolio/page.tsx) renders a twelve-item first batch from Works and accepts categoria/pagina search parameters, with a stable descending publication date/ID order. [src/components/WorksInfiniteArchive/index.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/components/WorksInfiniteArchive/index.tsx) adds intersection-based loading, retry, manual load-more and sessionStorage restoration of loaded cards and scroll position. These are positive usability decisions, with existing restoration tests. However the load-more control is a button rather than an HTML link; deeper result pages may not be discovered without JS even though the server supports pagina. Add real paginated links (including a next href), progressively enhanced by the current infinite scroll. Validate distinct page URLs and no duplicates/omissions, including JS disabled, reload, back navigation and category change. For arbitrary or invalid category/page params, define bounded validation and intentional status/indexability; do not silently create unlimited variants. Provide curated indexable hubs for the two major categories, or retain the legacy category routes, and intentionally exclude utility filter/search duplicates. Do not indiscriminately canonicalize all paginated pages to page one.

[src/plugins/index.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/plugins/index.ts) configures search only for Posts; [src/app/(frontend)/search/page.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/search/page.tsx) renders English headings and uses the search collection. The primary archive is Works, so a new visitor cannot rely on that search to find imported works. Either implement Works-aware search (title, categories, tags and approved summary, Spanish accent-insensitive matching; test real examples) or remove unfinished public search from indexable surfaces until ready. For the first release category browsing is adequate if crawlability is fixed. Distinguish Blog editorial posts from Works so visitors are not promised original tutorials where only inspiration exists.

### 16.3 SEO and discoverability — concrete release priorities

**P0: sitemap coverage.** [src/app/(frontend)/(sitemaps)/posts-sitemap.xml/route.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/(sitemaps)/posts-sitemap.xml/route.ts) reads only Posts; [src/app/(frontend)/(sitemaps)/pages-sitemap.xml/route.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/(sitemaps)/pages-sitemap.xml/route.ts) reads Pages and adds search/posts defaults. The importer creates Works, and [src/components/WorkCard/index.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/components/WorkCard/index.tsx) links root-slug works. [next-sitemap.config.cjs](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/next-sitemap.config.cjs) excludes broad paths and registers only the two custom sitemaps. No Works sitemap generator appears in the reviewed tree. Add a dynamic Works sitemap using published works and their actual root canonical paths, consistent slash/encoding and real lastmod; include it in the sitemap index/robots configuration. Include fixed public routes such as portfolio where intentionally indexable; omit search/preview/admin and utility variants. Use pagination or explicit capacity tests rather than silent limit truncation. Reconcile sitemap URL set against published inventory, fetch every retained URL, and confirm 200, self-canonical and no noindex. Existing post/page generators also need consistency with trailingSlash: true in [next.config.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/next.config.ts). Test sitemap cache invalidation on create/update/delete.

**P0: remove template metadata.** [src/utilities/generateMeta.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/utilities/generateMeta.ts) and [src/plugins/index.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/plugins/index.ts) still generate “Payload Website Template”; [src/utilities/mergeOpenGraph.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/utilities/mergeOpenGraph.ts) defaults to the same branding, a generic description and template image. The root layout sets Spanish language, real brand and metadataBase, a good foundation. Fix shared generators to use the brand once, avoid doubling the root title template, and derive correct page-specific URL (generateMeta currently falls back to "/" for ordinary string slugs). [src/components/WorkPage/index.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/components/WorkPage/index.tsx) returns only title and a title-plus-brand description; extend Works metadata with meaningful excerpt, explicit canonical, Open Graph URL/image/alt, article dates and accurate author/designer distinction where available. Use approved craft imagery as fallback. No invented pattern claims or ratings. Test rendered head and share previews for home, work, blog, category/pagination, missing page and drafts.

**P0: canonical host and index policy.** [src/utilities/getURL.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/utilities/getURL.ts) and sitemap code have environment/fallback logic. Normalize a validated absolute production origin and consistent trailing slash; fail the production release check if generated URLs use a template, localhost or test hostname. Staging isolation/noindex is not established by repository evidence; enforce at deployment and verify actual responses. Sitemap/robots defaults disallow admin paths but do not demonstrate staging policy. Keep staging out of search, not merely out of sitemap. Search results for the hostname are historical, not current routing evidence. Do not publish sensitive operational configuration.

**P1: RSS continuity.** [src/app/(frontend)/blog/rss.xml/route.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/blog/rss.xml/route.ts) already combines Works and Posts, uses root URLs for works and /posts/ for editorial posts. Verify legacy feed redirect, sort both source queries before their 50-item limits, stable GUIDs, proper URL/XML escaping including Unicode slugs, one channel site link and a namespaced self-link, dates and feed autodiscovery. Test with actual legacy records and two readers. Preserve subscriber continuity if possible.

### 16.4 Import and URL migration

[scripts/migrate-wordpress.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/scripts/migrate-wordpress.ts) is substantive progress: uses WordPress JSON exports and attachment XML; decodes legacy slugs; maps categories/tags by slug; deduplicates media by sourcePath; creates published Works with original dates; converts HTML to Lexical; constructs hero/gallery; reports missing files and supports dry-run. [src/collections/Works.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/collections/Works.ts) enforces unique slug and drafts; [src/app/(frontend)/[slug]/page.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/app/(frontend)/%5Bslug%5D/page.tsx) looks up Works at root before Pages. This is the right strategy for retaining many old permalink paths.

Remaining launch checks:
- The imported model does not persist wp_id as an immutable work ID; existing works are skipped by slug. A repeat run avoids duplicate slugs but does not reconcile modified records, detect wrong-record collisions or recover all partial failures. Add persisted legacy ID or an external durable manifest, unique mapping and explicit create/update/skip/conflict policy. Do not overwrite creator edits. Dry-run should report machine-readable expected counts, missing terms/media and conflicts, and fail on critical discrepancies.
- Validate timezone semantics: source date has a Z appended; determine whether export timestamps are UTC or WordPress local time before conversion. Keep date/ordering parity, especially around DST. Validate export status so drafts/private entries do not accidentally publish.
- All inline img elements are removed after extraction, but extraction only resolves local WordPress uploads. External images, lazy-load/srcset variants, original placement, captions and original featured-image choice can be lost or changed. Current gallery uses first imported image as hero and work title as alt. Add explicit media disposition manifest and compare representative posts visually with original. Preserve meaningful captions, external source URLs and image rights; don't copy unlicensed media. Track original upload path and implement compatible media URLs or redirects, including old image sizes and social pin links. Test missing-file repair when a work already exists.
- Check reserved slugs against every fixed route (including portfolio, blog and search) and conflicts with Pages/Posts, not just current short list; test percent escapes, literal percent, emoji, invalid encodings, accents and trailing slash. Both importer and root route decode slugs; test Next's actual decoding to prevent double-decoding errors or false 404s. Keep decoded identity and exact original URL manifest separately.
- [redirects.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/redirects.ts) adds permanent /obras → /portfolio; [src/components/PayloadRedirects/index.tsx](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/components/PayloadRedirects/index.tsx) uses redirect(), which is not a guaranteed permanent 308 in Next.js. Payload redirect plugin references Pages/Posts, not Works. No dedicated old /category/... or /producto/... route appears in the tree. Add explicit mapped permanent redirects at routing layer (or preserve routes) and use permanentRedirect where appropriate. Verify the real HTTP status/final URL for category pagination, posts, feeds, uploads and retired product routes. Unknown paths must return true 404; no homepage blanket redirect.
- No product/comment migration is present in the reviewed script. Confirm intentional archive-only scope, retain relevant product URLs or remove with correct disposition, and decide whether public comments should be preserved with consent and appropriate data handling. Do not infer missing records solely from source. Compare actual import manifest privately; only publish aggregate non-sensitive findings.

### 16.5 Content model and client handoff

Works already has title, content, gallery, hero, category/tag relations, publication date and slug. Extend minimally with optional content kind, credited designer/source URL, rights decision, material notes, editorial excerpt and SEO fields. Existing rich text attribution may remain while structured metadata is gradually backfilled. Do not block import on unknown materials or difficulty. The separation between Works and Posts is useful; keep it rather than create a large commerce schema. Media has optional alt and caption and multiple generated sizes ([src/collections/Media.ts](https://github.com/metalops-dev/miscositasymas.es/blob/97ae1e99afd71553b66bb49f66c1a58838d5ece0/src/collections/Media.ts)); use editor guidance and audit meaningful image alt instead of blindly duplicating titles. The detail page shows categories/tags as text; add links to curated category pages and related creations where useful. Validate actual mobile image quality, gallery reading order, layout shifts and focus. Consider a Spanish admin onboarding task list and role-based editorial access; test creator publishing, preview, replacement images and restoring drafts, not just developer CRUD.

### 16.6 Engineering verification and updated priorities

Existing integration tests cover archive state/retry and /obras redirect; backup tests use mocked pg_dump/pg_restore/restic commands. These are good foundations, not evidence of live restore or a passing suite. Source tree includes Playwright and CI, and a backup image workflow. Run and record actual lint, format, unit/integration, e2e, production build and an isolated database/media restore, plus migration tests with sanitized fixtures. No tests were executed for this report.

| Priority | Concrete implementation task | Acceptance |
| --- | --- | --- |
| P0 | Works sitemap and canonical origin | Every retained published work in sitemap, final 200 and correct canonical |
| P0 | Metadata branding, OG and URL paths | No template branding/image or wrong host in rendered head |
| P0 | Legacy category/media/product/feed disposition | Manifest and actual one-hop permanent redirect tests |
| P0 | Import reconciliation, dates, collisions and image parity | Deterministic dry run, missing-media report, idempotent/recovery tests and approved parity |
| P0 | Staging isolation and deployed SEO checks | Authorized response checks; correct host/index policy; no cross-project data |
| P0 | Backup and restore | Successful isolated full restore with recorded recovery evidence |
| P1 | Crawlable pagination and category hubs | Every work reachable without JS; valid filter paths and usable back navigation |
| P1 | Complete About/Contact, Spanish labels and search decision | No unfinished template UI on intended public journey |
| P1 | Works provenance/SEO/editor workflow | Actual creator acceptance, rights/source and descriptive metadata |
| P1 | RSS, social previews and image/accessibility QA | Verified feed, previews, mobile and keyboard tests |
| P2 | Growth experiments | Only after data and release gates, no unapproved commerce |

**Revised conclusion:** The implementation is already well aligned with preserving the archive and creating an attractive craft portfolio. Focus next on completeness of migration and technical discoverability, not redesign. The major issue is that the site’s core Works model is more mature than the inherited SEO and search infrastructure. Fix the latter to follow the product architecture. The original launch gate checklist remains in force; none are certified passed by this source inspection.
