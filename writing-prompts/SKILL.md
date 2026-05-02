---
name: writing-prompts
description: Use when authoring a handoff prompt for another agent or session — when writing instructions someone else will execute on the codebase, when documenting work to be picked up later, when about to file anything in docs/prompts/, or when composing a prompt that makes factual claims about the system or instructs an agent to make state-changing operations.
---

# Writing Prompts

## Overview

A handoff prompt is a contract with a future agent. It must be self-contained, source-anchored, and constraint-aware — the agent has zero context except what you put in the prompt. Bad prompts fail in two ways: they make unverified factual claims (which the agent then propagates) and they omit constraints (which the agent then violates).

**Core principle: every factual claim cites a source; every state-changing instruction inherits CLAUDE.md constraints; every "done" condition has an objective oracle.**

## When to Use

- Writing a prompt for a remote agent, scheduled routine, or fresh chat session.
- Filing anything in `docs/prompts/`.
- Composing a "next session, do X" handoff.
- Drafting instructions that include phrases like "the system uses Y" or "there are Z files to fix" — claims that need verification.
- Drafting instructions involving migrations, PRs, pushes, env vars, or merges — operations that need CLAUDE.md inheritance.

**Do NOT use for:** ad-hoc one-shot tool calls in your own session, conversational asks, or prompts under ~50 words that don't make factual claims.

## The Five Failure Modes

| Failure | Concrete example | Prevention |
|---|---|---|
| Unverified-claim drift | A prompt declared a column was keyed one way; the migration that added it actually keyed it the other way. The agent propagated the wrong claim into code. | Cite migration/file/line for every system claim. Migrations override prose. |
| Stale state | "Sprint X just merged" without listing the follow-up commits that landed since. | Snapshot `git log` in the prompt; date-anchor every claim. |
| Missing scope boundaries | "Migrate userId types" without "DON'T touch these already-done files." | Enumerate what NOT to touch with file paths. |
| No oracle for done | "Make tests pass." | Specify the exact command and expected output (e.g. `tsc --noEmit \| grep -c "OldType" → 0`). |
| Lost CLAUDE.md constraints | Agent migrates / pushes / merges without approval. | Reproduce relevant constraints inline. Don't trust the agent will read CLAUDE.md. |

## Required Sections

Every prompt that crosses the threshold above must have:

1. **Why this exists** — context the agent cannot infer.
2. **Goal + success criteria with objective oracles** — `wc -l`, `tsc` count, passing test ID, grep returning zero, etc. Vague oracles ("looks good") = no oracle.
3. **Constraints (non-negotiable)** — inherited from CLAUDE.md/AGENTS.md/GEMINI.md. At minimum: no PR/push/migrate apply without approval; project-specific gotchas.
4. **What NOT to touch** — file paths of already-shipped or out-of-scope work.
5. **Phase gating** — when ambiguity is non-zero, audit-first: produce an audit doc and surface it before edits.
6. **Stop-and-ask triggers** — explicit conditions where the agent halts rather than guesses.
7. **Output format** — what the agent should return (file diff, summary under N words, audit table shape).
8. **Cross-references** — links to BACKLOG, plan docs, source migrations, related skills.

See [`template.md`](template.md) for a copy-paste skeleton with these sections pre-organized.

## SSOT Anchoring Rule

**Every factual claim about how the system works must cite its source: file path + line number, migration filename, schema table name, or git SHA.**

Migration files override prose docs. Code overrides comments. The most recent commit overrides anything older. If a claim cannot be anchored, it does not belong in the prompt — STOP and verify before writing it.

This rule alone prevents the most common prompt failure (unverified-claim drift).

## CLAUDE.md Constraint Inheritance

Before finalizing any prompt that instructs state-changing operations, open the project's CLAUDE.md (and AGENTS.md/GEMINI.md if present), extract the operational constraints relevant to the prompt's scope, and reproduce them in the Constraints section. Don't link — reproduce. Agents starting fresh with no context will not click links before acting.

Standing constraints to look for: PR/push/merge approval rules, migration approval rules, table-name corrections, schema-write protocols, branded-type discipline, hooks/skip flags forbidden.

## Express Mode

For prompts under ~150 words that don't make factual claims about system internals and don't trigger state-changing operations: skip the heavy template. Required minimum is still **(a) goal + objective oracle for done, (b) constraints inherited from CLAUDE.md, (c) what NOT to touch.** No phase gating, no audit doc, no stop-and-ask list.

If you find yourself writing more than ~150 words, you've crossed back into full-mode territory — open the template.

## Self-Audit Before Handoff

Before pasting/saving the prompt, walk this checklist:

- [ ] Every system claim has a source citation (file:line, migration name, or SHA).
- [ ] Goal has at least one runnable command as the "done" oracle.
- [ ] Constraints section reproduces relevant CLAUDE.md rules — doesn't just link.
- [ ] What-NOT-to-touch list enumerates file paths.
- [ ] Stop-and-ask triggers are explicit (>= 2 conditions for non-trivial prompts).
- [ ] Output format specifies word/line cap and required fields.
- [ ] Date-anchored: includes today's date and any relevant commit SHAs.

If any check fails, fix before handoff. Don't ship and hope.

## Common Mistakes

- **Writing from memory instead of from migrations/code.** Verify every claim. Memory-driven prose is the #1 source of agent error cascades.
- **Linking to CLAUDE.md instead of reproducing constraints.** Agents starting fresh skip links and act on what's in the prompt.
- **Vague oracles.** "Tests should pass" is not an oracle. "`npx vitest run tests/unit/foo.test.ts` exits 0" is.
- **No what-NOT-to-touch list.** Without it, agents step on already-shipped work or out-of-scope files.
- **Burying the goal under context.** The first 50 words must include what success looks like. Context can come after.

## Template

Copy [`template.md`](template.md) when starting a new prompt. It has the sections above pre-stubbed with TODO markers for each required field.
