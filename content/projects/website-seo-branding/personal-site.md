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

## Detailed report — original assessment

Historical qualitative scores out of ten: clarity 8, homepage copy 7.5, personality 9, architecture 9, professional credibility 6.5, portfolio depth 6, MetalOps connection 9, contact discoverability 8.5; overall about 7.9. Not measured SEO or career outcomes.

### Product-marketing context

| Field | Proposal |
| --- | --- |
| Category | Software and infrastructure engineer |
| Specialization | Data platforms, distributed systems, developer tooling |
| Audience | Engineers, technical leaders, recruiters, collaborators |
| Differentiator | Hands-on platform ownership and systems experimentation |
| Personality | Thoughtful, independent, technically curious |
| Objective | Professional reputation |
| Conversion | Relevant professional contact and collaboration |

Current homepage copy from the previous snapshot: “I build data infrastructure, tools for engineers, and systems.” Recommended copy in the checklist is more specific; alternative: “Software engineer working on data infrastructure, distributed systems, and developer platforms.” Retain minimalist personality rather than generic corporate claims.

### Candidate titles for every primary page

| Page | Suggested title |
| --- | --- |
| Home | Adrian Villanueva — Software & Data Platform Engineer |
| About | About Adrian Villanueva — Software Engineer |
| Work | Engineering Projects — Adrian Villanueva |
| Writing | Technical Writing & MetalOps — Adrian Villanueva |
| Résumé | Adrian Villanueva — Software Engineer Résumé |
| Now | What I'm Working On — Adrian Villanueva |
| Contact | Contact Adrian Villanueva |

Use factual descriptions unique to each page. Do not add keywords unrelated to visible content. Location in metadata is optional and should only be included if intentionally public.

### Page evidence and improvements

The About snapshot already expressed engineering judgment: understand the problem, prefer simple systems, care about developer experience and make decisions understandable. Add only a concise evidence-backed specialization paragraph. Work snapshot listed the personal site, Zenthos and Shinigami; verify current project names and current availability. Writing already linked MetalOps articles and digital garden; keep original articles on MetalOps and short excerpts here.

For each project, use a consistent case study template:

1. Problem and why it matters.
2. Constraints and non-goals.
3. Architecture diagram and system boundaries.
4. Implementation and trade-offs.
5. Actual results, measurements and limitations.
6. What was learned, source code and related writing.

Liruma is a potential case study when public evidence supports it. Do not invent completion, impact or measurements. No confidential work examples.

### Entity graph and cross-platform roles

| Platform | Responsibility |
| --- | --- |
| Personal website | Who the engineer is |
| MetalOps | Technical articles and research |
| Digital garden | Learning notes |
| Liruma | Public experiments and projects |
| GitHub | Source code and evidence |
| Résumé | Professional experience |

Use stable links and one authoritative copy of articles. Example JSON-LD identity (verify name and IDs against live implementation):

~~~json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://adrianvillanueva.com/#person",
  "name": "Adrian Villanueva Martinez",
  "url": "https://adrianvillanueva.com/"
}
~~~

MetalOps BlogPosting author may reference that ID and provide matching author name/URL. ProfilePage may identify this Person as mainEntity if the page qualifies. WebSite on both sites; BreadcrumbList only where real breadcrumbs apply; SoftwareSourceCode for suitable public source-code descriptions. None guarantees enhanced search results.

### Detailed execution backlog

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

- [ ] Days 1–14: establish index baseline, verify project names and all outbound links.
- [ ] Days 15–30: refine homepage, About, metadata, structured identity and social previews.
- [ ] Days 31–60: publish substantive project case study and verify writing synchronization and résumé consistency.
- [ ] Days 61–90: review branded queries, professional discovery, performance and quality gates.

The original suggested ongoing effort split was MetalOps 70% and personal site 30%, as an optional planning heuristic rather than a measured optimum. Avoid major redesigns on either site unless actual visual review identifies problems.
