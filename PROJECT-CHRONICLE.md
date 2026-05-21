# Project Chronicle — Mind Palace

_Last updated: 2026-05-21_

## Current State

Open-source набор из 2 Agent Skills для систематической дефрагментации памяти AI-агентов. Версия 1.1.0 — полная, battle-tested.

## History

| Date | Event |
|------|-------|
| 2026-05-20 | Repo created. Initial release v1.0.0 (simplified 6-phase mind-palace + solved-patterns) |
| 2026-05-21 | v1.1.0: Full 5-pass structure synced from production. Enhanced solved-patterns with categories. |

## File Map

| File/Directory | Purpose | Status |
|----------------|---------|--------|
| README.md | Entry point, installation, compatibility | ✅ Current |
| CHANGELOG.md | Version history | ✅ Current |
| LICENSE | MIT | ✅ |
| skills/mind-palace/SKILL.md | Main skill: 5-pass defragmentation | ✅ Current |
| skills/solved-patterns/SKILL.md | Companion skill: solution pattern memory | ✅ Current |
| examples/solved-patterns-example.md | Starter examples for new users | ✅ |

## Key Decisions

- **5 passes, not 6 phases:** Restructured from flat phases to numbered passes with clear inputs/outputs
- **Sub-agent awareness:** Pass 1 mandates reading FreeClaude/Claude Code/Codex logs — agents do 50-80% of work but don't write to main memory
- **PROJECT-CHRONICLE.md:** Every repo gets a living table of contents (Pass 5)
- **Append-only solved-patterns:** Never rewrite, only add — history is valuable

## Participants

| Role | Who |
|------|-----|
| Concept & Architecture | Igor Dvoretskiy |
| Implementation | Opus.Dev (AI) |

## Origin

Extracted from production use in Swarm-Hbtech's internal multi-agent system (2 agents, 8 repos, weekly rotation). Battle-tested over 3+ weeks before open-sourcing.

---

Related: [agent-memory-os](https://github.com/Swarm-Hbtech/agent-memory-os) (the storage layer), memory/2026-05-21.md (Mind Palace session)
