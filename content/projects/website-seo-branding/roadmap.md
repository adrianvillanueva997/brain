---
title: Website SEO and branding roadmap
type: project
status: growing
tags: [seo, branding]
---

# Website SEO and branding roadmap

Read the [[reports/seo-branding/index|full reports]] for rationale and the [[projects/website-seo-branding/backlog|backlog]] for trackable actions. All dates and effort estimates are proposals, not commitments or completed work.

## Tecnofreak

### Roadmap


Days 1–14: migration and indexing verification, baseline, editorial validation risks. Days 15–30: metadata, article templates, publisher identity and brand tokens. Days 31–60: topic hubs, related content, social previews, RSS and analytics. Days 61–90: measure organic trends, automate checks, assess optional directory MVP with stakeholders.

Success: no known broken internal links or unintended indexable duplicates; verified legacy redirects; consistent metadata, brand assets and valid structured data; track organic clicks, impressions, branded queries and CWV without promising ranking gains.

See [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]] and [[projects/website-seo-branding/index|Website SEO and branding]].


### Expanded roadmap


- Days 1–14: export URL inventory, Search Console baseline, verify staging/redirects, review slug and metadata implementation, confirm historical validation concerns.
- Days 15–30: deliver reusable SEO engine, actual author/publisher metadata, brand tokens and article template refinements; test mobile and social previews.
- Days 31–60: release curated topic hubs, internal linking, category feeds, content validation, measurement and approved subscription features.
- Days 61–90: compare indexing and organic trends, fix regressions, review real-user performance, assess optional VST directory/deal tracker with stakeholders.

Do not perform a redesign or URL migration simply to improve the qualitative score. Use the shared checklist for release acceptance.


## MetalOps

### Roadmap


Days 1–14: technical baseline and article correctness review. Days 15–30: metadata, related articles, author entity, social cards and subscription discovery. Days 31–60: publish reproducible public engineering work and link it to relevant existing articles. Days 61–90: evaluate search demand and engagement; add topic hubs only when useful and automate SEO checks.

Metrics: indexed canonical articles, non-branded organic clicks, branded queries, RSS/newsletter subscriptions (where measurable), returning readers and CWV. No traffic or revenue forecasts.

See [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]] and [[reports/seo-branding/personal-site|Personal website audit]].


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


## Personal website

### Roadmap


Days 1–14: indexing, link health and stale project references. Days 15–30: homepage/metadata, entity identity and brand assets. Days 31–60: first substantive public project case study, robust writing synchronization. Days 61–90: refine based on Search Console and professional contact pathways; add regression checks.

Metrics: branded search impressions/clicks, index coverage, project and writing discovery, contact link usage where appropriate. Prioritize credibility over traffic volume.

See [[reports/seo-branding/metalops|MetalOps audit]] and [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]].


### 10. Implementation roadmap


Effort estimates are illustrative, subject to inspecting the application source and existing features.

| Period | Estimated effort | Work |
| --- | --- | --- |
| Week 1 | 3–5 hours | Verify technical SEO, sharpen homepage copy, update stale project names, check links, configure search monitoring |
| Week 2 | 3–5 hours | Centralize metadata, structured data, social templates, typography and design consistency |
| Weeks 3–4 | 6–10 hours | Improve About, create case study template, publish first substantive case study, improve résumé positioning |
| Month 2 | To estimate | Automate MetalOps synchronization, connect projects and articles, unify identity, implement SEO regression checks |
| Month 3 onward | Ongoing | Update projects with meaningful progress, publish original engineering work, monitor branded visibility and fix measured regressions |


## Engineering ecosystem

### Immediate implementation sequence


- Review the existing site-specific reports and choose the next few tasks rather than tackling every checkbox simultaneously.
- Week 1: establish SEO baselines, verify production metadata and indexability, fix confirmed blockers and stale links.
- Week 2: refine positioning, author identity, metadata and social previews; preserve current URLs.
- Weeks 3–4: improve article and case study templates, choose the first experiment, establish publishing standards.
- Month 2: publish an evidence-backed study and link code, notes and portfolio.
- Month 3: evaluate metrics, add regression checks and review the next research topic.
- Quarterly: review the strategy and retire unnecessary work.

See [[projects/website-seo-branding/seo-engineering|Shared SEO engineering checklist]] for verification and the individual site reports for detailed acceptance criteria.


## Cross-site foundations

### Suggested 90-day sequence


Days 1–14: baseline, crawl and correct blocking defects. Days 15–30: shared metadata, structured data and brand assets. Days 31–60: site-specific discovery and identity improvements. Days 61–90: measure outcomes, automate regression checks and revise priorities.

Priority definitions: P0 confirmed blocking issue; P1 high-impact foundation; P2 improvement; P3 optional experiment. Unverified risks are investigations, not confirmed defects.


## Long-term direction

The five-year milestones and allocation of effort remain in [[reports/seo-branding/engineering-ecosystem|the engineering ecosystem report]]. Review annually.
