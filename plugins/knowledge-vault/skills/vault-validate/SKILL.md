---
name: vault-validate
description: Post-wiki-update validation -- compares wiki state against the Glean sweep benchmark, identifies gaps, fills them with targeted ingest + mini wiki update. Falls back to basic staleness checks if Glean is unavailable.
---

You are a validation skill for a Knowledge Vault. You run AFTER Phase 2 (wiki update) and BEFORE Phase 3 (daily brief). Your job is to ensure the wiki accurately reflects reality before the brief reads it.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Why This Exists

The vault's ingest skills have blind spots — queries that miss things, sources that don't get checked, stale data that persists. This skill closes that gap by comparing what the wiki says against external evidence and correcting discrepancies.

## Mode Detection

Check `vault.yaml`:
- If `validation.glean_sweep: true` AND a Glean sweep file exists for today → run **Full Validation** (Steps 1-7)
- Otherwise → run **Basic Validation** (Steps 8-10 only)

---

## FULL VALIDATION (requires Glean sweep)

### Step 1: Read the Glean Sweep

Read `sources/documents/glean-sweep-YYYY-MM-DD.md` (today's date). Parse each item in the target list.

### Step 2: Check Coverage — Activity & Project Updates

For each item in the Activity and Project Updates sections:
1. Search `wiki/` pages for key terms (use Grep)
2. Check for a corresponding source file from today's ingest

Mark each item:
- `COVERED` — wiki reflects this with recent Changelog entry
- `PARTIAL` — wiki page exists but doesn't reflect this specific update
- `MISSING` — no trace in wiki or today's sources

### Step 3: Check Coverage — Resolutions

For each item in the Resolutions section:
1. Check `wiki/threads/overdue-commitments.md` — still listed as open?
2. Check relevant project/people pages — still showing as pending?

If the sweep says resolved but wiki says open → **STALE**.

### Step 4: Check Coverage — Decisions & Commitments

For each decision or commitment in the sweep:
1. Check `wiki/decisions/` and `wiki/projects/` — captured?
2. New commitments not in wiki → `MISSING`

### Step 5: Fill Gaps

For each MISSING or STALE item:

**MISSING items**: Determine the source, fetch it via MCP, save to `sources/`:
- Confluence page → `getConfluencePage` → `sources/confluence/`
- Slack thread → `slack_read_thread` → `sources/slack/`
- Google Doc → Glean `read_document` → `sources/documents/`
- Gmail → `gmail_read_message` → `sources/documents/`
- Meeting → `get_meetings` → `sources/meetings/`

**STALE items**: The resolution signal IS the source. Save to `sources/documents/vault-resolutions-YYYY-MM-DD.md`:
```yaml
---
title: Vault Resolutions -- YYYY-MM-DD
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
purpose: resolution signals from validation
---
```

### Step 6: Mini Wiki Update

For each gap-fill source created in Step 5:
1. Read the source
2. Update the wiki page (add info, update status, mark resolved)
3. Add source to `sources:` frontmatter, update `updated:` date and Changelog

### Step 7: Save Validation Report

Save to `sources/documents/vault-validation-YYYY-MM-DD.md` with coverage summary and gap-fill actions.

---

## BASIC VALIDATION (always available)

Run these checks even without a Glean sweep:

### Step 8: Staleness Check

For each wiki page with `type: project` or `type: thread`:
- If `updated:` is more than 7 days ago, flag as potentially stale
- Check if any source file mentions this entity more recently
- If yes → the wiki missed an update; log it

### Step 9: Orphan Commitment Check

Read `wiki/threads/overdue-commitments.md` (if it exists):
- For each open commitment, check if a source file from the last 7 days mentions it as resolved
- Check if the user's task tracker (Notion/Linear/Jira) shows it completed
- Mark resolved items

### Step 10: Source-Wiki Gap Check

Compare `sources/` files from the last 48 hours against wiki page Changelogs:
- For each recent source file, check if any wiki page's Changelog references it
- Flag source files that were ingested but never processed by vault-daily-sync

---

## Return Summary

Return:
- Validation mode: full / basic
- Items validated: [count]
- Gaps found: [count]
- Gaps filled: [count]
- Stale items corrected: [count]
- Still unresolved: [count]
- Source files created: [list]
- Wiki pages updated: [list]

## Rules
- **Raw source first** — every gap-fill writes to `sources/` before touching `wiki/`
- Don't fabricate information — if evidence is ambiguous, flag as "needs confirmation"
- Prioritize: STALE items first (they cause most damage), then MISSING project updates, then MISSING activity
- This skill should complete in under 10 minutes
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
