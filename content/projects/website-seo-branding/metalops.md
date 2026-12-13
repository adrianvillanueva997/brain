---
title: MetalOps SEO and branding audit
type: project
status: growing
tags:
  - seo
  - branding
  - metalops
---

# MetalOps SEO and branding audit

Site: https://metalops.dev/ — review 2026-12-14.

## Assessment

Independent infrastructure engineering from physical infrastructure to distributed systems. Preserve “Build. Measure. Break. Understand.” Public snapshots showed four posts spanning PostgreSQL, Rust, data engineering and introduction, with article TOC, code, author biography, newsletter, comments and tags. Related articles were not observed in a sampled article. Small content library is not a reason to build dozens of empty landing pages. Technical authority depends on reproducible evidence and accurate writing, not publishing volume.

## P0 investigations
- [ ] Verify raw metadata, robots, sitemap, canonical host, Search Console and index coverage.
- [ ] Verify deployment version and capture mobile/desktop screenshots and lab performance.
- [ ] Review PostgreSQL/Traefik article against official documentation: distinguish sslmode from SSL negotiation, and explain certificate validation and verify-full. Correct only verified errors.

## P1 — page-specific checklist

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

## Brand direction

Industrial, restrained, technical and readable. Proposed optional palette: carbon #101416, steel #25332e, muted signal #8da59b, text #e8ede9. This is illustrative, not an audit of current CSS. Validate accessibility; do not redesign simply for novelty.

## Candidate original research

NixOS reproducible deployment, PostgreSQL restore benchmarks, Rust key-value storage experiments, MQTT vs NATS measurements, embedded inference, reliability failure tests, storage engine performance. These are topic hypotheses, not validated keyword data. Publish only actual results and identify limitations.

## Roadmap

Days 1–14: technical baseline and article correctness review. Days 15–30: metadata, related articles, author entity, social cards and subscription discovery. Days 31–60: publish reproducible public engineering work and link it to relevant existing articles. Days 61–90: evaluate search demand and engagement; add topic hubs only when useful and automate SEO checks.

Metrics: indexed canonical articles, non-branded organic clicks, branded queries, RSS/newsletter subscriptions (where measurable), returning readers and CWV. No traffic or revenue forecasts.

See [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]] and [[projects/website-seo-branding/personal-site|Personal website audit]].

## Detailed report — original assessment

Historical qualitative scores out of ten: brand name 9, positioning 9, homepage copy 8.5, content quality 8, depth 5, architecture 7.5, authority signals 7, retention 6.5; overall about 7.6. These describe the earlier textual review only, not current rankings or performance.

### Product-marketing context

| Field | Proposal |
| --- | --- |
| Category | Independent engineering publication |
| Audience | Systems, platform and infrastructure engineers |
| Differentiator | Hands-on, reproducible experiments and technical research |
| Personality | Independent, technical, curious, pragmatic |
| Promise | Understand the systems you operate |
| Objective | Technical authority |
| Conversion | Returning readers and voluntary subscribers |

The About copy already emphasizes operator control, recoverability and system behavior under pressure. Keep that character. Do not become a generic programming tutorial site.

### Copy and metadata candidates

Homepage: “Independent infrastructure engineering, from bare metal to distributed systems.” Supporting line: “Technical deep dives, reproducible experiments and practical research on infrastructure, reliability and systems engineering.” Retain “Build. Measure. Break. Understand.”

| Template | Candidate title |
| --- | --- |
| Home | MetalOps — Infrastructure & Systems Engineering |
| Writing | Infrastructure Engineering Articles — MetalOps |
| About | About MetalOps — Independent Engineering Research |
| Article | Article title — MetalOps |
| Topic | Topic name — MetalOps |

These are candidate values, not claims that existing metadata is missing. Verify length, uniqueness, actual search intent and rendered HTML.

### Sample article findings

The PostgreSQL/Traefik article exposed a descriptive title, headings, TOC, date, reading time, code, diagrams in the textual representation, first-hand experience, author biography, author link, newsletter, comments and tags. Related content was not observed. Verify raw HTML and visual readability before changes. Review the SSL negotiation discussion against [PostgreSQL libpq documentation](https://www.postgresql.org/docs/current/libpq-connect.html) and [SSL support](https://www.postgresql.org/docs/current/libpq-ssl.html); confirm exact client version, encryption and certificate validation behavior. Do not assert an error until verified.

### Content pillars and original contributions

| Pillar | Example | Evidence to publish |
| --- | --- | --- |
| Infrastructure | NixOS VPS deployment | Reproducible configuration |
| Data | PostgreSQL backup and recovery | Measured restoration time, dataset and environment |
| Distributed systems | Rust key-value store | Failure experiments and source |
| Edge | MQTT vs NATS | Device/network conditions and benchmarks |
| AI infrastructure | ESP32 inference | Memory, latency and accuracy |
| Platform | Self-service data platform | Public, non-confidential design example |
| Reliability | Disaster recovery tests | Recovery objectives, failure scenarios and limitations |
| Storage | Rust storage engine | Source, workload and benchmark methodology |

No keyword volume was verified. Prefer actual experiments over summaries of other people's writing. The personal site can list these pieces without reproducing their full body.

### Long-term architecture and design

Navigation can stay small now: Writing, About, and eventually Research and Projects once content exists. Writing clusters may include infrastructure, distributed systems, data platforms, reliability and systems/AI infrastructure. Research contains reproducible experiments; Projects points to open-source work. Add curated internal links rather than generating empty category pages. No URL migration necessary.

Illustrative visual palette in the summary is optional. Consider restrained industrial/Unix-inspired design, consistent wordmark and monospace accents rather than overwhelming monospace body text. Preserve readable article typography. Test code overflow, dark/light contrast, keyboard focus, responsive navigation, branded 1200×630 social cards and favicon at small sizes.

### Detailed execution backlog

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

- [ ] Days 1–14: verify release, raw metadata, index coverage, performance and technical accuracy of sampled article.
- [ ] Days 15–30: implement metadata/author entity, social cards, homepage refinements, related articles and subscription discovery.
- [ ] Days 31–60: publish original experiments, establish research template and relevant cross-links.
- [ ] Days 61–90: review GSC and engagement; add topic hubs only if justified, improve CI and verify regression budgets.

Brand growth is an outcome of engineering work and distribution. More content is not a substitute for evidence.

## Expanded implementation report — full page-by-page plan

Objective: establish technical authority, organic discovery and returning readers. Retain the independent brand and tagline. Avoid redesigning instead of producing original engineering work. The earlier scorecard and evidence above are historical; a new public retrieval during this follow-up returned a ten-month-old homepage snapshot and the About request failed. It cannot establish the current deployment. The old navigation exposed blog, tags, archive, bookmarks, now, reading, talks, uses and about; check which routes still exist before applying recommendations.

### 1. Homepage — P1

Proposed copy:

> MetalOps — Independent infrastructure engineering
>
> From bare metal to distributed systems.
>
> Technical deep dives, reproducible experiments and practical research on infrastructure, reliability and systems engineering.
>
> Build. Measure. Break. Understand.

Brand methodology: Build systems to understand their implementation; Measure with objective evidence; Break in controlled environments to learn failure and recovery; Understand mechanisms, limitations and trade-offs. Primary links: Explore writing and About MetalOps. Suggested hierarchy: concise introduction, one substantial featured article, curated topics and recent writing, RSS/newsletter/GitHub.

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

Previous sample exposed TOC, code, date, reading time, author and diagrams. Preserve these strengths.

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

Research article template: abstract, background, hypothesis, environment (hardware, versions, configuration), implementation, experiment methodology, results, failure modes, trade-offs, limitations, reproduction and primary references. Adapt to content type; do not make simple tutorials unnecessarily complex. Review PostgreSQL SSL article against official docs as noted above.

### 4. About and author — P1

Proposed copy: “MetalOps is an independent engineering publication exploring how infrastructure and software systems behave in practice. Through technical deep dives, reproducible experiments and hands-on implementation, it investigates reliability, distributed systems, data infrastructure and systems engineering.”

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

Candidate page titles (not claims of missing metadata): Home — MetalOps — Infrastructure & Systems Engineering; Blog — Infrastructure Engineering Articles — MetalOps; About — About MetalOps — Independent Engineering Research; Research — Engineering Research & Experiments — MetalOps; Projects — Engineering Projects & Open Source — MetalOps; Article — Article Title — MetalOps; Topic — Topic Name — MetalOps; Archive — Article Archive — MetalOps.

Homepage description: Independent technical research and practical engineering articles on distributed systems, infrastructure, data platforms, reliability and systems programming.

Use WebSite for website identity, Person for actual author, BlogPosting and suitable TechArticle types for articles, BreadcrumbList for actual breadcrumbs, SoftwareSourceCode for suitable open-source pages, Dataset only for real published datasets. Example partial JSON-LD (complete with actual URL, dates, images and applicable properties):

~~~json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "Actual article title",
  "author": {
    "@type": "Person",
    "@id": "https://adrianvillanueva.com/#person",
    "name": "Adrian Villanueva Martinez",
    "url": "https://adrianvillanueva.com/"
  },
  "isPartOf": {
    "@id": "https://metalops.dev/#website"
  }
}
~~~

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

Optional palette: carbon #101416, steel #25332e, signal #8da59b, text #e8ede9. Use monospace selectively for technical accents, not necessarily all body copy. Social cards: 1200×630, MetalOps wordmark, title, topic and optional meaningful diagram; test overflow and contrast. Prefer accurate diagrams and plots to generic stock imagery.

### 10. Editorial architecture and content roadmap

Start with three core pillars: infrastructure/reliability, data infrastructure, distributed systems/systems engineering. Expand to AI infrastructure and embedded/edge only as actual experiments accumulate. Content formats: deep dive, build log, benchmark, failure report, practical guide, research note. One substantial article per month and one shorter note if capacity allows; quality over cadence. Candidate backlog:

| Sequence | Topic | Original evidence |
| --- | --- | --- |
| 1 | PostgreSQL backup and restore | Restore duration, workload, verification, RPO/RTO assumptions |
| 2 | Reproducible NixOS VPS | Config, upgrade and rollback tests |
| 3 | Self-hosted service observability | Metrics, logs, alerts, measured overhead |
| 4 | Rust storage engine | WAL and recovery tests, benchmark methodology |
| 5 | MQTT vs NATS on edge | Latency, throughput, reconnect behavior |
| 6 | Distributed key-value store | Replication and partition experiments |
| 7 | Embedded inference | Memory, latency, model accuracy |
| 8 | Infrastructure disaster recovery | Failure injection and tested recovery procedures |

These are candidate topics, not verified search volumes. Validate reader questions using GSC, search results, official docs and community discussion. Build article clusters around existing work, with relevant internal links. Never publish confidential employer material or invent benchmarks. Publish code and configurations where appropriate after checking secrets and licenses.

### 11. Competitive references and audience growth

Study [Brendan Gregg](https://www.brendangregg.com/) for performance methodology, [Julia Evans](https://jvns.ca/) for approachable technical explanations, [Jepsen](https://jepsen.io/) for failure-oriented research, [The Morning Paper archive](https://blog.acolyer.org/) for research explanation, and [InfoQ](https://www.infoq.com/) for engineering coverage. These are illustrative editorial references, not a verified traffic or competitor audit. Differentiate through first-hand experiments and reproducible evidence rather than copying their content.

Distribute original articles through relevant engineering communities (e.g. Hacker News, Lobsters where eligible, Reddit communities with self-promotion rules, LinkedIn, GitHub README links). Adapt each post to the community and engage with feedback; no spam, paid links or fake engagement. Offer RSS first; newsletter optional and consent-aware. Seek genuine citations via useful original resources.

Potential later free tools: recovery-time/RPO planning worksheet, storage capacity calculator, benchmark results explorer, configuration examples. Validate demand, correctness and upkeep before building; do not generate thin SEO pages or pursue monetization prematurely.

### 12. Measurement and continuous maintenance

Track indexed canonical articles, organic clicks/impressions, branded vs non-branded searches, article landing pages, internal discovery, returning readers, subscriptions and referrals where privacy permits. Establish actual baseline; compare equivalent periods and annotate releases. No invented targets or traffic promises. For field Core Web Vitals p75 aim for LCP <= 2.5s, INP <= 200ms and CLS <= 0.1 where sufficient data exists. Use lab tests as regression signals, not substitutes for field data. Review monthly; run metadata/sitemap/link/schema/accessibility checks in CI.

### 13. Ecosystem integration

Personal site owns professional identity; MetalOps owns canonical technical articles; Brain owns learning notes; Liruma and GitHub own experiments and source code. Flow: learning question -> experiment -> source and measured evidence -> MetalOps article -> concise personal site reference. Keep distinct purposes and link naturally. Avoid duplicate publication. No employer-confidential information.

### 14. Implementation roadmap

| Period | Illustrative effort | Deliverable |
| --- | --- | --- |
| Week 1 | 3–5 hours | Verify current deployment, crawl/index baseline, metadata, links and article accuracy |
| Week 2 | 3–6 hours | Metadata engine, author schema, homepage copy, brand assets, RSS |
| Weeks 3–4 | 6–10 hours | Article template, related links, experiment template, social previews, first research plan |
| Month 2 | Depends on experiment | Publish first reproducible study, link code and personal site, distribute, measure |
| Month 3 | Ongoing | Second study, review search/reader data, add useful hubs only if justified, CI |
| Months 4–6 | Ongoing | Grow coherent article clusters, consider useful tools and newsletter only if demand exists |

Five priorities: protect search visibility; preserve the brand and sharpen copy; improve article templates and credibility; publish reproducible research; connect the engineering ecosystem. The 83 checkboxes in sections 1–9 are the detailed execution checklist; use the earlier MO backlog for acceptance criteria and the shared engineering note for regression tests. No tasks are assumed complete.

Additional route maintenance: if bookmarks, reading, now, talks and uses still exist, keep them useful and current; avoid indexing empty pages, validate external links, and separate personal-only notes from publication identity without breaking historical routes.

Limitations: expanded from prior Marketing Skills audit, not a new raw HTML/source/visual audit. A fresh retrieval attempt returned stale content. No current SEO metrics, keyword volumes, backlink data or verified performance. All copy, design and effort estimates are proposals. Sources: [MetalOps](https://metalops.dev/), [Marketing Skills](https://github.com/coreyhaines31/marketingskills), official PostgreSQL references above and [[projects/website-seo-branding/seo-engineering|shared SEO engineering checklist]].
