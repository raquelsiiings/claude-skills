---
name: start-session
description: Run as the first action of every session. Reads the project's operating contract and SSOT files actively. Surfaces in-flight state, branch, uncommitted changes, blockers. Outputs a Session Brief and sets default mode = FIND, not INVENT. Output only — does not edit files.
---

<!--
TEMPLATE — Customize before use:
1. Replace `<OPERATING_CONTRACT>` with your project's contract file (e.g. `CLAUDE.md`, `AGENTS.md`).
2. Replace `<FRONTEND_SSOT>` and `<BACKEND_SSOT>` with your project's source-of-truth doc paths.
   If your project has a single SSOT, collapse them into one. If you have more (DESIGN_SSOT, INFRA_SSOT, etc.), add rows.
3. Adjust the "in-flight workstreams" sections to match how your SSOTs structure that information.
4. Delete this comment block once customized.
-->

# Start Session

Active grounding ritual. Reading the operating contract is necessary but not sufficient — this skill forces engagement with the SSOTs and produces a visible Session Brief.

## Anchors (read in this order)

| File | Purpose |
|---|---|
| `<OPERATING_CONTRACT>` | Operating contract (rules of engagement, non-negotiable protocols) |
| `<FRONTEND_SSOT>` | Current UI/product-facing truth |
| `<BACKEND_SSOT>` | Current data/API/backend truth |
| `BACKLOG.md` (head section) | Active sprint + recent workstream updates that may not yet be in the anchors |

## Steps

### 1. Read the anchors.

Read the operating contract and SSOTs in full. Read BACKLOG.md head section (top ~150 lines — active sprints + recent updates).

### 2. Probe repo state.

```bash
git status --short
git branch --show-current
git log --oneline -10
git worktree list
```

### 3. Identify in-flight + stale signals.

From the SSOTs and `git status`:
- Uncommitted changes (modified + untracked)
- Active worktrees with branches
- In-flight workstreams (per the SSOTs' "in-flight" sections)
- Blockers (BACKLOG.md blocked/paused entries)
- Docs in `docs/plans/` or `docs/research/` dated > 7 days old without a SUPERSEDED or IMPLEMENTED status — flag for re-verification

### 4. Output the Session Brief.

In the conversation, output:

```
## SESSION BRIEF

**Branch:** [name + tracking]
**Uncommitted changes:** [list, or "none"]
**Active worktrees:** [list, or "none"]
**Likely workstream this session:** [inference from branch + in-flight + recent commits]

**Frontend operational truth:**
- [2-3 bullets — shipped + in-flight from <FRONTEND_SSOT>]

**Backend operational truth:**
- [2-3 bullets — shipped + in-flight from <BACKEND_SSOT>]

**Open blockers / paused work:**
[bullets, or "none"]

**Stale claims found (with proposed corrections):**
For each stale claim:
- **Where:** [file:section]
- **Stale claim:** [the exact wording that's wrong]
- **Evidence of staleness:** [commit hash, file:line, or BACKLOG entry that contradicts]
- **Proposed correction:** [specific edit to make]

If none: "No stale claims observed."

**Operating contract sections most relevant to expected work:**
[list]

**Grounding mode active:** Every work-producing action will produce a Grounding Block before execution. Default assumption: this is already solved/codified somewhere; first job is to find it.
```

### 5. Stop. Wait for user direction.

## Hard rules

- **Read-only.** No file edits during start-session.
- **Output the brief in the conversation**, not just to a file. Future-you (after compaction) needs it visible.
- **Brief is short.** ~30 lines max of brief content.
- **If the SSOTs are missing or empty:** flag explicitly. The protocol stack is broken without them.
- **If the operating contract lacks its grounding/protocol section:** flag explicitly. Same — broken stack.
- **No planning, no proposals, no work** until the user gives direction after seeing the brief.

## When to invoke

- First turn of any session in this codebase
- After context compaction (treat as session restart)
- When picking up an interrupted thread (e.g., new chat, same workstream)

## What this skill is NOT

Not a feature plan, not a brainstorm, not a status report on prior session work, not a research dump. It's a ~30-line orientation, then you stop.
