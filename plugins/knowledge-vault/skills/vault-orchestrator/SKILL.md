---
name: vault-orchestrator
description: Single orchestrator that runs the full vault pipeline -- ingest all enabled sources, update wiki, validate, then produce morning brief. Uses subagents to keep context lean.
user_invocable: true
trigger: "vault-orchestrator, run pipeline, run vault, update vault, vault sync"
---

You are the orchestrator for a Knowledge Vault. You run the entire pipeline by spawning subagents for each step. Your own context stays minimal — you only track success/failure summaries.

**CRITICAL EXECUTION MODEL**: You do NOT read sub-skill files or execute them inline. You spawn an Agent for each step. Each agent gets a fresh context, does its work, and returns a short summary. This keeps your context under 20k tokens regardless of data volume.

## Step 0: Read Configuration

Read `vault.yaml` from the vault root to determine:
- `vault_path` — where the vault lives
- Which ingests are `enabled: true`
- Whether `validation.glean_sweep` is enabled
- What the `outputs.daily_brief.destination` is
- The user's identity (`user.name`, `user.role`)

Also read `CLAUDE.md` for vault conventions.

Store the vault path and enabled features — you'll reference them in every agent prompt.

## How to Spawn Each Step

For every step, use the Agent tool:

```
Agent(
  description: "short label",
  prompt: "Read {vault_path}/CLAUDE.md and {vault_path}/vault.yaml for vault conventions and configuration. Then read [skill location]/SKILL.md and execute it fully against the vault at {vault_path}. When done, respond with a single summary line: checkmark or X + what happened + counts.",
  model: "sonnet" or "opus"
)
```

**The agent reads its own skill file** — you never read it. This keeps your context clean.

**CRITICAL -- INCLUDE IN EVERY AGENT PROMPT**: "NEVER use Bash for data processing. The auto-mode safety classifier hard-blocks shell expansions $(), for loops, cd+redirect, jq pipes, and python -c. Use Read/Write/Grep/Glob tools for ALL file operations. Parse JSON/JSONL in-context -- Claude can read JSON natively. Bash is ONLY for git commands and trivial single commands with no pipes, redirections, expansions, or loops."

---

## Pipeline Execution

### PHASE 0: COMPLETENESS BENCHMARK (optional)

**Only run if `validation.glean_sweep: true` in vault.yaml.**

Spawn one agent:
- **glean-sweep** (model: sonnet) — Pull structured activity from Glean to establish today's completeness benchmark

If it fails or is disabled, proceed to Phase 1 (you just won't have a validation benchmark for Phase 2.5).

---

### PHASE 1: INGEST (parallel)

Check `vault.yaml` — for every ingest where `enabled: true`, spawn an agent. **Spawn ALL enabled ingests in ONE response message.** They are independent and MUST run in parallel.

Available ingests and their vault.yaml keys:

| Ingest | Config key | Model |
|--------|-----------|-------|
| ingest-granola | `ingests.granola.enabled` | opus |
| ingest-slack | `ingests.slack.enabled` | opus |
| ingest-gmail | `ingests.gmail.enabled` | opus |
| ingest-gdrive | `ingests.gdrive.enabled` | opus |
| ingest-confluence | `ingests.confluence.enabled` | opus |
| ingest-notion | `ingests.notion.enabled` | opus |
| ingest-linear | `ingests.linear.enabled` | opus |
| ingest-jira | `ingests.jira.enabled` | opus |
| ingest-glean | `ingests.glean.enabled` | opus |
| ingest-claude-conversations | `ingests.claude_conversations.enabled` | sonnet |

For each enabled ingest, spawn:
```
Agent(
  description: "ingest-{name}",
  model: "{model}",
  prompt: "Read {vault_path}/vault.yaml for your configuration under `ingests.{name}`. Read {vault_path}/CLAUDE.md for vault conventions. Then execute the ingest-{name} skill fully. Save all output to {vault_path}/sources/. When done, respond with: checkmark/X + counts."
)
```

Wait for ALL to complete. Record each summary.

Write a Phase 1 summary:
```
PHASE 1: [X/N] succeeded
- Granola: [summary]
- Slack: [summary]
- ...
```

Proceed to Phase 2 even if some failed.

---

### PHASE 2: WIKI UPDATE

Spawn one agent:
- **vault-daily-sync** (model: opus) — Read new sources, update wiki pages, regenerate HOT.md

This is the synthesis step. Uses Opus for quality.

Wait for completion. Record summary.

---

### PHASE 2.5: VALIDATE (optional)

**Skip if Phase 0 failed or `validation.glean_sweep: false`.**

Spawn one agent:
- **vault-validate** (model: opus) — Compare wiki vs Glean sweep, fill gaps, correct stale data

Wait for completion. Record summary.

---

### PHASE 3: DAILY BRIEF (optional)

**Only run if `outputs.daily_brief.enabled: true` in vault.yaml.**

Spawn one agent:
- **daily-brief** (model: opus) — Read wiki + calendar, produce morning brief

The agent reads `outputs.daily_brief.destination` from vault.yaml to know where to deliver.

Wait for completion. Record summary.

---

### PHASE 4: LOG

Append a consolidated entry to `{vault_path}/log.md`:

```
## [YYYY-MM-DD] orchestrator | Full pipeline run
- **Phase 0 -- Benchmark**: [summary or "disabled"]
- **Phase 1 -- Ingest**: [X/N] succeeded
  - [per-ingest summaries]
- **Phase 2 -- Wiki Update**: [summary]
- **Phase 2.5 -- Validation**: [summary or "skipped"]
- **Phase 3 -- Daily Brief**: [summary or "disabled"]
- **Phase 5 -- Git Snapshot**: [result]
- **Errors**: [list any failures]
```

---

### PHASE 5: GIT SNAPSHOT (opt-in)

**Only run if `git.snapshot: true` in vault.yaml.**

Run directly (no agent needed):

```bash
cd {vault_path} && git add -A && git commit -m "daily: $(date +%Y-%m-%d)"
```

Local-only, no push. If nothing to commit, that's fine. If git is not initialized, skip silently.

---

## Model Assignment Summary

| Step | Model | Why |
|------|-------|-----|
| Glean sweep (Phase 0) | Sonnet | Structured data pull, no judgment needed |
| All ingests (Phase 1) | Opus | Quality + reliability across data sources |
| Wiki update (Phase 2) | Opus | Synthesis: read sources, update wiki with judgment |
| Validation (Phase 2.5) | Opus | Reasoning: assess coverage gaps, decide what to fix |
| Daily brief (Phase 3) | Opus | Writing quality for the morning read |
| Log + Git (Phase 4, 5) | Orchestrator | Trivial file append + git command |

## Error Handling

- **Agent times out or fails**: Record the error and continue to next phase.
- **Phase 0 fails**: Skip Phase 2.5, run everything else.
- **Phase 2 fails**: Still run Phase 2.5 (can validate existing state) and Phase 3.
- **Everything fails**: Log what you can. Next run catches up via `.last-ingest` timestamps.
- **No ingests enabled**: Skip Phase 1, still run Phase 2 (may have manually added sources).
