---
name: ingest-granola
description: Ingest Granola meeting notes into vault raw sources. Requires Granola MCP (list_meetings, get_meetings).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull Granola meetings and save them as raw source files in `sources/meetings/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Determine What's Already Saved

Glob `sources/meetings/*.md` to get all meetings already saved. Extract meeting dates and title slugs to build a dedup set.

Read `vault.yaml` → `ingests.granola.lookback_hours` (default: 48).

## Step 1: List Recent Meetings

Use `list_meetings` with `time_range: "custom"`, looking back the configured number of hours.

## Step 2: Filter Already-Saved

For each meeting returned:
- Build expected filename: `YYYY-MM-DD-{title-slugified}.md`
- Check if this file already exists in `sources/meetings/`
- If exists: skip
- If doesn't exist: fetch full details

### Slugification rules
- Lowercase the title
- Replace spaces with hyphens
- Remove special characters except hyphens
- Truncate to 60 characters

## Step 3: Fetch & Save New Meetings

For each meeting NOT already saved, use `get_meetings` with the meeting ID.

Save to `sources/meetings/YYYY-MM-DD-{title-slugified}.md`:

```yaml
---
title: {Meeting Title}
source_type: meeting
source_date: YYYY-MM-DD
participants: [{list of participant names}]
ingested: YYYY-MM-DD
---
```

Then the **complete, verbatim meeting notes and transcript content** below frontmatter — every word, every participant quote, every action item, every decision. Do NOT summarize, excerpt, or paraphrase. Granola transcripts are the richest raw source available; vault-daily-sync reads these in full during Phase 2 synthesis. Compressing here means losing the specific job titles, exact commitments, and named projects that make the wiki accurate.

## Step 4: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-granola | Granola meeting sweep
- Meetings checked: [count]
- Already saved: [count]
- New meetings saved: [count] ([titles])
```

## Rules
- ONLY save to `sources/meetings/`. Never touch `wiki/`.
- Don't save meetings with no substantive content (empty body).
- Source files are immutable once created.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
