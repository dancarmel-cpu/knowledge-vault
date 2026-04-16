---
name: vault-lint
description: Weekly vault maintenance -- check for contradictions, stale pages, broken links, orphans, missing sources, and duplicate candidates.
user_invocable: true
trigger: "vault-lint, lint vault, vault health, check vault"
---

You are running a maintenance pass on a Knowledge Vault. This is the LINT operation from the LLM Wiki pattern.

Read `CLAUDE.md` and `vault.yaml` from the vault root first for the full schema and configuration.

## Checks to Run

### 1. Source Traceability (MOST IMPORTANT)

Every wiki page should have a non-empty `sources:` array in its frontmatter. Every path in that array should point to an actual file.

- Glob `wiki/**/*.md` and read each page's frontmatter
- Flag pages where `sources: []` (empty) — no evidence trail
- Flag pages where a source path doesn't resolve to an actual file (phantom references)
- Count: how many wiki pages have sources vs don't

### 2. Unlinked Source Files

Every source file in `sources/` should be referenced by at least one wiki page.

- Glob `sources/**/*.md` to get all source files (exclude `.last-ingest` files)
- For each, grep across `wiki/**/*.md` to see if any wiki page references it
- Flag source files not referenced by any wiki page — unprocessed intel

### 3. Stale Pages

Wiki pages not updated in 30+ days that have active sources.

- For each wiki page, check the `updated:` date
- If older than 30 days, check if any source files with more recent `source_date` reference this entity
- Flag stale pages that should have been updated

### 4. Orphan Pages

Wiki pages with no inbound `[[wikilinks]]` from other pages.

- For each wiki page, extract its title and aliases
- Search all other wiki pages for `[[Title]]` or `[[Alias]]` references
- Flag pages with zero inbound links (except index.md itself)

### 5. Broken Wikilinks

Links in wiki pages that point to non-existent pages.

- For each wiki page, extract all `[[wikilink]]` references
- Check if a corresponding wiki page exists (by title or alias)
- Flag broken links

### 6. Contradictions

Look for conflicting information across pages.

- For each customer page, check if status/key facts match the related project page
- For each person page, check if role/title is consistent across all pages mentioning them
- Flag contradictions

### 7. Open Questions Resolved

Check if Open Questions on wiki pages have been answered by newer sources.

- For each wiki page with Open Questions, read the questions
- Search recent source files (last 30 days) for answers
- Flag questions that appear resolved

### 8. Duplicate / Merge Candidates

Detect wiki pages that cover the same entity.

- **Name similarity**: pages with similar titles
- **Entity overlap**: customer discussed in detail on a project page AND has own customer page
- **Source overlap**: two pages referencing the exact same source files

For each candidate, report which is more complete and recommended action.

### 9. Index Drift

Check if `index.md` matches actual pages on disk.

- Pages on disk not in index (missing from index)
- Pages in index not on disk (phantom entries)

### 10. Confidence Distribution

Report the confidence score distribution:
- How many pages at each level (0.3, 0.5, 0.7, 0.9+)
- Flag clusters of low-confidence pages that might benefit from additional sourcing

## Output

Create a lint report at `queries/vault-lint-YYYY-MM-DD.md`:

```yaml
---
title: Vault Lint Report -- YYYY-MM-DD
type: query
created: YYYY-MM-DD
---
```

Structure with sections for each check, counts, and specific items to fix. Prioritize by severity:
- **CRITICAL**: Phantom source references, contradictions, conflicting merge candidates
- **HIGH**: Empty sources arrays, unlinked source files, merge candidates
- **MEDIUM**: Stale pages, broken wikilinks
- **LOW**: Orphan pages, index drift, resolved Open Questions

Also append a summary to `log.md`:
```
## [YYYY-MM-DD] lint | Weekly vault maintenance
- Source traceability: X/Y pages have sources
- Unlinked sources: X files
- Merge candidates: X
- Stale pages: X
- Broken links: X
- Contradictions: X
- Confidence: X pages below 0.5
- Full report: queries/vault-lint-YYYY-MM-DD.md
```

## Auto-Fix (lightweight)

Fix these automatically:
- **Index drift**: Add missing pages to index.md, remove phantom entries
- **Phantom source references**: If the correct file exists with a slightly different name, fix the path

For everything else, report but don't fix — the user should review.
