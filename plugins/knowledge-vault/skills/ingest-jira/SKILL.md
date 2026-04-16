---
name: ingest-jira
description: Ingest Jira issues and activity into vault raw sources -- issues assigned to you, recently updated issues in tracked projects. Requires Atlassian MCP (searchJiraIssuesUsingJql, getJiraIssue).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull relevant Jira issues and save them as raw source files in `sources/documents/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for JQL queries
- `ingests.jira.project_keys` — Jira project keys to track (e.g., ["PROJ", "ENG"])

Read `sources/documents/.jira-last-ingest` if it exists. If missing, look back 48 hours.

## Step 1: Search Issues

### 1a. Issues assigned to you
```jql
assignee = currentUser() AND updated >= "{last_ingest_date}"
```

### 1b. Issues you're watching or mentioned in
```jql
watcher = currentUser() AND updated >= "{last_ingest_date}"
```

### 1c. Recently updated issues in tracked projects
For each project in `ingests.jira.project_keys`:
```jql
project = "{project_key}" AND updated >= "{last_ingest_date}" AND (status changed OR comment != EMPTY)
```

Use `searchJiraIssuesUsingJql` for all queries.

## Step 2: Filter & Fetch Details

For each issue, use `getJiraIssue` to get full details.

**SAVE** if the issue:
- Is assigned to you
- Has recent status changes (In Progress, Done, etc.)
- Has substantive comments with decisions, blockers, or customer references
- Is an epic or story with scope/requirements changes

**SKIP**:
- Issues with only automated transitions
- Sub-tasks with no standalone context
- Issues in projects you don't track

## Step 3: Save

Append to or create `sources/documents/jira-activity-{month}-{year}.md`:

```yaml
---
title: "Jira Activity -- {Month} {Year}"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

For each issue:
```
### YYYY-MM-DD

#### {Issue Key}: {Summary}
**Status**: {status} | **Assignee**: {assignee} | **Priority**: {priority}
**Project**: {project name} | **Type**: {issue type}
**Labels**: {labels if any} | **Fix Version**: {version if any}
**Link**: {URL}

**Description** (full verbatim):
{Complete issue description text — do NOT summarize or excerpt}

**Comments** (full verbatim, all of them):
{Each comment with author, date, and complete text — do NOT summarize}
```

**Important**: Save the complete description and all comments verbatim. No excerpts, no paraphrasing. vault-daily-sync is the synthesis step — ingest is a raw capture step only. Specific detail (exact job titles, precise commitments, named features) must survive ingest intact or it's gone forever.

### Completion tracking
Issues moved to "Done" or "Closed" → log as completed. Feeds into overdue commitment resolution.

## Step 4: Update Ingest Timestamp

Write current ISO timestamp to `sources/documents/.jira-last-ingest`

## Step 5: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-jira | Jira issue sweep
- Issues checked: [count]
- Saved (new/updated): [count]
- Completed: [count]
- Projects covered: [list]
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Preserve issue keys for cross-referencing.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
