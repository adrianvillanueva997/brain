# Content Guide

Put published notes under `content/`. Use the folder that best describes the note's subject, not the tool or source where you found it.

## Where things go

1. `content/inbox/` is for fast capture and notes that need sorting.
2. `content/knowledge/` is for durable explanations and references.
3. `content/projects/` is for concrete outcomes and current work.
4. `content/reports/` is for complete audits, assessments, research reports and strategic analysis.
5. `content/learning/` is for guided study areas and progress.
6. Subject folders such as `content/japanese/` remain valid until their notes are intentionally reorganized.
7. `templates/` contains Obsidian templates and Quartz does not publish it.

Private journals and study logs belong under `private/`. That directory is excluded from the site and Git, so use a separate backup if those notes matter.

## Minimal frontmatter

```md
---
title: A useful title
type: concept
status: seed
tags:
  - subject
---
```

Use `type` values of `concept`, `resource`, `project`, `study`, or `report`. Use `status` values of `seed`, `growing`, `evergreen`, or `archived`.

Do not delay capture to perfect the metadata. A title and one sentence are enough for an inbox note.

## Reports versus projects

A report is a standalone readable document that preserves the complete analysis: context, scope, methodology, evidence, findings, uncertainty, reasoning, examples, recommendations and conclusions. Use `type: report` and place it under `content/reports/`, grouped by subject when useful. Never substitute a task list or condensed summary for a requested full report. Preserve original recommendations and any relevant citations and caveats.

Projects hold implementation backlogs, roadmaps, acceptance criteria, progress and next actions. Link to the canonical report rather than duplicating its narrative; use checkboxes in project backlogs to track execution. A report may retain its recommendations as untracked lists or an appendix. Keep indexes linked, and do not mark unverified work complete. Public reports follow the same confidentiality rules as other public notes.

## Linking

Link related notes with Obsidian wikilinks:

```md
This connects to [[another-note]] and [[japanese/grammar/wa-desu]].
```

Prefer links to duplicate explanations. Add a `See also` section when a note has several important neighbors.

## Maintenance and learning

Use lowercase kebab-case filenames and `index.md` for new navigation pages. Existing entry points may be retained to avoid broken links. Number sequential lessons; special course documents may use uppercase names. Use `templates/study.md` for study sessions. Separate proposed exercises from actual evidence of understanding; never infer mastery from note creation.

Prefer a single canonical explanation and link to it from courses or projects. Keep useful historical context when consolidating notes. Check affected indexes and wikilink targets; use plain text for terms without notes unless an intentionally unresolved link is useful. Use explicit paths when names are ambiguous. Cite credible references for technical claims and mark uncertain or untested proposals.

For agent contributions, see [AGENTS.md](AGENTS.md). Public inbox notes are not private capture; never commit sensitive information, even if excluded from Quartz.
