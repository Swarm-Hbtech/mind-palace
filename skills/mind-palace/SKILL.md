---
name: mind-palace
description: "Systematic repo ↔ memory synchronization. Defragmentation of AI knowledge. Use when: 'mind palace', 'defragment memory', 'sync repo with memory', 'audit knowledge', 'organize memory', 'maintenance pass'. NOT for: quick single-file edits, searching a specific fact (use memory_search)."
---

# Mind Palace — Memory Defragmentation

> Systematic sync: repo ↔ memory ↔ cross-references ↔ chronicle

## When to use

- Periodic maintenance (weekly recommended)
- After intensive work sessions
- When context feels "lost" or stale
- On request: "mind palace", "defragment", "organize memory"

## Principle

Don't search for what you don't know exists. Instead — **sequential pass** through every file, comparing each against memory. 100% coverage, no gaps.

---

## Structure: 5 Passes

### Pass 1: Audit (read-only)

**Goal:** Find discrepancies. Change nothing.

```
1. Inventory: all .md files in repo + relevant memory/ files
2. For EACH .md file:
   - READ fully
   - FIND all mentions in memory/
   - COMPARE: statuses, numbers, decisions, dates
   - RECORD discrepancies
3. Extract artifacts:
   - Lost (only in memory, not in repo)
   - Unrecorded (decisions without ADR)
   - Valuable nuances (workarounds, version pins, operational notes)
4. Check solved-patterns: any hard-won solutions without a record?
```

**Output:** Report `memory/mind-palace-YYYY-MM-DD.md` with:
- List of discrepancies (critical / medium / minor)
- Extracted artifacts
- Questions for human (if contradictions exist)

**Rule:** Do NOT commit, do NOT change files. Report only.

---

### Pass 2: Synchronization (fixes)

**Goal:** Bring repo in line with reality.

```
1. Take the report from Pass 1
2. For each discrepancy:
   - Fact in memory is newer → update repo
   - Fact in repo is newer → update memory (rare)
   - Contradiction → ask human (skip)
3. Restore lost artifacts to repo
4. Commit + push
```

**Output:** Commit(s) with fixes. Updated report.

---

### Pass 3: Mapping (breadcrumbs)

**Goal:** Link files to each other.

```
1. For each updated file:
   - Find related files in THIS repo
   - Find related files in OTHER repos / memory/
   - Add "Related:" links at end of file
2. Format: Related: path/to/file.md (brief explanation)
3. Max 2-4 links per file, only genuinely related
4. Commit + push
```

**Rules:**
- Don't link the obvious (README doesn't need links to every file)
- Links to memory/ — only if file contains unique context
- Cross-repo links: use `memory/project-context.md`, not absolute paths

---

### Pass 4: Extract Experience (solved-patterns)

**Goal:** Find and record negative experience and its solutions. The quintessence of mistakes → most valuable asset.

> "An expert is someone who has made every possible mistake in a narrow field." — Hard-won solutions are the most valuable knowledge an agent can accumulate.

```
1. Re-read memory/ files for the period of work on this repo
2. Look for patterns:
   - Problem took >2 attempts to solve
   - Non-obvious workaround
   - Trap that could be stepped on again
   - Version/library incompatibility
   - Infrastructure trap (cloud, Docker, SSH, DNS)
   - Architectural mistake (what was tried and why it failed)
3. For each found case, record in solved-patterns.md:
   - Symptoms (how it manifests)
   - Context (when it occurs)
   - What does NOT work (false paths)
   - Solution (what actually helped)
   - Why (root cause)
   - Date
4. Check: any TODO/FIXME in code hiding an unsolved problem?
5. Commit + push
```

**Recording criteria:** If a future agent (or you in a month) hits this problem — the entry should save them hours.

**What NOT to record:**
- Trivial errors (typos, forgot npm install)
- One-time problems with no chance of recurrence
- Problems solved on first attempt (that's routine, not "experience")

**Pattern categories:**
- 🔧 Infrastructure (cloud, Docker, SSH, DNS, SSL)
- 📦 Dependencies (version pins, incompatibilities, gated models)
- 🏗️ Architecture (what was tried and rejected, why)
- 🐛 Runtime (errors that only manifest in production)
- 💡 Process (what slowed work down, how it was sped up)

---

### Pass 5: Chronicle (PROJECT-CHRONICLE.md)

**Goal:** Create/update a project table of contents — a brief retelling for quick context entry.

```
1. Create (or update) PROJECT-CHRONICLE.md in repo root
2. Structure:
   - Development history (chronology of key events)
   - File map (what's for what, status)
   - Current state (one sentence)
   - Key decisions (links to ADRs)
   - Participants and roles
3. Commit + push
```

**PROJECT-CHRONICLE.md format:**

```markdown
# Project Chronicle — [Repo Name]

_Last updated: YYYY-MM-DD_

## Current State
[One sentence: what the project does and what stage it's at]

## History
| Date | Event |
|------|-------|
| YYYY-MM-DD | What happened |

## File Map
| File/Directory | Purpose | Status |
|----------------|---------|--------|
| README.md | Entry point | Current |
| planning/ | Architecture and plans | Current |

## Key Decisions
- ADR-001: ... (brief)
- ADR-002: ... (brief)

## Participants
| Role | Who |
|------|-----|
| ... | ... |
```

**Rules:**
- Brevity: don't duplicate file contents, only table of contents
- No details: "LoRA v2 trained" not "338 images, 15 epochs, rank 32..."
- For details — link to the file
- Update on every Mind Palace pass

---

## General Rules

1. **One repo per session** — don't mix, don't jump between repos
2. **Passes can span sessions** — Audit today, Sync tomorrow
3. **Don't invent facts** — only what exists in memory or repo
4. **Freshness priority** — later date = more current fact
5. **Don't delete history** — mark outdated with ~~strikethrough~~ or "Status: Superseded"
6. **Context budget** — if repo is large, split into 2-3 passes by directory
7. **Max 50 tool calls per pass** — if not done, checkpoint
8. **Checkpoint on interrupt** — record: "Last file: X. Continue from: Y"
9. **Sub-agent memory is mandatory** — before Pass 1, read logs/sessions of all tools that worked on the repo:
   - FreeClaude: `/root/.freeclaude/daily/<project>/` (daily session logs)
   - Claude Code: `~/.claude/projects/` or `.claude/` in repo
   - Codex: `~/.codex/sessions/`
   - Any other sub-agent: its workspace/output files
   - **Why:** sub-agents do 50-80% of code work, but their results don't land in main memory automatically. Without this step — blind spot.
10. **Check routine runs** — look for automated passes (simplify, tests, etc.) in sub-agent logs

---

## Recommended Repo Order

For teams with multiple repos, rotate through them:

```
1. Most actively developed repo (highest churn)
2. Core product repos
3. Infrastructure/config repos
4. Documentation repos
5. Archived/stable repos (least frequent)
```

Frequency: 1 repo/week = full cycle in 2 months.
Intensive mode: 1 repo/day during cleanup sprints.

---

## Automation (heartbeat)

Add to your agent's periodic task list:
```
- [ ] Mind Palace: one pass for one repo (rotate)
```

---

## Related Skills

- **solved-patterns** — pattern extraction (Pass 4)
- **self-improving-agent** — promote patterns to rules
- **reflect** — if a systemic problem is discovered
- **capture** — if you need to structure a brain dump
