---
name: solved-patterns
description: "Record and recall solutions to problems that required multiple attempts. Use when a tool call, command, or API request fails — search solved patterns before retrying. Also use after finding a working solution (2+ failed attempts preceded it) to record the pattern for future reference. Supports cross-references between related patterns and links to daily memory logs."
---

# Solved Patterns

Record successful solutions after trial-and-error. Recall them before wasting attempts on known problems.

## When to READ (search patterns)

Something just failed. Before retrying or trying a different approach:

1. Run `memory_search` with keywords from the error message or problem description
2. Check if `memory/solved-patterns.md` has a matching entry
3. If found — apply the known solution directly, skip the trial-and-error
4. Check `Related:` links — connected patterns may reveal deeper context

## When to WRITE (record a pattern)

You just solved something after 2+ failed attempts:

1. Open `memory/solved-patterns.md`
2. Append a new entry using the format below
3. Add `Related:` links to any connected patterns (same tool, same root cause, same environment)
4. Check existing entries — if your new pattern relates to an old one, add a back-link to the old entry too

## Entry Format

```markdown
## [short problem name]
- **Symptoms:** what you saw (error message, behavior)
- **Context:** when it happens (tool, environment, conditions)
- **Failed:** what did NOT work (brief list)
- **Solution:** what worked
- **Why:** root cause (if known)
- **Related:** [[pattern name]], [[pattern name]]
- **Memory:** memory/YYYY-MM-DD.md
- **Date:** YYYY-MM-DD
```

## Cross-References (Related Links)

Link patterns that share:
- **Same tool/service** — e.g., all Docker problems link to each other
- **Same root cause** — e.g., auth issues across different providers
- **Cause-effect chain** — e.g., "timeout" leads to "retry storm" leads to "rate limit"
- **Same environment** — e.g., all production server issues

Format: `[[exact pattern name]]` — use the H2 heading text as the link target.

When adding a new pattern:
1. Scan existing entries for related ones
2. Add `Related:` to your new entry
3. Append `Related:` back-link to the existing entry (one line, don't rewrite it)

## Memory Links (Context from daily logs)

Connect patterns to daily memory entries where the problem was discussed or solved:

Format: `- **Memory:** memory/YYYY-MM-DD.md` — link to the daily log with full context.

When to add:
- The daily log has discussion, decisions, or details that don't fit in the short pattern entry
- Multiple people were involved in solving the problem
- The solution evolved over a conversation (not a single eureka moment)

This creates a two-way bridge:
- Pattern → daily log (for full context)
- Daily log → pattern (for quick solution lookup)

When writing daily memory entries, add a line like:
`See also: solved-patterns.md → [[pattern name]]`

## Rules

- One file: `memory/solved-patterns.md` — append only, never rewrite existing entries
- Keep entries short (5-10 lines max)
- Use exact error messages in Symptoms for better search matching
- Never delete old entries — they stay relevant across sessions
- If a solution stops working, add a NEW entry with updated fix + link to old one via Related
- Back-links: when adding Related to a new entry, also add a back-link line to the referenced entry
