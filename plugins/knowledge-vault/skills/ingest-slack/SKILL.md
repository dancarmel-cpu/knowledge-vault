---
name: ingest-slack
description: Ingest Slack activity into vault raw sources -- DMs, channels, mentions. Requires Slack MCP (slack_search_public_and_private, slack_read_channel).
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to pull Slack data and save it as raw source files in `sources/slack/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.slack_user_id` — your Slack member ID
- `ingests.slack.dm_contacts` — list of people whose DMs to track (name, user_id, why)
- `ingests.slack.channels` — list of channels to monitor (name, id, topic)
- `ingests.slack.lookback_hours` — how far back to check (default: 24)

Read `sources/slack/.last-ingest` if it exists for the last run timestamp. If missing, use lookback_hours.

## Step 1: Gather Slack Data (parallel)

### 1a. Your @mentions
`slack_search_public_and_private` with `<@{slack_user_id}> after:{last_ingest_date}`
Highest-signal items — someone explicitly tagged you.

### 1b. Your sent messages
`slack_search_public_and_private` with `from:<@{slack_user_id}> after:{last_ingest_date}`
Outbound messages reveal commitments, decisions, and context.

### 1c. Key DM channels
For each contact in `ingests.slack.dm_contacts`:
- Read recent messages using `slack_read_channel` with the DM channel, `oldest` set to last ingest timestamp

### 1d. Key product/team channels
For each channel in `ingests.slack.channels`:
- Read recent messages using `slack_read_channel` with `oldest` set to last ingest timestamp

### 1e. Saved/starred items
`slack_search_public_and_private` with `is:saved after:{last_ingest_date}` — things you explicitly bookmarked.

## Step 2: Filter & Save

**SAVE** if the message:
- Contains a decision, commitment, or action item
- References a customer, project, or product feature by name
- Is a substantive question or answer (not "ok", "thanks", thumbs-up)
- Contains a link to a doc, PR, or page
- Is in a language other than English (often contains project context in bilingual teams)

**SKIP** if the message:
- Is a reaction-only or emoji-only response
- Is a bot notification (CI/CD, monitoring, etc.)
- Is casual social chat with no project relevance

### Save to files

**DMs**: For each person with substantive messages:
- Check if `sources/slack/{your-name}-{their-name}-dm-{month}-{year}.md` exists
- If yes: append under `### YYYY-MM-DD` date header
- If no: create with frontmatter:
```yaml
---
title: "Slack DM: {Your Name} & {Their Name} -- {Month} {Year}"
source_type: slack
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

**Channels**: For each channel with substantive threads:
- Check if `sources/slack/{channel-name}-channel-{month}-{year}.md` exists
- If yes: append under date header
- If no: create with frontmatter

**Mentions**: Save into the relevant DM or channel file (don't create separate mentions file).

### Message format (verbatim)

For each saved message/thread, use this format:
```
**{author-display-name}** [{HH:MM}]:
{Full message text — verbatim, unedited}

  ↳ **{reply-author}** [{HH:MM}]: {Full reply text — verbatim}
```

**Critical**: Preserve the complete message text exactly as written. Do NOT:
- Paraphrase or summarize any message
- Abbreviate long messages
- Replace specifics with generalizations ("discussed the project" instead of the actual content)

The filter in Step 2 decides WHAT to save. Once you decide to save something, capture it in full. vault-daily-sync reads these raw files and extracts meaning — it needs the actual words, not your interpretation of them.

## Step 3: Update Ingest Timestamp

Write current ISO timestamp to `sources/slack/.last-ingest`

## Step 4: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-slack | Slack raw ingest
- DMs captured: [count] people ([names])
- Channels captured: [count] ([names])
- @mentions: [count]
- Starred items: [count]
- Files created/updated: [list]
```

## Rules
- ONLY save to `sources/slack/`. Never touch `wiki/`.
- Source files are append-only within a month. Don't overwrite existing content.
- If a DM or channel has zero substantive messages, skip it.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
