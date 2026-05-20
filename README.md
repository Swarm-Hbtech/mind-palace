# Mind Palace — AI Memory Defragmentation Skill

> Systematic knowledge synchronization for AI agents. Like `fsck` for your agent's memory.

## What it does

AI agents lose context between sessions. Memory files drift out of sync with reality. Cross-references break. Hard-won solutions get forgotten.

**Mind Palace** is an Agent Skill that performs systematic "defragmentation" — walking through files one by one, comparing them against memory, fixing discrepancies, building cross-references, and extracting reusable solution patterns.

Think of it as scheduled maintenance for your AI's brain.

## Included Skills

### 1. `mind-palace` — Memory Defragmentation

Systematic repo ↔ memory synchronization:
- Sequential file-by-file audit (no guessing, 100% coverage)
- Cross-reference discovery and linking
- Discrepancy detection and resolution
- Checkpoint/resume for large repos

### 2. `solved-patterns` — Solution Pattern Memory

Record and recall solutions that required trial-and-error:
- Triggered on failure: search before retrying
- Triggered on success: record after 2+ failed attempts
- Cross-references between related patterns
- Links to daily memory logs for full context

## Installation

### OpenClaw

```bash
# Clone into your skills directory
git clone https://github.com/Swarm-Hbtech/mind-palace.git ~/.openclaw/skills/mind-palace
```

### Claude Code

```bash
git clone https://github.com/Swarm-Hbtech/mind-palace.git .claude/skills/mind-palace
```

### Any Agent (Generic)

Copy the `skills/` directory into your agent's skill loading path. The skills follow the [Agent Skills standard](https://agentskills.io).

## How it works

### Mind Palace (defragmentation)

```
1. Pick a repo/directory
2. List all .md files
3. For each file:
   - Read it fully
   - Search memory for related entries
   - Compare facts (dates, statuses, numbers)
   - Fix discrepancies
   - Add cross-references
   - Extract solved patterns
4. Generate report
5. Checkpoint progress (resume if interrupted)
```

### Solved Patterns (solution memory)

```
Something failed?
  → Search solved-patterns.md
  → Found? Apply known solution
  → Not found? Try to fix it

Fixed after 2+ attempts?
  → Record the pattern:
    - Symptoms (exact error)
    - What failed
    - What worked
    - Why (root cause)
    - Related patterns (cross-links)
    - Memory links (daily logs)
```

## Entry Format (solved-patterns)

```markdown
## [short problem name]
- **Symptoms:** what you saw (error message, behavior)
- **Context:** when it happens (tool, environment, conditions)
- **Failed:** what did NOT work (brief list)
- **Solution:** what worked
- **Why:** root cause (if known)
- **Related:** [[other pattern]], [[another pattern]]
- **Memory:** memory/YYYY-MM-DD.md
- **Date:** YYYY-MM-DD
```

## Design Principles

- **File-based** — no databases, no external services, just markdown
- **Append-only** — never delete old entries, history is valuable
- **Cross-referenced** — patterns link to patterns, patterns link to daily logs
- **Self-limiting** — max 50 tool calls per pass, checkpoint on interrupt
- **Sequential** — one repo per session, no context explosion

## Why not just use memory_search?

`memory_search` requires you to know what to look for. Mind Palace doesn't — it walks through everything systematically, finding connections you didn't know existed.

It's the difference between "search for X" and "organize everything so X is findable."

## Compatibility

| Agent | Path | Status |
|-------|------|--------|
| OpenClaw | `~/.openclaw/skills/` | ✅ Tested |
| Claude Code | `.claude/skills/` | ✅ Compatible |
| Codex | `.codex/skills/` | ✅ Compatible |
| Gemini CLI | `.gemini/skills/` | ✅ Compatible |
| Cursor | `.cursor/skills/` | ✅ Compatible |

## License

MIT

## Authors

- Igor Dvoretskiy ([@INdvoretskiy](https://github.com/INdvoretskiy)) — concept & design
- Swarm.AI — implementation

---

*"Don't reinvent the wheel. Fork it and put an engine on it."*
