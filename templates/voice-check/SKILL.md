---
name: voice-check
description: Use when writing or reviewing user-facing text — chips, dialogue, UI copy, prompts, error messages, or any text that users see. Validates against the project's voice/character doc.
---

<!--
TEMPLATE — Customize before use:
1. Replace `<VOICE_DOC>` with your project's voice/character/brand bible (e.g. `docs/voice.md`,
   `docs/brand-voice.md`, `docs/character-bible.md`).
2. Replace the example tests in Step 2 with 4-6 tests grounded in your own voice doc.
   Tests should be:
   - Specific (not "is this on-brand?" but "does this pass the [named test] from voice.md?")
   - Decidable (PASS/FAIL with a clear rationale)
   - At least one HARD-LINE test (auto-fail conditions — phrases or patterns that always reject)
3. Replace the "Format Check" rules with your project's actual format rules
   (sentence length, exclamation policy, vocabulary swaps, etc.).
4. If your project has a special category of user-generated UI text (e.g. suggested replies,
   chips, quick actions), add a section like the existing "Chip-Specific Rules" with rules
   for that category. Otherwise, delete that section.
5. Delete this comment block once customized.
-->

# Voice Check — `<VOICE_DOC>` Audit

You are auditing user-facing text against the project's voice doc. Every word users see must pass these checks.

## Step 1: Load the Voice Doc

Read `<VOICE_DOC>` in full before evaluating anything.

## Step 2: Run These Tests on Every Piece of Text

> **TEMPLATE NOTE:** Replace these tests with ones grounded in your own voice doc. The examples below are illustrative — they show the SHAPE of a useful test, not the content. Each test should map to a specific section or principle in your voice doc.

### Test 1: [Named test grounded in voice doc, e.g. "Sit on the Floor"]

[1-2 sentence definition of what this test checks. Example: "Would a kid who cares say this? If it sounds like a training manual, customer service script, or productivity app — it fails."]

### Test 2: [Test that catches generic / off-brand voice]

[Example: "Could this label appear in any generic app of this category? If yes, it fails. The product has a distinct voice — generic copy fails it."]

### Test 3: [Test that catches the wrong persona]

[Example: "Check against the voice doc's persona table. Watch for: assistant voice instead of brand voice; deference instead of confidence; generic enthusiasm instead of specific reaction."]

### Test 4: HARD LINE — Auto-fail patterns

Reject immediately if text contains [list YOUR project's auto-fail patterns]. Examples of the SHAPE of such a list:
- Specific phrasing the brand has explicitly disowned
- Clinical or jargon language unless the user said it first
- Patterns that produce shame/guilt/condescension
- Words/phrases the voice doc lists as banned

### Test 5: Format Check

[Project-specific format rules. Examples of the SHAPE:]
- Sentence length policy
- Exclamation point policy
- Vocabulary swaps (`<old word>` → `<new word>` per voice doc)
- Banned conversational fillers (e.g. "Let's", "Want to...?")

## Step 3: Output Format

For each piece of text reviewed, output:

```
TEXT: "[the text]"
PASS/FAIL: [result]
ISSUES: [list any failures by test number]
SUGGESTED FIX: [rewrite if failed]
```

## [Optional Category-Specific Rules]

If your project has a special category of UI text (e.g. user-facing suggestion chips, quick replies, error messages with their own register), add rules here. Examples of the SHAPE:

- **Source-of-voice rule:** chips/replies are the user's voice, not the brand's. Different tests apply.
- **Hard caps:** max N items, max M characters.

## $ARGUMENTS

If arguments are provided, audit that specific text. Otherwise, audit the most recently written user-facing text in the conversation.
