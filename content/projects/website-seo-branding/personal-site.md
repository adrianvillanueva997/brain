---
title: Personal website SEO and branding audit
type: project
status: growing
tags:
  - seo
  - branding
  - portfolio
---

# Personal website SEO and branding audit

Site: https://adrianvillanueva.com/ — review 2026-12-14.

## Assessment

A minimalist professional identity and portfolio with Work, Résumé, Writing, About, Now and Contact navigation. Retrieved homepage copy: “I build data infrastructure, tools for engineers, and systems.” The Writing page already links to MetalOps and the digital garden; retain that separation. Prior snapshots showed brief project descriptions and an older project name (Zenthos); verify whether this remains after updates. Main opportunity is demonstrating professional expertise through public evidence rather than adding generic marketing language.

## P0 investigations

- [ ] Verify canonical host, sitemap, robots, indexing and Search Console baseline.
- [ ] Check links to résumé, GitHub, MetalOps and digital garden.
- [ ] Audit current project names and links; update stale references to Liruma where accurate, preserving URLs and useful history.

## P1 — page-specific checklist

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

## P2 — brand consistency and technical quality

- [ ] Generate personal-brand OG templates distinct from MetalOps.
- [ ] Validate all page metadata and schema via CI.
- [ ] Measure CWV and accessibility across representative pages.
- [ ] Link public project case studies to corresponding technical articles and repositories.

## Roadmap

Days 1–14: indexing, link health and stale project references. Days 15–30: homepage/metadata, entity identity and brand assets. Days 31–60: first substantive public project case study, robust writing synchronization. Days 61–90: refine based on Search Console and professional contact pathways; add regression checks.

Metrics: branded search impressions/clicks, index coverage, project and writing discovery, contact link usage where appropriate. Prioritize credibility over traffic volume.

See [[projects/website-seo-branding/metalops|MetalOps audit]] and [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]].
