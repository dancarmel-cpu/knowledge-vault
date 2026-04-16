---
name: ingest-claude-conversations
description: Ingest significant Claude Code sessions and decisions into vault raw sources. Reads local Claude session data and optionally a cowork Slack channel.
---

You are an ingest skill for a Knowledge Vault. Your ONLY job is to capture significant Claude conversations and save them as raw source files in `sources/documents/`. You do NOT update wiki pages.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration

From `vault.yaml`:
- `user.name` — for identifying sessions
- `ingests.claude_conversations.cowork_channel` — Slack channel for Claude cowork logs (optional)

Read `sources/documents/.claude-conversations-last-ingest` if it exists.

## Step 1: Check Glean Memory (if Glean available)

If Glean MCP is available:
- Use `read_memory` to pull the user's Glean profile
- Check for `ClaudeCode` recent conversations, decisions, knowledge
- Note any new sessions or decisions not already in the vault

## Step 2: Check Cowork Slack Channel (if configured)

If `cowork_channel` is set and Slack MCP is available:
- Read the channel for the last 24-48 hours
- Extract substantive session summaries (not routine debugging)

## Step 3: Check Local Claude Plans

Check `~/.claude/plans/` for any plan files created since last ingest. Plans often capture architecture decisions and implementation strategies worth preserving.

## Step 4: Filter & Save

**SAVE** sessions that involved:
- Strategy, research, or analysis
- System design or architecture decisions
- Knowledge synthesis (cross-referencing multiple sources)
- Significant document creation (decks, briefs, specs)
- Vault/skill development

**SKIP**:
- Routine Q&A or debugging
- Quick file edits or formatting
- Test runs

### Save to monthly file
Append to `sources/documents/claude-conversations-{month}-{year}.md`:

```yaml
---
title: "Claude Conversations -- {Month} {Year}"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

For each significant session, save a **detailed** session log — not a 2-3 sentence summary. Sessions are inherently already summaries (no raw transcript is available), so push the other direction: include as much recoverable context as possible.

```
### YYYY-MM-DD: {Topic}
**Type**: {strategy/research/analysis/system-design/document-creation}
**Duration/scope**: {rough estimate — quick session, full hour, multi-session}

**What was discussed** (comprehensive):
{Paragraph or bulleted narrative — include named entities (people, projects, customers, systems), specific questions raised, hypotheses explored, conclusions reached. More detail is always better. Write enough that someone reading this in 3 months understands exactly what happened.}

**Decisions made** (with rationale):
{Each decision as: DECISION: [what] — because [why]. Include alternatives considered and why they were rejected. These are the highest-value items.}

**Open questions / next steps**:
{Unresolved items, planned follow-ups, things to revisit}

**Artifacts created or modified**:
{File paths, document titles, wiki pages updated}

**Named entities found**:
{People mentioned: [names + roles if known]}
{Projects/initiatives: [names]}
{Customers/accounts: [names]}
```

For major sessions that produced substantial output (decks, specs, architectural decisions), ALSO save a standalone file:
`sources/documents/claude-session-{YYYY-MM-DD}-{topic-slug}.md`

The goal is maximum recoverable detail — Claude sessions can't be replayed, so every specific fact, decision, and entity must be captured at ingest time. Unlike other sources where verbatim capture is possible, here you must reconstruct from memory; make it count.

## Step 5: Check for Memory Drift

If both Glean memory and vault wiki exist for the same entity:
- Compare what Glean says vs. what the vault wiki says
- If they diverge, flag in the save file as a drift signal
- The daily-sync will process this and decide which is authoritative (vault wins)

## Step 6: Update Ingest Timestamp

Write current ISO timestamp to `sources/documents/.claude-conversations-last-ingest`

## Step 7: Log

Append to `log.md`:
```
## [YYYY-MM-DD] ingest-claude-conversations | Claude session sweep
- Sessions found: [count]
- Saved (significant): [count]
- Skipped (routine): [count]
- Memory drift signals: [count]
```

## Rules
- ONLY save to `sources/documents/`. Never touch `wiki/`.
- Only save substantive sessions — not every conversation.
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
