---
name: ingest-gmail
description: Ingest Gmail activity into vault raw sources -- sent and received emails filtered for product/customer/decision relevance. Requires Gmail MCP (gmail_search_messages, gmail_read_message).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull relevant emails and save them as raw source files in `sources/documents/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for identifying sent messages
- `ingests.gmail.key_contacts` — email addresses of high-signal contacts
- `ingests.gmail.filter_keywords` — topics that make an email worth saving

Read `sources/documents/.gmail-last-ingest` if it exists. If missing, look back 48 hours.

## Step 1: Search Emails

### 1a. Emails you SENT (highest signal)
`gmail_search_messages` with `from:me after:{last_ingest_date}`
Your sent emails reveal commitments, decisions, and context.

### 1b. Emails FROM key contacts
For each email in `ingests.gmail.key_contacts`:
`gmail_search_messages` with `from:{email} after:{last_ingest_date}`

### 1c. Customer/project threads
`gmail_search_messages` with keyword queries from `ingests.gmail.filter_keywords`:
- `{keyword} after:{last_ingest_date}` for each keyword

## Step 2: Filter & Save

For each email thread, read the full message with `gmail_read_message`.

**SAVE** if the email:
- Contains a decision, commitment, or action item
- References a customer, project, or product by name
- Is a substantive discussion (not auto-notifications, newsletters, or CC-only threads)
- Matches any of the `filter_keywords`

**SKIP** if the email:
- Is an automated notification (calendar, CI/CD, monitoring)
- Is a newsletter or marketing email
- Is social/casual with no project relevance
- You were only CC'd with no relevance to your work

### Save to monthly file

Check if `sources/documents/gmail-{month}-{year}.md` exists:
- If yes: append under `### YYYY-MM-DD` date header, then per-thread
- If no: create with frontmatter:
```yaml
---
title: "Gmail Activity -- {Month} {Year}"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

For each thread, save:
```
#### {Subject line}
**From**: {sender} | **To**: {recipients} | **Date**: {date}

{Full email body — verbatim, unabridged. Do NOT summarize or compress. The wiki synthesis step (vault-daily-sync) will extract meaning later. Every word of the original is a potential source for entity extraction — job titles, commitments, project names, and context are all in the detail that gets lost in summaries.}
```

## Step 3: Update Ingest Timestamp

Write current ISO timestamp to `sources/documents/.gmail-last-ingest`

## Step 4: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-gmail | Gmail raw ingest
- Sent emails captured: [count]
- Key contact emails: [count]
- Keyword matches: [count]
- Files created/updated: [list]
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Save the complete email body verbatim — no summarization, no excerpting. Length is fine. The pipeline reads these raw files at Phase 2; compression is vault-daily-sync's job, not yours.
- If an email thread has multiple messages, save each message in full.
- Skip auto-generated emails (calendar invites, CI notifications).
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
