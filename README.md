# Knowledge Vault

A self-maintaining personal knowledge base powered by Claude Code. Raw sources go in, structured wiki pages come out, everything stays cross-referenced and current.

Built on the [LLM Wiki pattern](https://karpathy.ai/blog/frictionless.html) — three immutable layers, daily automated ingestion, confidence-scored evidence, and a self-correcting validation loop.

## What It Does

Every day, the Knowledge Vault:

1. **Ingests** data from your connected tools (Slack, Gmail, meetings, Confluence, Notion, and more)
2. **Synthesizes** raw data into structured wiki pages — people, projects, customers, decisions, concepts
3. **Validates** its own completeness against a cross-app benchmark (via Glean, if available)
4. **Corrects** stale data using resolution signals (completed tasks, sent emails, closed tickets)
5. **Generates** a prioritized morning brief and a vault state snapshot (HOT.md)

You get an always-current, evidence-backed knowledge base that you can query anytime — and it keeps itself up to date without you doing anything.

## Core Concepts

### Three-Layer Architecture
- **Sources** (`sources/`) — immutable raw data. The audit trail. Never modified after creation.
- **Wiki** (`wiki/`) — LLM-maintained structured pages derived from sources. Every claim traces back to a source file.
- **Outputs** — HOT.md (state snapshot), daily briefs, on-demand queries.

### Source-First Rule
No wiki page can be updated without the underlying data existing as a source file first. This prevents hallucination and creates an unbreakable audit trail.

### Confidence Scoring
Every wiki page carries a confidence score (0.0-1.0) based on how many sources support it and how strong they are. A single passing mention scores 0.3. Multiple corroborating sources across tools scores 0.9.

### Self-Correcting Validation
The Glean sweep (Phase 0) establishes what actually happened. After ingestion and wiki updates, the validate step compares reality against the wiki and fills gaps. Stale items get corrected. Missing intel gets fetched. The vault improves every cycle.

### Feedback Loop
Leave feedback on your daily brief and the next pipeline run reads it, converts it into targeted queries, and fixes the blind spots. The system learns what you care about.

### Commitment Tracking
The vault tracks your explicit commitments (requiring direct evidence — a quote or assignment) and maintains an overdue items page with day counts. Task completions from Notion/Linear/Jira are treated as resolution signals.

## Installation

### Prerequisites
- **Claude Code** — Desktop app (Mac/Windows) or CLI
- At least one data source connected as an MCP server (Slack, Gmail, Granola, etc.)
- (Recommended) [Obsidian](https://obsidian.md) for browsing the wiki graph

---

### Option A: Claude Code Desktop (recommended)

**Step 1 — Add the marketplace**

Open Claude Code Desktop. Go to **Settings > Plugins > Manage Marketplaces** and add:

```
dancarmel-cpu/knowledge-vault
```

Or from the built-in terminal inside Desktop:
```bash
claude plugin marketplace add dancarmel-cpu/knowledge-vault
```

**Step 2 — Install the plugin**

Go to **Settings > Plugins** and enable **knowledge-vault**. Or from terminal:
```bash
claude plugin install knowledge-vault@knowledge-vault-marketplace
```

**Step 3 — Run the setup wizard**

Start a new conversation in Claude Code Desktop and type:
```
/vault-setup
```

The wizard will:
1. Detect your connected MCP servers (Slack, Gmail, Granola, Confluence, etc.)
2. Ask a few questions about your role, key contacts, and channels
3. Generate your `vault.yaml` config and `CLAUDE.md` schema
4. Create the full vault directory structure
5. Schedule the daily pipeline

**Step 4 — First pipeline run**

In the same conversation (or a new one), type:
```
/vault-orchestrator
```

This pulls recent data from all your enabled sources and builds your initial wiki. Takes ~10 minutes.

**Step 5 — Open in Obsidian**

Point Obsidian at your vault folder (default: `~/Documents/Vault`). You'll see the knowledge graph immediately.

---

### Option B: Claude Code CLI (terminal)

**Step 1 — Add the marketplace and install**
```bash
claude plugin marketplace add dancarmel-cpu/knowledge-vault
claude plugin install knowledge-vault@knowledge-vault-marketplace
```

**Step 2 — Run setup**
```bash
cd ~/Documents/Vault    # or wherever you want the vault
claude
```
Then inside the Claude session:
```
/vault-setup
```

**Step 3 — First pipeline run**
```
/vault-orchestrator
```

**Step 4 — Open in Obsidian**

Point Obsidian at the vault folder to browse the wiki graph.

---

### After Installation

Your vault runs automatically on the schedule you configured (default: 8am weekdays). You can also:
- Run `/vault-orchestrator` anytime to trigger a manual pipeline run
- Run `/vault-lint` for a weekly health check
- Run `/daily-brief` to generate a morning briefing on demand
- Just ask questions — Claude reads from the wiki automatically

## Architecture

```
External Sources (Slack, Gmail, GDrive, Confluence, Granola, Notion, Linear, Jira)
        |
        v  PHASE 0: glean-sweep (optional)
   Completeness benchmark
        |
        v  PHASE 1: Parallel ingest (only enabled sources)
   sources/  <-- raw, immutable
        |
        v  PHASE 2: vault-daily-sync
    wiki/  <-- LLM-maintained, cross-linked
    HOT.md <-- vault state snapshot
        |
        v  PHASE 2.5: vault-validate (optional)
    wiki/  <-- gaps filled, stale data corrected
        |
        v  PHASE 3: daily-brief
   Output (Notion / Slack / local)
```

### Pipeline Phases

| Phase | Skill | What It Does | Required? |
|-------|-------|-------------|-----------|
| 0 | `glean-sweep` | Cross-app activity benchmark | If Glean connected |
| 1 | `ingest-*` (parallel) | Pull raw data from each source | Per source |
| 2 | `vault-daily-sync` | Synthesize sources into wiki + HOT.md | Always |
| 2.5 | `vault-validate` | Compare wiki vs reality, fill gaps | If Glean connected |
| 3 | `daily-brief` | Morning briefing to Notion/Slack/local | Optional |

### Available Ingest Skills

| Skill | Required MCP | What It Pulls |
|-------|-------------|--------------|
| `ingest-granola` | Granola | Meeting transcripts and notes |
| `ingest-slack` | Slack | DMs, channels, @mentions |
| `ingest-gmail` | Gmail | Sent/received emails |
| `ingest-gdrive` | Glean or Google Drive | Recently modified documents |
| `ingest-confluence` | Atlassian | Pages in tracked spaces |
| `ingest-notion` | Notion | Tasks with deletion-as-completion tracking |
| `ingest-linear` | Linear | Issues and status changes |
| `ingest-jira` | Atlassian | Issues and status changes |
| `ingest-claude-conversations` | (none) | Significant Claude sessions |

## Configuration

Everything is controlled by `vault.yaml` at the vault root. Key sections:

```yaml
user:        # Your identity, timezone, work days
ingests:     # Which data sources to pull from (enable/disable each)
validation:  # Glean sweep and feedback loop settings
outputs:     # Where the daily brief goes (local/notion/slack)
commitments: # Commitment tracking and overdue item settings
schedule:    # Cron expressions for automated runs
```

To add or remove a data source, edit `vault.yaml` and toggle `enabled: true/false`.

## Skills Reference

### User-Invocable

| Skill | Trigger | What It Does |
|-------|---------|-------------|
| `vault-setup` | `/vault-setup` | Interactive setup wizard |
| `vault-orchestrator` | `/vault-orchestrator` | Run the full daily pipeline |
| `vault-lint` | `/vault-lint` | Weekly maintenance check |
| `daily-brief` | `/daily-brief` | Generate a morning briefing |

### Pipeline-Only (run by orchestrator)

| Skill | Phase | What It Does |
|-------|-------|-------------|
| `glean-sweep` | 0 | Glean activity benchmark |
| `ingest-*` | 1 | Pull from individual data sources |
| `vault-daily-sync` | 2 | Synthesize sources into wiki pages |
| `vault-validate` | 2.5 | Validate and correct wiki state |

## Querying Your Vault

Once populated, just ask questions in any Claude session inside the vault directory:

- "What's the status of Project X?"
- "What has Customer Y asked for in the last month?"
- "When did we decide to do Z, and why?"
- "Who is responsible for the pricing review?"
- "What are my overdue commitments?"

Claude reads the wiki pages and synthesizes answers with `[[citations]]` back to source files.

## Extending

### Adding a Custom Ingest
Create a new `ingest-{name}/SKILL.md` that:
1. Reads `vault.yaml` for configuration
2. Pulls data from your source
3. Saves to `sources/{appropriate-dir}/` with proper frontmatter
4. Logs to `log.md`
5. Never touches `wiki/`

Add its config section to `vault.yaml` under `ingests`.

### Adding Custom Entity Types
Edit `vault.yaml` → `entity_types` to add new types. Then update `CLAUDE.md` with the page template for the new type.

### Custom Output Skills
Build on top of the wiki — read `wiki/` pages and produce whatever output you need (Confluence updates, Slack summaries, status reports). Follow the source-first rule: save your output as a source file too.

## How It's Different

| Traditional Notes | Knowledge Vault |
|---|---|
| You write everything manually | System ingests automatically |
| Notes rot silently | Staleness detected and flagged |
| No evidence trail | Every claim traces to a source file |
| Search by keyword | Query by meaning with LLM synthesis |
| Connections are manual | Cross-references built automatically |
| No feedback loop | Brief feedback improves next pipeline run |
| Confidence is implicit | Confidence is scored and visible |

## Credits

Built by Dan Carmel. Based on the LLM Wiki pattern by Andrej Karpathy.
