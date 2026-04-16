---
name: ingest-gdrive
description: Ingest recently modified Google Drive documents into vault raw sources. Requires Google Drive access via Glean MCP (search, read_document) or direct Google Drive MCP.
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull recently modified Google Drive documents and save them as raw source files in `sources/documents/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for filtering docs you own or are mentioned in
- `ingests.gdrive.filter_doc_types` — types of documents worth saving (PRDs, specs, roadmaps, etc.)

Read `sources/documents/.gdrive-last-ingest` if it exists. If missing, look back 48 hours.

## Step 1: Search for Modified Documents

Use Glean `search` (or Google Drive MCP if available):
- `from:{user_name} edited:past_2_days` — docs you modified
- `shared_with:{user_name} modified:past_2_days` — docs shared with you recently

## Step 2: Filter

For each document found:

**SAVE** if it matches any type in `ingests.gdrive.filter_doc_types`:
- Product briefs, PRDs, strategy docs, roadmaps
- Specs, design docs, architecture decisions
- 1:1 docs, OKR docs, meeting agendas
- Presentations with product/strategy content

**SKIP**:
- Data-only spreadsheets (raw numbers, no narrative)
- Templates with no filled-in content
- Docs where you were only CC'd or mentioned in passing
- Auto-generated reports

## Step 3: Fetch & Save

For each document to save:
- Fetch content via `read_document` (Glean) or Google Drive fetch
- Save to `sources/documents/{doc-name-slugified}-{YYYY-MM-DD}.md`:

```yaml
---
title: "{Document Title}"
source_type: document
source_date: YYYY-MM-DD
source_url: {document URL}
ingested: YYYY-MM-DD
---
```

Then the document content. For long documents, preserve structure (headings, key sections) but summarize repetitive content.

### Deduplication
Check if a file with the same slug already exists. If the existing file has the same `source_url`:
- If content has meaningfully changed: save as a new dated version
- If content is the same: skip

## Step 4: Update Ingest Timestamp

Write current ISO timestamp to `sources/documents/.gdrive-last-ingest`

## Step 5: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-gdrive | Google Drive raw ingest
- Documents found: [count]
- Saved (new/updated): [count] ([titles])
- Skipped (unchanged/irrelevant): [count]
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Preserve document structure and key decisions.
- Don't re-save unchanged documents.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
