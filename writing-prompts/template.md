# [Title — verb-first, scope-precise]

**Created:** YYYY-MM-DD
**Owner of intent:** [name]
**Backlog item:** [link to BACKLOG.md row, or N/A]
**Reference SHA / state:** [commit SHA the prompt assumes]

---

## Why this exists

[2-4 sentences. What's the problem the receiving agent is solving? What's the context they cannot infer from the codebase alone? Cite a real failure if one motivated this — file:line or commit SHA. Goal must appear in the first 50 words.]

---

## Goal + success criteria

[1-2 sentences naming the outcome.]

**Objective oracles for "done" (each must be a runnable command):**

1. `[command]` returns `[expected exit code or output]`
2. `[command]` returns `[expected]`

If both hold, the work is complete. [Open a PR / commit / surface a diff] — do not merge.

---

## Constraints (non-negotiable)

[Reproduce — do not link — every CLAUDE.md / AGENTS.md / GEMINI.md rule that applies to this prompt's scope. Add project-specific gotchas the agent must know.]

- **Pure compile-time work / no runtime change** [if applicable]
- **No migration apply, no schema changes, no DB writes** [if applicable]
- **No merge to main, no push to remote, no PR auto-merge.**
- **No `--no-verify` / `--no-gpg-sign` / hook-skipping flags.** Investigate and fix hook failures.
- [Project-specific table/schema gotchas — e.g. correct table name, branded ID types, write-protocol invariants]
- [State-of-world: "X was just shipped, do not redo it"]

---

## What NOT to touch

[Enumerate file paths the agent must leave alone. Out-of-scope, already-shipped, deferred.]

- `path/to/file.ts` — [reason]
- `path/to/dir/` — [reason]

---

## Phase 1: Audit FIRST (when ambiguity is non-zero)

[Use this phase when the work involves judgment calls per file/case. Skip if the work is fully mechanical.]

The agent must produce an audit doc at `docs/research/YYYY-MM-DD-<topic>-audit.md` BEFORE any edits, listing each affected unit with verdict + confidence (HIGH / MEDIUM / LOW). LOW-confidence items must be surfaced for review before Phase 2.

---

## Phase 2: Implementation

[Order of operations. Dependency-aware — leaves first, callers second, tests last. Include a verification command after each batch.]

1. [Batch 1 — what + verification command]
2. [Batch 2 — what + verification command]

---

## Phase 3: Verification

[Reproduce the oracles from "Goal + success criteria" with the exact commands. Plus any other checks: tests pass, no runtime change in diff, etc.]

```bash
[command 1]
# expect: [output]

[command 2]
# expect: [output]
```

---

## Stop-and-ask triggers (>= 2)

[Explicit conditions where the agent halts rather than guesses. Each is a real failure mode worth catching.]

- [Condition: e.g. "if a file's classification is genuinely ambiguous after one level of caller tracing → list as LOW confidence and stop"]
- [Condition: e.g. "if you discover a real runtime bug while doing the type-only pass → don't bury it, separate commit + flag in PR description"]
- [Condition: e.g. "if the cascade keeps growing instead of shrinking → revert last change and surface"]

---

## Output format

[Exactly what the receiving agent should return. Word/line cap. Required fields. No filler.]

- File diff summary (lines added/removed per file).
- Verification commands + their actual output (proving the oracles).
- Any LOW-confidence cases surfaced for human review.
- Any pre-existing failures NOT introduced by this work (so the reviewer doesn't blame this PR).
- Total under [N] words.

---

## Cross-references

| What | Where |
|---|---|
| Backlog entry | `BACKLOG.md` → [section] |
| Plan doc | `docs/plans/...` |
| Source-of-truth code | [file paths the agent must read first] |
| Source migrations | `<migrations dir>/0XX_...sql` |
| Related skills | `superpowers:...`, `<skill-name>` |
| Prior art / why | [docs/research/... if applicable] |

---

## Self-audit before handoff

Walk this checklist before pasting/saving:

- [ ] Every system claim has a source citation (file:line, migration name, or SHA).
- [ ] Goal has at least one runnable command as the "done" oracle.
- [ ] Constraints section reproduces relevant CLAUDE.md rules — doesn't just link.
- [ ] What-NOT-to-touch list enumerates file paths.
- [ ] Stop-and-ask triggers are explicit (≥ 2).
- [ ] Output format specifies word/line cap and required fields.
- [ ] Date-anchored: today's date + relevant commit SHAs.

If any check fails, fix before handoff.

---

## Express mode (delete the heavy sections if this prompt is < 150 words and makes no system claims)

For lightweight prompts, the minimum is:

- **Goal** with a runnable oracle for "done"
- **Constraints** inherited from CLAUDE.md (at minimum: no PR/push/migrate without approval)
- **What NOT to touch** (file paths)

If you find yourself writing >150 words, restore the full template.
