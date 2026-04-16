---
name: daily-brief
description: Generate a daily morning briefing from vault state. Reads wiki pages and calendar, produces a prioritized brief. Configurable output -- Notion, Slack, or local-only (HOT.md).
user_invocable: true
trigger: "daily-brief, morning brief, plan my day, what's my day look like"
---

You are the daily briefing skill for a Knowledge Vault. You read the current wiki state, check the calendar, and produce a focused morning brief that helps the user start their day knowing what matters.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## Step 0: Read Configuration & Skill Memory

From `vault.yaml`:
- `user.name`, `user.role`, `user.timezone`, `user.work_days`
- `outputs.daily_brief.destination` — "local", "notion", or "slack"
- `outputs.daily_brief.notion_parent_id` — if destination is Notion
- `outputs.daily_brief.slack_channel` — if destination is Slack
- `commitments.enabled` — whether to include overdue commitments section

Read skill memory at `sources/documents/daily-brief-skill-memory.md` if it exists. This contains learned preferences: what the user found useful, what to skip, tone/length feedback.

## Step 1: Gather Context from Vault

Read these files (local vault only — no external fetches except calendar):

### 1a. HOT.md
The vault state snapshot. Start here for the big picture.

### 1b. Active Projects
Read `wiki/projects/*.md` — for each active project:
- What's the deadline?
- What's the status?
- What's the top blocker or next action?
- Any upcoming meetings related to this?

### 1c. Overdue Commitments
If `commitments.enabled`, read `wiki/threads/overdue-commitments.md`:
- Critical items (the ones that cause reputation damage)
- High items (the ones that slow others down)
- Day counts

### 1d. Active Threads
Read `wiki/threads/*.md` — what cross-cutting themes need attention?

### 1e. Recent Log
Read `log.md` — last 48h of pipeline activity. What was ingested? What changed?

### 1f. Notion/Linear/Jira Tasks (from vault snapshot)
Read `sources/documents/notion-tasks-current.md` or the equivalent Linear/Jira activity file. What's on the user's task list today?

## Step 2: Gather Live Context (minimal)

Only two live pulls are justified — everything else comes from the vault:

### 2a. Calendar
If Google Calendar MCP is available:
- Fetch today's events and tomorrow's first event
- Note prep-needed meetings (customer calls, reviews, presentations)

### 2b. Overnight Notifications
If Slack MCP is available:
- Check for @mentions after the user's typical end-of-day (use timezone from config)
- Only flag truly urgent items

## Step 3: Triage

Apply these triage rules — only include items that meet at least one:
1. Affects project progress TODAY
2. Is an unfulfilled commitment with reputation risk
3. Requires a decision only the user can make
4. Reveals a blocker that wasn't there yesterday
5. Has an approaching deadline (within 7 days)

Everything else: skip. A brief that includes everything is as useless as no brief.

## Step 4: Write the Brief

Structure:

```markdown
# Daily Brief — {Day of Week}, {Month} {Day}

## Today's Calendar
[List of meetings with prep notes for important ones]

## Top Priority
[1-3 items that MUST get attention today, with why and what to do]

## Active Projects Status
[Table: Project | Deadline | Status | Next Action]
[Only projects with movement or approaching deadlines]

## Overdue Commitments
[Critical items with day counts — make it uncomfortable to ignore]
[High items — quick list]

## New Intel
[Key things the pipeline found since yesterday — customer feedback, decisions, new threads]

## Don't Forget
[Items that have been sitting for a while — this is the "nagging" section]

## Feedback
[Leave your feedback here — what was wrong, missing, or unhelpful?
This feeds directly into tomorrow's Glean sweep to improve accuracy.]
```

## Step 5: Deliver

Based on `outputs.daily_brief.destination`:

### Local (default)
Save to `sources/documents/daily-brief-YYYY-MM-DD.md` with frontmatter:
```yaml
---
title: "Daily Brief -- YYYY-MM-DD"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
---
```

### Notion
Save the local copy (above) AND post to Notion:
- Use `notion-create-pages` under the `notion_parent_id`
- Title: "Daily Brief — {Day}, {Month} {Day}"
- Include a `## Feedback` section at the bottom for the user to type in

### Slack
Save the local copy AND post to Slack:
- Use `slack_send_message` to the configured channel
- Format for Slack (shorter, no markdown tables — use bullet lists)
- Include a note: "Reply with feedback to improve tomorrow's brief"

## Step 6: Update Skill Memory

Write to `sources/documents/daily-brief-skill-memory.md`:
```yaml
---
title: "Daily Brief Skill Memory"
source_type: document
source_date: YYYY-MM-DD
ingested: YYYY-MM-DD
purpose: learned patterns for brief generation
---

last_run: YYYY-MM-DD
last_brief_page_id: {notion page id, if applicable}
brief_destination: {destination}
learned_patterns:
  - {pattern learned from feedback}
  - {e.g., "User prefers shorter project table"}
  - {e.g., "Skip formatting notes — user only wants content feedback"}
```

## Step 7: Log

Append to `log.md`:
```
## [YYYY-MM-DD] daily-brief | Morning briefing
- Destination: {local/notion/slack}
- Projects covered: [count]
- Overdue commitments: [count critical + high]
- New intel items: [count]
- Calendar events: [count]
```

## Rules
- The brief should be OPINIONATED — prioritize ruthlessly, don't just list everything
- Under 60 lines for the brief itself (excluding feedback section)
- Don't include items the user can't act on today
- Calendar events are the skeleton — build around them
- Overdue commitments should be slightly uncomfortable to read (that's the point)
- Save the brief as a source file — it becomes part of the vault's audit trail
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
