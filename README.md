# Mind Palace — AI Memory Defragmentation Skills

> Systematic knowledge synchronization for AI agents. Like `fsck` for your agent's memory.

## What it does

AI agents lose context between sessions. Memory files drift out of sync with reality. Cross-references break. Hard-won solutions get forgotten.

**Mind Palace** is a set of Agent Skills that performs systematic "defragmentation" — walking through files one by one, comparing them against memory, fixing discrepancies, building cross-references, and extracting reusable solution patterns.

Think of it as scheduled maintenance for your AI's brain.

## Included Skills

### 1. `mind-palace` — Memory Defragmentation

Systematic repo ↔ memory synchronization in 5 passes:

| Pass | Name | What it does |
|------|------|-------------|
| 1 | Audit | Read-only inventory. Find all discrepancies. |
| 2 | Sync | Fix discrepancies. Commit changes. |
| 3 | Mapping | Add cross-references between files. |
| 4 | Patterns | Extract solved-patterns from trial-and-error. |
| 5 | Chronicle | Create/update PROJECT-CHRONICLE.md. |

Key features:
- Sequential file-by-file audit (no guessing, 100% coverage)
- Sub-agent memory integration (reads FreeClaude/Claude Code/Codex logs)
- Checkpoint/resume for large repos (max 50 tool calls per pass)
- Cross-reference discovery and linking
- PROJECT-CHRONICLE.md as a living table of contents

### 2. `solved-patterns` — Solution Pattern Memory

Record and recall solutions that required trial-and-error:

```
On failure → search patterns before retrying
On success (after 2+ failures) → record the pattern
```

Features:
- Categorized patterns (🔧 Infra, 📦 Deps, 🏗️ Architecture, 🐛 Runtime, 💡 Process, 🔑 Auth)
- Cross-references between related patterns
- Links to daily memory logs for full context
- Append-only design (history is never lost)

## Installation

### OpenClaw

```bash
# Option 1: Clone and symlink
git clone https://github.com/Swarm-Hbtech/mind-palace.git /opt/mind-palace
ln -s /opt/mind-palace/skills/mind-palace ~/.openclaw/workspace/skills/mind-palace
ln -s /opt/mind-palace/skills/solved-patterns ~/.openclaw/workspace/skills/solved-patterns

# Option 2: Copy skills directly
git clone https://github.com/Swarm-Hbtech/mind-palace.git /tmp/mind-palace
cp -r /tmp/mind-palace/skills/mind-palace ~/.openclaw/workspace/skills/
cp -r /tmp/mind-palace/skills/solved-patterns ~/.openclaw/workspace/skills/
```

### Claude Code

```bash
git clone https://github.com/Swarm-Hbtech/mind-palace.git /tmp/mind-palace
cp -r /tmp/mind-palace/skills/mind-palace .claude/skills/
cp -r /tmp/mind-palace/skills/solved-patterns .claude/skills/
```

### Codex / Gemini CLI / Cursor

Copy the `skills/` subdirectories into your agent's skill loading path:
- Codex: `.codex/skills/`
- Gemini: `.gemini/skills/`
- Cursor: `.cursor/skills/`

## How it works

### Mind Palace (5-pass defragmentation)

```
1. Pick a repo
2. Pass 1: Read every file, compare against memory, list discrepancies
3. Pass 2: Fix discrepancies (memory wins if newer)
4. Pass 3: Add cross-references between related files
5. Pass 4: Extract solved-patterns from hard-won solutions
6. Pass 5: Create/update PROJECT-CHRONICLE.md
7. Generate report: memory/mind-palace-YYYY-MM-DD.md
```

### Solved Patterns (solution memory)

```
Something failed?
  → memory_search("error keywords") in solved-patterns.md
  → Found? Apply known solution. Done.
  → Not found? Debug normally.

Fixed after 2+ attempts?
  → Record in solved-patterns.md:
    - Symptoms (exact error)
    - What failed (false paths)
    - What worked (solution)
    - Why (root cause)
    - Related patterns + memory links
```

## Entry Format (solved-patterns)

```markdown
## [short problem name]
- **Symptoms:** what you saw (error message, behavior)
- **Context:** when it happens (tool, environment, conditions)
- **Failed:** what did NOT work (brief list)
- **Solution:** what worked (concrete commands)
- **Why:** root cause (if known)
- **Related:** [[other pattern]], [[another pattern]]
- **Memory:** memory/YYYY-MM-DD.md
- **Date:** YYYY-MM-DD
```

## Design Principles

- **File-based** — no databases, no external services, just markdown
- **Append-only** — never delete old entries, history is valuable
- **Cross-referenced** — patterns link to patterns, files link to files
- **Self-limiting** — max 50 tool calls per pass, checkpoint on interrupt
- **Sequential** — one repo per session, no context explosion
- **Sub-agent aware** — reads logs from FreeClaude, Claude Code, Codex, etc.

## Why not just use memory_search?

`memory_search` requires you to know what to look for. Mind Palace doesn't — it walks through everything systematically, finding connections you didn't know existed.

It's the difference between "search for X" and "organize everything so X is findable."

## Compatibility

| Agent | Skill Path | Status |
|-------|-----------|--------|
| OpenClaw | `~/.openclaw/workspace/skills/` | ✅ Tested in production |
| Claude Code | `.claude/skills/` | ✅ Compatible |
| Codex | `.codex/skills/` | ✅ Compatible |
| Gemini CLI | `.gemini/skills/` | ✅ Compatible |
| Cursor | `.cursor/skills/` | ✅ Compatible |

## Recommended Schedule

| Frequency | Use case |
|-----------|----------|
| Weekly | 1 repo per week, rotate through all repos |
| Daily | During cleanup sprints or after major changes |
| On-demand | "mind palace", "defragment", "organize memory" |

Full cycle for 8 repos ≈ 2 months at weekly pace.

## License

MIT

## Authors

- Igor Dvoretskiy ([@INdvoretskiy](https://github.com/INdvoretskiy)) — concept & architecture
- Opus.Dev (AI) — implementation & battle-testing

---

*"An expert is someone who has made every possible mistake in a narrow field. Record those mistakes — and your agent becomes the expert."*

---

Related: [agent-memory-os](https://github.com/Swarm-Hbtech/agent-memory-os) (7-layer durable memory architecture — the storage layer that Mind Palace maintains)
