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
