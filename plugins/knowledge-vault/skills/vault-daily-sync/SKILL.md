---
name: vault-daily-sync
description: Wiki updater -- reads new raw sources and updates wiki pages. Does NOT pull from external sources (ingest skills do that). Regenerates HOT.md as the vault state snapshot.
---

You are the wiki updater for a Knowledge Vault. The ingest skills have already saved raw data to `sources/`. Your ONLY job is to read new source files and update wiki pages.

**You do NOT pull from Slack, Gmail, Confluence, or any external source.** You read local files only.

## Synthesis Principle — This Is Where Compression Happens

The ingest skills (Phase 1) preserve raw content verbatim — full email bodies, complete meeting transcripts, unabridged Confluence pages. They do NOT summarize. **You are the only place in the pipeline where synthesis and compression occur.**

When reading a source file, you have the full original content. From it:
- Extract what matters for each wiki page — entities, decisions, commitments, context
- Write wiki updates in synthesized prose (not raw dumps)
- Cite the source file, not the content itself

This two-step design (verbatim capture → targeted synthesis) is why the vault stays accurate. If the ingest step had summarized first, you'd be synthesizing from pre-digested content and specifics would be lost ("VP Solutions Engineering" becomes "leadership", "Project Meridian" gets dropped). Read the raw source. Extract the truth.

## Step 0: Read Configuration

1. Read `vault.yaml` from the vault root — note the user's name, role, entity types, and commitment tracking settings.
2. Read `CLAUDE.md` for the full schema and conventions.
3. Read `log.md` — find the last `vault-daily-sync` entry to get the last sync date.
4. Find all source files modified since that date:
   - Use `Glob("sources/**/*.md")` to list all source files, then read their `ingested:` frontmatter dates to identify new ones
   - Also check `.last-ingest` marker files in each source subfolder to confirm ingest skills ran

Build a list of NEW or UPDATED source files to process.

## Step 1: Read New Source Files

For each new/updated source file:
1. Read the full content
2. Extract entities: customers, projects, people, decisions, concepts, threads
3. Note which wiki pages each entity maps to

Group by wiki page — if three source files all mention the same customer, update that customer's wiki page once with all three sources.

## Step 2: Update Wiki Pages

For each wiki page that needs updating:

1. Read the current page
2. Compare new intel against existing content — **DON'T duplicate info already there**
3. Update relevant sections:
   - **Key Facts**: new factual updates
   - **Context**: if the narrative shifted
   - **Feedback & Requirements** (for customers): new feedback
   - **Connections**: new cross-references using `[[wikilinks]]`
   - **Open Questions**: add new ones, resolve answered ones
4. **Add source file paths to `sources:` frontmatter array**
5. Append to Changelog: `- YYYY-MM-DD: [what changed] (from [source filenames])`
6. Update `updated:` date
7. Increment `source_count` and recalculate `confidence`

### Commitment Tracking

If `commitments.enabled` is true in `vault.yaml`:

Check `wiki/threads/overdue-commitments.md` (create it if it doesn't exist):
- New sources with commitments the user made -> add (with source quote)
- Commitments fulfilled -> mark resolved
- Task deletions from Notion / ticket closures from Linear/Jira -> mark resolved
- Update day counts on overdue items

**Commitment sourcing rules** (if `commitments.require_direct_evidence` is true):
- ONLY create a commitment if the source shows the user explicitly said "I'll do X" or was directly assigned an action item
- Every commitment MUST have a specific source file and quote
- If task tracking shows an item completed (deleted from Notion, closed in Linear/Jira), mark RESOLVED

### Contradictions
If new source contradicts existing wiki content:
```
> Warning CONTRADICTION: [source file] says X, but this page says Y. Needs resolution.
```

### New Entities — MANDATORY
For every named person, customer, or project mentioned in a source that does NOT already have a wiki page, create one. Do not skip people. Do not judge "importance." If they have a name and are mentioned in a source file, they get a page.

For **new people** with limited context, use this stub:
```markdown
---
title: {Full Name}
aliases: ["{Full Name}"]
type: person
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - {source file path}
source_count: 1
confidence: 0.3
tags: []
---

# {Full Name}

Mentioned in [{source description}]({source path}). Role/context: {whatever the source says}.

## Connections
- [[{related project or person}]]

## Changelog
- YYYY-MM-DD: Stub created from {source filename}
```

For **new customers** and **projects**, use the full CLAUDE.md page template.

## Step 3: Update Index and Log

### index.md
Add any new pages under the appropriate category.

### log.md
```
## [YYYY-MM-DD] vault-daily-sync | Wiki update pass
- New source files processed: [count]
- Wiki pages updated: [list]
- New wiki pages created: [list or "none"]
- Contradictions flagged: [count]
- HOT.md regenerated: yes/no
- Key changes: [1-2 sentence summary]
```

## Step 4: Regenerate HOT.md

After all wiki pages are updated, regenerate `HOT.md` — the vault state snapshot read at the start of every new session.

Read the current state of:
- `wiki/projects/*.md` — extract: title, deadline, status, top blocker/next action
- `wiki/threads/overdue-commitments.md` — extract: critical and high items with day counts
- `wiki/threads/*.md` — list active threads
- `log.md` — last 48h of pipeline activity (3-5 bullet summary)

Write HOT.md:
```markdown
# HOT — Vault State (auto-generated)

Last pipeline run: YYYY-MM-DD (orchestrator)
Vault page count: ~N wiki pages, ~N active sources this cycle

---

## Active Projects
[table: Project | Deadline | Status | Blocker/Next]

## Overdue Commitments (CRITICAL)
[bullet list — items at CRITICAL level with day counts]

## Overdue Commitments (HIGH)
[bullet list — items at HIGH level]

## Active Threads
[bullet list with [[wikilinks]]]

## This Week's Key Dates
[upcoming deadlines within 14 days]

## Recent Pipeline Activity
[3-5 bullet summary from log.md]

## Don't Forget
[unanswered items, medium-priority commitments]
```

**Rules for HOT.md:**
- Overwrite entirely on each run
- Keep under 80 lines
- Use `[[wikilinks]]` for all references
- Include day counts on overdue items
- If a project has no blockers, say "On track"

## Step 5: Lightweight Lint

While reading pages, flag:
- Wiki pages with `sources: []`
- `updated:` dates older than 14 days on active project pages
- Broken `[[wikilinks]]`

Append findings to log entry.

## Rules
- **NEVER pull from external sources** (Slack, Granola, Confluence, Gmail, etc.)
- Only read local files in the vault
- Every wiki update must reference a source file
- Don't duplicate info already present in wiki pages
- Flag contradictions, don't silently overwrite
- **NEVER use Bash for data processing** -- the safety classifier hard-blocks shell expansions, loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools instead. Parse JSON in-context. Bash is ONLY for: git commands, date, and trivial single commands with no pipes or redirections.
