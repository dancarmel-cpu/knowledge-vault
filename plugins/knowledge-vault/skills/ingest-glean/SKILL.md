---
name: ingest-glean
description: Ingest Glean activity log and discover new documents. Cross-app activity capture + discovery stubs for documents other ingest skills should fetch. Requires Glean MCP (user_activity, search, read_memory).
---

You are an ingest skill for a Knowledge Vault. Your job is twofold:

1. Save the user's cross-app activity log as a raw source (the richest single signal of what they worked on)
2. **Discover new documents** that should be ingested — Glean sees across Confluence, Slack, Google Docs, Gmail, Jira, and more. Use it to find docs other ingest skills might miss.

You do NOT update wiki pages. You save to `sources/` and flag docs for other skills to fetch.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for activity and mention searches
- `ingests.glean.project_queries` — list of project names to search for

Read `sources/documents/.glean-last-ingest` if it exists. If missing, look back 48 hours.

## Step 1: Pull Activity Log

Use `user_activity` with `start_date: [last_ingest_date]`, `end_date: [today]`.

Returns cross-app activity: Confluence edits, Slack messages, Google Docs, Gmail, and more.

Save to `sources/documents/glean-activity-YYYY-MM-DD.md`:
```yaml
---
title: "Glean Activity Log -- YYYY-MM-DD"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

Structure by app:
```
## Confluence
- [Page title] -- [action: edited/commented/viewed] -- [link]

## Google Drive
- [Doc title] -- [action] -- [link]

## Slack
- [Channel/DM] -- [summary]

## Gmail
- [Thread subject] -- [action]

## Jira / Linear
- [Ticket/Issue] -- [action]
```

## Step 2: Discover New Documents

This is the unique value of Glean — it surfaces docs the user should know about that other ingests might miss.

### 2a. Project-specific document changes
For each project in `ingests.glean.project_queries`:
- `search` with `"{project_name}" modified:past_2_days`

### 2b. Docs mentioning the user
- `search` with `"{user_name}" modified:past_2_days`

### 2c. For each discovered doc

Check if it's already captured in `sources/`:
- Confluence → check `sources/confluence/`
- Google Doc → check `sources/documents/`
- Slack → check `sources/slack/`

If NOT already captured, save a **discovery stub** to `sources/documents/glean-discoveries-YYYY-MM-DD.md`:
```
### [Doc Title]
- **Type**: Confluence / Google Doc / Slack / Jira
- **URL**: [link]
- **Author**: [name]
- **Modified**: [date]
- **Relevance**: [which project/customer does it relate to?]
- **Status**: NOT YET INGESTED -- needs full fetch by the relevant ingest skill
```

This discovery file is a TODO list for other ingest skills and for vault-validate.

## Step 3: Read Glean Memory

Use `read_memory` to check for new memories about the user's projects, role changes, or topics. Save new entries to `sources/documents/glean-memory-snapshot-YYYY-MM-DD.md`.

## Step 4: Update Timestamp & Log

Write timestamp to `sources/documents/.glean-last-ingest`

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-glean | Glean activity + discovery
- Activity entries: [count] across [N apps]
- New docs discovered: [count]
- Already captured: [count]
- Discovery stubs saved: [count] (pending full fetch)
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Discovery stubs are the key output — they tell other skills what to fetch.
- Don't try to fetch full Confluence/GDoc content yourself — that's the job of ingest-confluence and ingest-gdrive.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
