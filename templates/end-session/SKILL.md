---
name: end-session
description: Run before closing every session. Synthesizes what changed, updates SSOT files to reflect new shipped reality, marks superseded plan/research docs, captures memory entries, lists pending state for next session. Closes the SSOT-decay loop.
---

<!--
TEMPLATE — Customize before use:
1. Replace `<FRONTEND_SSOT>` and `<BACKEND_SSOT>` with your project's source-of-truth doc paths.
   Collapse to one row if your project has a single SSOT.
2. Edit the "Update target" column in the change-type table to match your SSOTs' actual section structure.
3. Replace `<MEMORY_DIR>` with your auto-memory directory if you use one (e.g. `~/.claude/projects/<slug>/memory/`).
   Delete the memory step entirely if your setup doesn't include one.
4. Delete this comment block once customized.
-->

# End Session

Consolidation ritual. Without this, SSOTs decay — new plans get written, old plans go stale, next session inherits 25 SSOTs instead of 20.

The KEY rule: **do not create a new plan doc unless you also update the relevant SSOT or explicitly mark the new doc as PROPOSED.**

## Steps

### 1. Inspect what changed this session.

```bash
git status --short            # uncommitted state
git diff --stat               # extent of changes
git log --oneline @{1.hour.ago}..HEAD   # commits made this session
```

Plus recall from conversation: which files were created or modified, which decisions were made, which agents were dispatched.

### 2. Synthesize.

In the conversation, list:
- **Decisions made** — what was decided this session, with provenance (user approved / AI proposed / inherited)
- **Code changed** — files + 1-line summary each
- **Docs changed** — files + 1-line summary each
- **Agents dispatched** — what they did, what they reported back
- **Unresolved** — what didn't finish

### 3. Update the relevant SSOT(s).

For each material change, decide:

| Change type | Update target |
|---|---|
| New screen/component/surface shipped | `<FRONTEND_SSOT>` — components/screens section |
| New flow shipped or modified | `<FRONTEND_SSOT>` — flows section |
| New backend table/route/event | `<BACKEND_SSOT>` — schema/routes section |
| Subsystem status changed (proposed → real, blocked → closed) | `<BACKEND_SSOT>` — relevant section |
| Workstream started, advanced, blocked, or merged | SSOT in-flight section |
| Direction ratified (PROPOSED → APPROVED → SHIPPED) | SSOT — move between proposed/approved/shipped sections |
| New gotcha discovered | SSOT — gotchas/hazards section |

**Make the edits.** Bump the `Last verified current` field in the lifecycle header to today's date.

### 4. Mark superseded docs.

If new work replaces an older plan/research/proposal doc:
- Add or update lifecycle header on the OLD doc: `Status: SUPERSEDED`, `Superseded by: [new doc path]`, with brief reason
- Never delete the old doc — preserve as historical context

If new work makes any doc's claims stale (without fully replacing it):
- Update lifecycle header `Last verified current:` to today's date with a note
- OR add a `> ⚠️ Some claims below are stale as of YYYY-MM-DD — see [pointer to current truth]` banner

### 5. Capture memory entries (if applicable).

Append to `<MEMORY_DIR>` per your auto-memory protocol:
- **Patterns observed** — recurring friction worth naming
- **Confirmed translations / preferences** — vocabulary or rules that landed naturally
- **Failed attempts** — first framings that missed; what worked instead
- **Domain extensions** — entries to your terminology/domain corpus

Update `MEMORY.md` index with one-liners pointing at any new memory files.

### 6. List pending state for next session.

In the conversation, output:

```
## END SESSION SUMMARY

**Shipped this session:**
[bullets]

**SSOTs updated:**
- <FRONTEND_SSOT> — [what changed]
- <BACKEND_SSOT> — [what changed]

**Superseded docs:**
[bullets, or "none"]

**Uncommitted state user needs to handle:**
[bullets]

**Human-required follow-ups:**
- [reviews/merges awaiting]
- [decisions user must make]
- [tests pending live verification]

**Pending for next session:**
[bullets — what to pick up first]

**Memory updates:**
[bullets, or "none"]
```

### 7. Optional: write a handoff prompt.

If work continues in another session (different machine, different chat, different agent), invoke the `writing-prompts` skill to produce a handoff at `docs/prompts/YYYY-MM-DD-<topic>-handoff.md`.

Otherwise: skip.

## Hard rules

- **Do not skip the SSOT update.** Every material change updates an SSOT. No exceptions.
- **Mark superseded docs in the same session as the supersession.** Don't leave for "next time."
- **Never delete docs.** Mark SUPERSEDED, link forward.
- **The summary is short.** ~30-40 lines max. If it bloats, you're writing prose instead of structure.
- **If you skipped /start-session at the beginning:** flag it in the summary. Note the protocol violation.
- **Do not invent commits or claim work that wasn't done.** This is a synthesis, not advocacy.

## When to invoke

- Before any session close (the user signals "ok we're done" / "wrapping up" / "let's pick this up tomorrow")
- Before a major context compaction (when you can feel context filling)
- Before handing off to another agent / session
- When user explicitly invokes `/end-session`

## What this skill is NOT

Not a victory lap, not a status report for stakeholders, not a recap email. It's the consolidation that keeps the SSOTs current. Without it, the protocol stack collapses and the next session drifts.
