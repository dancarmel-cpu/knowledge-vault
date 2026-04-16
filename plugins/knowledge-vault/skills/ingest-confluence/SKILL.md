---
name: ingest-confluence
description: Ingest Confluence pages into vault raw sources -- pages you edited, pages in your tracked spaces. Requires Atlassian MCP (searchConfluenceUsingCql, getConfluencePage).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull relevant Confluence pages and save them as raw source files in `sources/confluence/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for CQL queries
- `ingests.confluence.cloud_id` — Confluence Cloud ID
- `ingests.confluence.spaces` — list of space keys to monitor

Read `sources/confluence/.last-ingest` if it exists. If missing, look back 48 hours.

## Step 1: Search for Modified Pages

Use `searchConfluenceUsingCql` with these queries:

### 1a. Pages you edited
```cql
contributor = currentUser() AND lastModified >= "{last_ingest_date}"
```

### 1b. Pages in tracked spaces
For each space in `ingests.confluence.spaces`:
```cql
space = "{space_key}" AND lastModified >= "{last_ingest_date}"
```

## Step 2: Filter

**SAVE** if the page is:
- A product brief, epic, or spec
- A customer pipeline or requirements page
- A design doc or architecture decision
- A project status page or roadmap
- A meeting notes page with action items

**SKIP**:
- Template pages with no filled content
- Auto-generated pages (Jira syncs, bot pages)
- Pages with only minor formatting changes

## Step 3: Fetch & Save

For each page to save:
- Use `getConfluencePage` to fetch content (request markdown format if available)
- Save to `sources/confluence/{page-title-slugified}-{YYYY-MM-DD}.md`:

```yaml
---
title: "{Page Title}"
source_type: confluence
source_date: YYYY-MM-DD
source_url: {page URL}
space: {space key}
ingested: YYYY-MM-DD
---
```

Then the **complete page content — verbatim, unabridged**. Every heading, every paragraph, every table cell, every bullet. Do NOT summarize or compress any section. vault-daily-sync is the synthesis step; ingest is raw capture only.

### Deduplication
Check if a file with the same slug already exists:
- If content has meaningfully changed: save as new dated version
- If same: skip

## Step 4: Update Ingest Timestamp

Write current ISO timestamp to `sources/confluence/.last-ingest`

## Step 5: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-confluence | Confluence raw ingest
- Pages found: [count]
- Saved (new/updated): [count] ([titles])
- Spaces covered: [list]
- Skipped: [count]
```

## Rules
- ONLY save to `sources/confluence/`. Never touch `wiki/`.
- Save the complete page content verbatim — no summarization, no excerpting. Full text only, including all tables, lists, and inline formatting you can capture.
- Don't re-save pages that haven't meaningfully changed.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
