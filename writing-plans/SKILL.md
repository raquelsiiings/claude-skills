---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md`

## Pre-Planning Checks (MANDATORY before writing any plan)

Before writing a single task, complete these checks. They prevent the class of bugs that pass unit tests but break the actual feature.

### 1. Trace the data flow end-to-end
For every piece of data the feature touches, trace it:
`UI component → fetch call → API route → engine/handler → DB → response → SSE/JSON → frontend render`

Write the trace in the plan header. Name every file and function in the chain. If you can't trace it, you don't understand the feature well enough to plan it.

### 2. Walk through as the user
Before planning tasks, walk through the screen:
- What does the user see at each step?
- What can they tap/type?
- Is there ever MORE THAN ONE question or interaction surface visible? (If yes, redesign)
- What happens if they do something unexpected?

Write 3-5 user steps in the plan header: "User sees X → taps Y → sees Z."

### 3. Mark system-owned vs LLM-owned
For every step in the flow, explicitly mark who controls it:
- **SYSTEM** = deterministic code (forced tool_choice, hardcoded UI, SSE events)
- **LLM** = model generates (text responses, conversational follow-ups)

Default to SYSTEM. Only mark LLM if the step genuinely requires natural language generation. If the LLM controls behavior (what tool to call, what question to ask, what chips to show), move it to SYSTEM.

**Rule: if a prompt instruction fails twice during implementation, stop prompting and make it code.**

### 4. Identify every "data handoff" point
Where does data pass between components? Each handoff is a potential bug:
- Frontend state → fetch body (fields can be dropped)
- API route → engine params (types can mismatch)
- Engine → tool handler (injection can fail)
- Handler → DB (columns can be missing)
- DB → response → frontend (fields can be unmapped)

List every handoff in the plan. Each task that touches a handoff must include a verification step: "Confirm X arrives at Y with value Z."

### 5. Verify ground truth (MANDATORY for DB/API tasks)

**Before writing any task that touches the database or calls an API, verify that what you're writing to actually exists.** This prevents the entire class of "assumed a column/endpoint/field exists but it doesn't" bugs.

For every database write or read in the plan:
- [ ] **Confirm the column exists on the target table** — grep the migrations / schema files. Don't trust prose docs; trust the schema.
- [ ] **Check the column type** — `text` vs `uuid` vs `timestamptz` matters for the value you're passing
- [ ] **Check FK constraints** — if writing a foreign key (e.g. user ID), confirm which ID type the target table expects

For every `fetch()` call in the plan:
- [ ] **Read the API route handler** — confirm it destructures the fields you're sending. Key name mismatches (`taskId` vs `task_id`) are silent killers.
- [ ] **Check the response shape** — confirm the API returns the fields you plan to use. Don't assume.

For every database update result:
- [ ] **The plan must include error checking** — many DB clients (e.g. Supabase JS) never throw. If `{ error }` is truthy after an update, the core operation failed. Never return 200 / proceed when the primary operation failed.

**Write the verification into the task itself** — not as a separate step, but as the first sub-step: "Step 0: Verify columns exist."

**Why this exists:** A common silent-failure pattern is using a column name in `.update()` that exists on a related table but not the target table. The update reports success, the row never changes, and the bug surfaces only when a user notices their action didn't take effect.

### 6. Check: does the plan create competing UI elements?
One question, one interaction surface, one action per screen. If the plan puts chips AND a text box AND a button on the same screen for the same decision, the design is wrong. Fix it in the plan, not during testing.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step
- "Commit" - step

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Data flow:** [UI] → [API route] → [handler] → [DB table] → [response] → [frontend render]

**User walkthrough:**
1. User sees [X]
2. User taps [Y]
3. User sees [Z]
...

**Control map:**
| Step | Owner | Why |
|------|-------|-----|
| [step] | SYSTEM / LLM | [justification] |

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Step 0: Verify ground truth** (if task touches DB or API)

- [ ] Columns exist: grep migrations / schema for each column in writes/reads
- [ ] Key names match: read the API route, confirm field names match what the caller sends
- [ ] FK target type: check what ID type the target table expects
- [ ] Response shape: read the handler, confirm it returns the fields you'll use

**Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

**Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

**Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## Remember
- Exact file paths always
- Complete code in plan (not "add validation")
- Exact commands with expected output
- DRY, YAGNI, TDD, frequent commits
- Pre-planning checks are MANDATORY — don't skip them
- If a step is LLM-owned, justify why code can't do it
- Every data handoff gets a verification step in the plan
- One interaction surface per screen — never two questions at once
- If a prompt fails twice during execution, STOP and make it code

## Execution Handoff

After saving the plan, offer execution choice:

**"Plan complete and saved to `docs/plans/<filename>.md`. Two execution options:**

**1. This session** - I implement task-by-task with review between tasks

**2. Parallel Session (separate)** - Open new session with executing-plans, batch execution with checkpoints

**Which approach?"**
