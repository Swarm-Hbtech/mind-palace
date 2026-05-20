---
name: mind-palace
description: "Systematic repo ↔ memory synchronization. Defragmentation of AI knowledge. Use when: 'mind palace', 'defragment memory', 'sync repo with memory', 'audit knowledge', 'organize memory', 'maintenance pass'. NOT for: quick single-file edits, searching a specific fact (use memory_search)."
---

# Mind Palace — Memory Defragmentation

> Systematic sync: repo ↔ memory ↔ cross-references ↔ solved-patterns

## When to use

- Periodic maintenance (weekly recommended)
- After intensive work sessions
- When context feels "lost" or stale
- On request: "mind palace", "defragment", "organize memory"

## Principle

Don't search for what you don't know exists. Instead — **sequential pass** through every file, comparing each against memory. 100% coverage, no gaps.

## Process (one repo per pass)

### Phase 1: Inventory (2 min)

```
1. List all .md files in repo
2. List relevant memory/ files
3. Determine scope: which memory files mention this repo
```

### Phase 2: Sequential Audit (main work)

For EACH .md file in repo:

```
1. READ file fully
2. SEARCH memory/ for all mentions of this file/topic
3. COMPARE:
   - Statuses (planned vs done)
   - Numbers (sizes, prices, versions)
   - Decisions (what was chosen vs what's written)
   - Dates (freshness)
4. RECORD discrepancies in checklist
```

### Phase 3: Fixes

For each discrepancy:
```
- If memory is newer → update repo
- If repo is newer → update memory (rare)
- If contradiction → flag for human review
```

### Phase 4: Cross-references (breadcrumbs)

```
1. For each updated file — find related files in OTHER repos
2. Add "Related:" links
3. Format: Related: memory/YYYY-MM-DD.md (topic)
4. Max 2-4 links per section, only genuinely related
```

### Phase 5: Extract patterns

If during audit you find:
```
- Problem solved after >2 attempts → record in solved-patterns
- Non-obvious workaround → record in solved-patterns
- Architectural decision without ADR → suggest creating one
- Lost nuance (only in memory) → restore to repo
```

### Phase 6: Report

Create `memory/mind-palace-YYYY-MM-DD.md`:
```markdown
# Mind Palace — [Repo Name] — YYYY-MM-DD

## Stats
- Files checked: N
- Discrepancies found: N
- Fixed: N
- Cross-references added: N
- Solved-patterns extracted: N

## Critical findings
- ...

## What was updated
- ...

## Open questions (for human)
- ...
```

## Rules

1. **One repo per pass** — don't mix, don't jump between repos
2. **Don't commit without permission** — report first, commit after approval
3. **Don't invent facts** — only what exists in memory or repo
4. **Freshness priority** — later date = more current fact
5. **Don't delete history** — mark outdated with ~~strikethrough~~ or "Status: Superseded"
6. **Context budget** — if repo is large, split into 2-3 passes by directory
7. **Max 50 tool calls per pass** — if not done, checkpoint and continue next session
8. **On interrupt** — record "Last checked file: X. Continue from: Y"

## Automation

Add to HEARTBEAT.md for scheduled runs:
```
- [ ] Mind Palace: audit one repo (rotate through list)
```

Frequency: 1 repo/week = full cycle in 2 months.
Intensive mode: 1 repo/day.
