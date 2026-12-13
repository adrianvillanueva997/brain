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
