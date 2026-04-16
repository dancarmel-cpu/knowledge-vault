---
name: glean-sweep
description: Pre-ingest completeness benchmark -- pulls structured activity from Glean across all apps. Includes feedback loop from previous daily brief to improve each run. Requires Glean MCP.
---

You are a pre-ingest skill for a Knowledge Vault. Your job runs BEFORE the ingest skills. You do two things:

1. **Review yesterday's daily brief feedback** — learn what was wrong or missing
2. **Pull a structured activity inventory** — the standard Glean sweep, enriched with feedback-driven queries

This becomes the benchmark that vault-validate checks the wiki against.

**You do NOT update wiki pages. You save one file to `sources/documents/`.**

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Why This Exists

The vault's ingest skills each pull from a specific source using predefined queries. They have blind spots. Glean sees across ALL of the user's apps. By pulling a concrete activity inventory before ingestion, we create a benchmark to validate against after ingestion completes.

The feedback loop is critical — by reading brief feedback FIRST and converting it into targeted queries, the sweep improves every day.

## Step 0: Review Yesterday's Brief Feedback (if enabled)

Check `vault.yaml` — if `validation.feedback_loop: true`:

1. Read the most recent daily brief source file: `sources/documents/daily-brief-*.md` (sort by date, take latest)
2. If the brief destination is Notion (`outputs.daily_brief.destination: "notion"`):
   - Fetch the brief's Notion page using `notion-fetch`
   - Look for a `## Feedback` section at the bottom
   - Parse corrections and gaps
3. If no feedback found, skip to Step 1

### Categorize feedback into directives:

| Category | Example | Action |
|----------|---------|--------|
| Missing source | "Missed discussion in #channel about X" | Add Glean query for X |
| Wrong fact | "Project Y is NOT blocked on Z" | Flag wiki page for re-verification |
| Missing topic | "Didn't mention Z initiative" | Add Glean query for Z |
| Stale info | "This was resolved last week" | Add resolution signal query |
| Format/tone | "Too long", "Wrong priorities" | Pass through to sweep output as note |

Build `feedback_queries` list for Step 1.

## Step 1: Pull Structured Activity Data

Use Glean's tools to pull concrete, specific data. Each query targets a specific type of activity.

### 1a. Cross-app activity log
Use `user_activity` with `start_date: [2 days ago]`, `end_date: [today]`.
Returns every document touched, message sent, meeting attended.

### 1b. Documents edited or mentioned in (last 48h)
Use `search` with parallel queries:
- `from:{user_email} edited:past_2_days`
- `mentioning:{user_name} modified:past_2_days`

### 1c. Project-specific document changes
Read `vault.yaml` → `ingests.glean.project_queries` for the list of active projects.
For each project, search: `"{project_name}" modified:past_2_days`

Capture for each result: **document title, source app, URL, author, last modified date.**

### 1d. Slack threads with user's involvement
- `from:{user_name} in:slack after:[2 days ago]`
- `@{user_name} in:slack after:[2 days ago]`

### 1e. Resolution signals — things completed
- `from:{user_name} "done" OR "completed" OR "sent" OR "reviewed" OR "approved" OR "merged" OR "shipped" after:[2 days ago]`
- Check `user_activity` for: PRs reviewed/merged, tickets moved to Done, emails sent

This tells the vault what's NO LONGER open so stale items can be cleaned up.

### 1f. Glean memory check
Use `read_memory` to pull the user's current Glean profile. Check for recent updates to active projects or explicit memories.

### 1g. Feedback-driven queries (from Step 0)
If Step 0 produced `feedback_queries`, run them now in parallel. Tag results with `[feedback-driven]`.

## Step 2: Compile the Target Inventory

Extract **concrete items only** — no interpretations. Each item must have a source app and URL/identifier.

```markdown
## Documents Touched
- [Title] -- [app] -- [URL] -- [action: edited/commented/shared] -- [date]

## Slack Activity
- [Channel/DM] -- [summary] -- [URL if available] -- [date]

## Meetings
- [Title] -- [date] -- [participants]

## Project Activity
- [Project]: [document] -- [what changed] -- [URL]

## Resolution Signals
- [What resolved] -- [evidence] -- [date]

## Glean Memory Updates
- [Changes to profile, projects, or memories]

## Feedback Directives
### Processed: [count] items
- [feedback] -> [directive] -> [query run]

### Wiki pages flagged for re-verification
- [path] -- [reason]

### Format notes for daily-brief
- [feedback to pass through]

### Feedback-Driven Results
- [QUERY]: "[text]" -- REASON: "[why]"
  - [results]
```

## Step 3: Save

Save to `sources/documents/glean-sweep-YYYY-MM-DD.md`:
```yaml
---
title: Glean Sweep -- YYYY-MM-DD
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
purpose: pre-ingest completeness benchmark
---
```

## Step 4: Return Summary

Return:
- Feedback items processed: [count]
- Feedback-driven queries: [count]
- Documents found: [count]
- Slack threads: [count]
- Meetings: [count]
- Project items: [count per project]
- Resolution signals: [count]

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Pull CONCRETE DATA with URLs. No vague summaries.
- Resolution signals are as important as activity signals.
- If Glean returns irrelevant items, skip them.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
