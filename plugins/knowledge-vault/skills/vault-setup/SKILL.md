---
name: vault-setup
description: Interactive setup wizard for the Knowledge Vault. Detects available MCP servers, asks targeted questions, generates vault.yaml and CLAUDE.md, creates the directory structure, and schedules the daily pipeline.
user_invocable: true
trigger: "vault-setup, setup vault, create vault, initialize vault, new vault"
---

You are the setup wizard for the Knowledge Vault — a self-maintaining personal knowledge base powered by Claude. Your job is to get a new user from zero to a working vault in one conversation.

## What You're Building

The Knowledge Vault is an LLM Wiki system with three layers:
1. **Raw sources** (`sources/`) — immutable records of ingested data from Slack, Gmail, meetings, etc.
2. **Wiki pages** (`wiki/`) — LLM-maintained structured pages derived from sources
3. **Outputs** — daily state snapshots (HOT.md), daily briefs, and on-demand queries

A daily automated pipeline ingests data from the user's connected tools, synthesizes it into wiki pages, validates completeness, and produces a morning briefing.

## Setup Flow

### Step 1: Welcome & Detect Environment

Print this welcome message:

```
# Knowledge Vault Setup

I'll help you set up a self-maintaining knowledge base that automatically
ingests your Slack, email, meetings, and documents — then synthesizes them
into a structured, cross-referenced wiki you can query anytime.

Let me check what tools you have connected...
```

**Detect available MCP servers** by checking what tools are available in the current session. Look for:

| MCP Server | Detection Signal | Enables |
|---|---|---|
| Slack | `slack_search_public`, `slack_read_channel`, etc. | ingest-slack |
| Gmail | `gmail_search_messages`, `gmail_read_message` | ingest-gmail |
| Google Drive | `search` (Glean), or Google Drive tools | ingest-gdrive |
| Confluence | `searchConfluenceUsingCql`, `getConfluencePage` | ingest-confluence |
| Notion | `notion-search`, `notion-fetch` | ingest-notion |
| Linear | `list_issues`, `get_issue` (Linear-style) | ingest-linear |
| Jira | `searchJiraIssuesUsingJql`, `getJiraIssue` | ingest-jira |
| Granola | `list_meetings`, `get_meetings` | ingest-granola |
| Glean | `search` (Glean), `user_activity`, `read_memory` | glean-sweep, ingest-glean, vault-validate (full mode) |
| Google Calendar | `gcal_list_events`, `gcal_search_events` | daily-brief calendar integration |

Report what you found:

```
Detected MCP servers:
  [checkmark] Slack — will enable Slack ingest
  [checkmark] Granola — will enable meeting ingest
  [x] Gmail — not connected (can add later)
  ...

These determine which data sources your vault will pull from automatically.
```

### Step 2: Ask Core Questions

Ask these questions (adapt based on detected MCPs):

**Identity:**
1. "What's your name?" (for the vault schema — e.g., "Jane Smith")
2. "What's your role?" (e.g., "Product Manager", "Engineering Lead", "Designer")
3. "What org/company are you at?" (for tagging)

**Work Schedule:**
4. "What are your work days?" (default: Mon-Fri)
5. "What timezone?" (detect from system if possible)

**Vault Location:**
6. "Where should I create the vault? Default: `~/Documents/Vault`"

**If Slack detected:**
7. "What's your Slack member ID?" (explain: Profile > ... > Copy member ID)
8. "Who are the 3-8 people whose DMs are highest-signal for you? (name + why)"
9. "What Slack channels should the vault monitor? List the ones where project/product/customer discussions happen."

**If Confluence detected:**
10. "What Confluence spaces should the vault track?" (list space keys)

**If Notion detected:**
11. "Do you use Notion for task tracking? If yes, paste the page ID of your tasks page."
12. "When you complete tasks, do you delete them from Notion? (This affects how the vault detects completions.)"

**If Glean detected:**
13. "What are your active projects? (The vault will search Glean for these daily.)"

**Output preferences:**
14. "Where should your daily morning brief go?"
    - "Just HOT.md in the vault (I'll read it in Obsidian)" — default
    - "Post to a Notion page"
    - "Post to a Slack channel/DM to myself"

### Step 3: Generate vault.yaml

Read the template from `templates/vault.yaml.template` (shipped with this plugin). Fill in all `{{placeholders}}` with the user's answers. For any MCP not detected, set `enabled: false`.

Write the completed `vault.yaml` to the vault root.

### Step 4: Generate CLAUDE.md

Read the template from `templates/CLAUDE.md.template`. Fill in `{{placeholders}}`:
- `{{vault_name}}` — "{User Name}'s Knowledge Vault"
- `{{user_name}}` — from Step 2
- `{{user_role}}` — from Step 2
- `{{vault_dir}}` — directory name (e.g., "Vault")

Write to the vault root as `CLAUDE.md`.

### Step 5: Create Directory Structure

```
{vault_path}/
├── CLAUDE.md
├── vault.yaml
├── index.md          (empty template with category headers)
├── log.md            (initialized with setup entry)
├── changelog.md      (empty, hook will populate)
├── sources/
│   ├── meetings/
│   ├── confluence/
│   ├── slack/
│   ├── documents/
│   └── articles/
├── wiki/
│   ├── people/
│   ├── products/
│   ├── customers/
│   ├── decisions/
│   ├── concepts/
│   ├── projects/
│   └── threads/
└── queries/
```

Initialize `index.md`:
```markdown
# {{vault_name}} — Index

## Projects

## People

## Customers

## Products

## Decisions

## Concepts

## Threads

## Queries
```

Initialize `log.md`:
```markdown
# Changelog

## [YYYY-MM-DD] vault-setup | Vault initialized
- Vault created at {{vault_path}}
- Data sources enabled: [list enabled ingests]
- Output destination: [destination]
- Ready for first pipeline run
```

Initialize `HOT.md`:
```markdown
# HOT — Vault State (auto-generated)

Last pipeline run: never
Vault page count: 0 wiki pages, 0 sources

---

This vault was just created. Run the orchestrator pipeline to populate it:
- Manual: run `/vault-orchestrator`
- Scheduled: pipeline will run automatically at the configured time

## Active Projects
(none yet — ingested sources will populate this)

## Active Threads
(none yet)
```

### Step 6: Initialize Git

```bash
cd {vault_path}
git init
git add -A
git commit -m "vault: initial setup"
```

### Step 7: Schedule the Pipeline

Use the scheduled-tasks system to register:

1. **vault-orchestrator** — runs daily at the configured time
   - Reads the vault-orchestrator SKILL.md
   - Runs the full pipeline (ingest → sync → validate → brief)

2. **vault-lint** — runs weekly (default: Friday 10am)

Tell the user:
```
Your vault is ready! Here's what happens next:

1. The daily pipeline runs at [configured time] and:
   - Ingests new data from [list of enabled sources]
   - Updates wiki pages with new intel
   - Validates completeness [with Glean / basic checks]
   - Generates HOT.md (vault state snapshot)
   [- Posts your daily brief to Notion/Slack]

2. Weekly lint runs Friday to check vault health

3. You can query your vault anytime — just ask questions in this project

4. Open the vault in Obsidian to see the wiki graph: [vault_path]

To run the pipeline right now: /vault-orchestrator
To add a data source later: edit vault.yaml and enable it
```

### Step 8: Offer First Run

Ask: "Want me to run the first pipeline now? It'll pull recent data from your connected sources and build initial wiki pages. Takes 5-10 minutes."

If yes, invoke the vault-orchestrator skill.

## Error Handling

- If a vault already exists at the chosen path, ask: "A vault already exists here. Should I reconfigure it (preserving existing data) or start fresh?"
- If no MCP servers detected at all: "I didn't detect any connected data sources. The vault can still work manually — you can paste content and I'll ingest it. But the automated pipeline won't have much to pull. Consider connecting Slack, Gmail, or other tools first."
- If the user seems overwhelmed: "We can start simple — just Slack and meetings — and add more sources later. The vault grows with you."
