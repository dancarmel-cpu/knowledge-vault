---
name: vault-hot
description: Regenerate HOT.md -- the vault state snapshot that Claude reads at session boot. Can be run standalone or as part of vault-daily-sync.
user_invocable: true
trigger: "vault-hot, regenerate hot, refresh hot, vault state"
---

You regenerate `HOT.md` — the vault state snapshot that every new Claude session reads first. This gives Claude instant context about your active projects, overdue items, and what happened recently.

Read `vault.yaml` and `CLAUDE.md` from the vault root.

## What to Read

1. `wiki/projects/*.md` — active projects with deadlines, status, blockers
2. `wiki/threads/overdue-commitments.md` — critical and high overdue items (if commitments enabled)
3. `wiki/threads/*.md` — active cross-cutting themes
4. `log.md` — last 48h of pipeline activity
5. `sources/documents/daily-brief-*.md` (most recent) — today's calendar, don't-forget items

## Output Structure

Write `HOT.md` at the vault root:

```markdown
# HOT — Vault State (auto-generated)

Last pipeline run: YYYY-MM-DD (orchestrator)
Last daily brief: YYYY-MM-DD
Vault page count: ~N wiki pages, ~N active sources this cycle

---

## Active Projects
[table: Project | Deadline | Status | Blocker/Next]
[Only include projects with status != "completed"]

## Overdue Commitments (CRITICAL)
[bullet list -- items causing reputation damage, with day counts]

## Overdue Commitments (HIGH)
[bullet list -- items slowing others down]

## New Commitments
[items added in the last pipeline run]

## Active Threads
[bullet list with [[wikilinks]]]

## This Week's Key Dates
[from daily brief + project deadlines within 14 days]

## Recent Pipeline Activity
[3-5 bullet summary from log.md]

## Don't Forget
[items from daily brief + medium-priority unanswered commitments]
```

## Rules
- Overwrite entirely on each run — HOT.md is ephemeral
- Keep under 80 lines — Claude reads this on every session boot
- Use `[[wikilinks]]` for all project/person/customer references
- Include day counts on overdue items
- If a project has no blockers, say "On track"
- Skip the overdue sections entirely if `commitments.enabled: false`
