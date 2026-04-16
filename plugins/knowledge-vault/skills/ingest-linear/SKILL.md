---
name: ingest-linear
description: Ingest Linear issues and activity into vault raw sources -- issues assigned to you, recently updated issues in tracked teams. Requires Linear MCP (list_issues, get_issue).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull relevant Linear issues and save them as raw source files in `sources/documents/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for filtering assigned issues
- `ingests.linear.team_ids` — Linear team IDs to track

Read `sources/documents/.linear-last-ingest` if it exists. If missing, look back 48 hours.

## Step 1: Fetch Issues

### 1a. Issues assigned to you
Use `list_issues` filtered to the user, updated since last ingest.

### 1b. Recently updated issues in tracked teams
For each team in `ingests.linear.team_ids`:
Use `list_issues` filtered to the team, updated since last ingest.

## Step 2: Filter

**SAVE** if the issue:
- Is assigned to you
- Has status changes (moved to In Progress, Done, Cancelled)
- Has substantive comments (decisions, blockers, customer mentions)
- Is linked to a project or cycle you're involved in

**SKIP**:
- Issues with only automated status transitions (bot moves)
- Issues in teams you don't track
- Sub-tasks with no standalone context

## Step 3: Save

Append to or create `sources/documents/linear-activity-{month}-{year}.md`:

```yaml
---
title: "Linear Activity -- {Month} {Year}"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

For each issue:
```
### YYYY-MM-DD

#### {Issue ID}: {Issue Title}
**Status**: {status} | **Assignee**: {name} | **Priority**: {priority}
**Project**: {project name if any}
**Labels**: {labels if any}
**Link**: {URL}

**Description** (full verbatim):
{Complete issue description text — do NOT summarize or excerpt}

**Comments** (full verbatim, all of them):
{Each comment with author, date, and complete text — do NOT summarize}
```

**Important**: Save the complete description and every comment in full. Do NOT summarize, paraphrase, or excerpt. vault-daily-sync will synthesize from this raw text. If you compress here, entity extraction loses specifics: "VP Solutions Engineering" becomes "leadership", "Project Meridian" gets dropped, commitments lose their exact wording.

### Completion tracking
Issues moved to "Done" or "Cancelled" → log as completed. This feeds into overdue commitment resolution (same role as Notion task deletion).

## Step 4: Update Ingest Timestamp

Write current ISO timestamp to `sources/documents/.linear-last-ingest`

## Step 5: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-linear | Linear issue sweep
- Issues checked: [count]
- Saved (new/updated): [count]
- Completed: [count]
- Teams covered: [list]
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Preserve issue IDs for cross-referencing.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
