---
name: pipeline-trace
description: Use when adding to, modifying, or reviewing any data pipeline — input flow, event tracking, derived signals, downstream consumers, or any code path where user behavior becomes a learned signal. Traces the full flow and updates the pipeline SSOT.
---

<!--
TEMPLATE — Customize before use:
1. Replace `<MIGRATIONS_DIR>` with where your DB schema migrations live
   (e.g. `supabase/migrations/`, `prisma/migrations/`, `db/schema/`).
2. Replace `<PIPELINE_SSOT>` with the path where you want pipeline-trace results to live
   (e.g. `docs/PIPELINE_MAP.md`).
3. Replace `<DB_TABLES_MAP>` if you have an identity-map file documenting FK target types
   (e.g. `lib/db-tables.ts`). Remove that bullet if you don't.
4. Adjust the 5 layer names ("Source / Collection / Computation / Consumption / Feedback") if
   your domain has a different shape — but keep the count and the verify-don't-infer rule.
5. Delete this comment block once customized.
-->

# Pipeline Trace

**Announce at start:** "I'm using the pipeline-trace skill to trace data flow before making changes."

## When to Use

- Adding a new input signal (UI field, event, API param)
- Modifying a derived-signal computer or selector
- Adding a new consumer of existing data
- Reviewing whether a pipeline has gaps before planning work
- After implementing a pipeline change (verify the doc is current)

## The Trace (5 layers, in order)

For the component you're working on, trace through ALL five layers. Show the trace before proposing any changes.

**CRITICAL RULE: Verify, don't infer.** Every claim must be backed by reading actual code. If you say "UI calls X", you must have grepped the UI component for its `fetch()` calls. If you say "table Y is read by Z", you must have grepped for the table name. Never assume two sides of a connection match — endpoint names lie, UI components change, wiring drifts.

### Layer 1: Source Events (Input Funnels)

**Questions:**
- What UI component collects the data?
- What API route receives it?
- What fields are written to what table?
- Are any fields collected but never sent to the API? (dead UI data)

**Verification (MANDATORY):**
- [ ] **Grep the UI component for `fetch(` calls** — confirm WHICH endpoint it actually calls (don't assume from naming)
- [ ] **Compare UI state/props → fetch body → API request interface → DB insert** — field by field. List any field that gets dropped at any stage.
- [ ] **Grep for the API route path across the components directory** — find ALL callers, not just the expected one. Also find endpoints with ZERO callers (orphaned).
- [ ] **Read the migration SQL for the target table** — compare schema columns against what the API actually writes. List columns that are never populated.

### Layer 2: Collection (Side Effects)

**Questions:**
- What fire-and-forget calls trigger after the DB write?
- What logging/tracking happens?
- Are any writes fire-and-forget that should be awaited? (or vice versa)

**Verification (MANDATORY):**
- [ ] **Read the actual handler function, not just imports** — confirm side effects by reading the code path, not by assuming from function names
- [ ] **When two code paths do the same thing (e.g. background tool + UI route), read BOTH** — don't assume they have the same side effects. List differences.
- [ ] **For toggle/undo operations** — verify whether side effects are reversed or still fire on the undo path

### Layer 3: Computation (Derived Signals)

**Questions:**
- Which computers/derivers read this data?
- What's the confidence scaling? (min/max evidence)
- How fresh is the computation? (on-event vs daily vs on-demand)

**Verification (MANDATORY):**
- [ ] **Grep for the recompute/refresh trigger in the funnel's API route/handler** — confirm which signals are event-triggered vs batch-only
- [ ] **For each derived signal, read the actual SQL query** — confirm which table and columns it reads, what filters it applies

### Layer 4: Consumption (Actuators)

**Questions:**
- Who reads the computed signals?
- System prompt injection? Strategy selection? Recommendations? UI surfaces?
- List every consumer with file + line numbers

**Verification (MANDATORY):**
- [ ] **Grep for the table name across the entire codebase** — find every reader, not just expected ones
- [ ] **For event-typed tables, enumerate every event_type value written and every event_type value read** — match writers to readers. List event types with no reader.
- [ ] **Verify readers actually get data** — if a consumer reads from table X, confirm table X has an active writer in the current UI flow. A reader with no writer is a broken consumer.

### Layer 5: Feedback Loops

**Questions:**
- **Closed loops:** data written → read → influences behavior → new data generated
- **Open loops:** data written but never read, or read but never acted on
- **Missing reward signals:** behavior changes but we don't measure if the change helped
- **Dead data:** columns/fields that exist but have no readers

**Verification (MANDATORY):**
- [ ] **For each "closed" loop, trace the full circle** — from user action through computation through actuator back to changed behavior. Name every file in the chain.
- [ ] **For tables with both writers and readers, confirm the data actually flows** — a table that is written by an orphaned endpoint and read by a consumer is a broken loop, not a closed one

## Output Format

After tracing, produce a summary table:

```
| Layer | Component | Status | Notes |
|-------|-----------|--------|-------|
| Source | [UI → API → table] | OK / Gap | [what's missing] |
| Collection | [side effects] | OK / Gap | [what's missing] |
| Computation | [derived signals] | OK / Gap | [what's missing] |
| Consumption | [actuators] | OK / Gap | [what's missing] |
| Feedback | [loops] | Closed / Open | [what's not connected] |
```

## Update the Pipeline SSOT

After every trace, update `<PIPELINE_SSOT>`:

1. If the doc doesn't exist, create it with the full pipeline map
2. If it exists, update the relevant funnel/signal/actuator section
3. Mark any newly discovered open loops or dead data
4. Add the date of last verification per funnel

The doc structure should be:

```markdown
# Pipeline Map
**Last verified:** YYYY-MM-DD per section

## Input Funnels
[table: funnel → what it collects → where it writes → side effects]

## Derived Signals
[table: signal → what data it reads → confidence range → triggered by]

## Actuators
[table: actuator → what signals it reads → what it changes]

## Feedback Loops
[table: loop name → status (closed/open) → what's missing]

## Open Loops & Dead Data
[list of gaps with priority and suggested fix]
```

## Common Mistakes (read before tracing)

These are real mistake patterns. Check each one:

1. **Assuming endpoint names match callers.** A component named after a feature may call a totally different endpoint. Always grep the UI component for its actual `fetch()` targets.
2. **Reading one code path and assuming another matches.** Two routes that do the same thing (e.g. an internal tool and an external API endpoint) may have different side effects. Read both.
3. **Listing a table reader without checking if the table has data.** A consumer that reads from a table that's never written is a broken reader. Always confirm the writer is active.
4. **Saying "never triggered" without reading the actual route file.** Read the code, don't guess from the signal/derivation file alone.
5. **Not comparing UI fields → API fields → DB columns.** A field can be collected by the UI, sent in the request body, and silently dropped because it's not in the API's TypeScript interface. Field-by-field comparison catches this.
6. **Ignoring event-typed tables.** An event table may have many `event_type` values written but only some have readers. Enumerate and match.
7. **Not checking undo/toggle paths.** Undo operations sometimes still fire forward-side-effects that are never reversed.

## Pre-Implementation Gate

**After the trace is complete but BEFORE any code is written**, verify ground truth for every write path discovered:

- [ ] **Every `.update()` / `.insert()` column exists** — grep `<MIGRATIONS_DIR>` for EACH column name on its target table. Not a related table — the EXACT table in `.from()`.
- [ ] **Every `fetch()` body field matches the API handler** — read the handler's destructuring. Key name mismatches (`taskId` vs `task_id`) are silent killers.
- [ ] **Every user ID uses the correct type** — check `<DB_TABLES_MAP>` if you have one. FK target types matter.
- [ ] **Every error path is handled** — many DB clients (e.g. Supabase JS) never throw. If `{ error }` is unchecked after a write, the operation can fail silently. Flag any unchecked writes found during the trace.
- [ ] **Parallel code paths write the same fields** — if two routes do the same operation, verify both write the same columns with the same key names.

**Why this exists:** A common silent-failure pattern is using a column name in `.update()` that exists on a related table but not the target table. The update reports success, the row never changes, the bug surfaces only when a user notices their action didn't take effect.

## Checklist

Before marking the trace complete:

- [ ] All 5 layers traced with file paths and line numbers
- [ ] **UI `fetch()` calls grepped** — confirmed which endpoints each component actually calls
- [ ] **Field-by-field mapping done** — UI state → fetch body → API interface → DB write (per funnel)
- [ ] **Parallel code paths compared** — if two routes do the same thing, both read and differences listed
- [ ] **Every consumer listed** (grep for table name / signal name across codebase)
- [ ] **Consumers verified to have active writers** — no broken readers
- [ ] **Event-typed tables enumerated** — every event_type value mapped to writer + reader
- [ ] **Orphaned endpoints identified** — API routes with no UI caller
- [ ] **Dead columns identified** — migration schema vs actual writes
- [ ] **Pre-implementation gate completed** — all write paths verified against migrations
- [ ] Open loops identified and labeled
- [ ] Dead data flagged
- [ ] Missing reward signals called out
- [ ] `<PIPELINE_SSOT>` updated (or created)
- [ ] Any gaps relevant to current work flagged for the user
