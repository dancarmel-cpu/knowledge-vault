---
name: ingest-notion
description: Ingest Notion tasks into vault raw sources -- snapshot current tasks, detect completions via deletion tracking. Requires Notion MCP (notion-fetch, notion-search).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to snapshot Notion task state and save it to `sources/documents/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `ingests.notion.tasks_page_id` — the Notion page containing tasks
- `ingests.notion.delete_means_complete` — if true, tasks that disappear are logged as completed

## Step 1: Fetch Current Tasks

Use `notion-fetch` with the `tasks_page_id` to get the current task list.

Parse the page content to extract all tasks/to-do items.

## Step 2: Compare with Previous Snapshot

Read `sources/documents/notion-tasks-current.md` (the previous snapshot).

Compare:
- **New tasks**: items in current fetch that weren't in the previous snapshot
- **Removed tasks**: items in previous snapshot that aren't in current fetch
- **Modified tasks**: items whose text or status changed

## Step 3: Save Current Snapshot

Overwrite `sources/documents/notion-tasks-current.md` with the current state:

```yaml
---
title: "Notion Tasks -- Current Snapshot"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
purpose: always-current task snapshot (exception to source immutability)
---
```

Then the full task list.

**Note**: This file is an exception to source immutability — it always reflects the current state.

## Step 4: Log Diffs

If there are changes (new, removed, or modified tasks):

Append to `sources/documents/notion-task-diffs-{month}-{year}.md`:

```yaml
---
title: "Notion Task Diffs -- {Month} {Year}"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

(Create if doesn't exist, append if it does.)

For each change:
```
### YYYY-MM-DD

**New tasks:**
- {task text}

**Completed (removed from Notion):**
- {task text} [COMPLETED — removed from Notion, treated as done per user workflow]

**Modified:**
- {old text} -> {new text}
```

The "Completed" section is only written if `delete_means_complete: true` in vault.yaml. Otherwise, removed tasks are logged as "Removed (reason unknown)."

## Step 5: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-notion | Notion task snapshot
- Current tasks: [count]
- New tasks: [count]
- Completed (removed): [count]
- Modified: [count]
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- `notion-tasks-current.md` is always-current (exception to immutability).
- The diff file is append-only within a month.
- If the Notion page is empty or unreachable, don't overwrite the snapshot — log the error.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
