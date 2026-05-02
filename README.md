# Claude Code Skills

A collection of Claude Code skills covering planning, prompt-writing, design discipline, session bookends, pipeline tracing, voice audits, and domain translation.

Two folders. **Top-level skills are portable** — drop them in and use them as-is. **Templates need customization** — they're skills tightly coupled to project conventions, ported here as scaffolds with `<PLACEHOLDER>` markers and a "customize before use" comment block at the top.

## Portable (use as-is)

| Skill | Purpose |
|---|---|
| `brainstorming` | Turns ideas into approved designs through one-question-at-a-time dialogue. Hard-gates implementation until a design is approved. |
| `writing-plans` | Turns a spec into a TDD-shaped, bite-sized implementation plan. Pre-planning checks for data flow, control boundaries, ground-truth verification. |
| `writing-prompts` | Authors handoff prompts for other agents/sessions. Enforces source-anchored claims, CLAUDE.md constraint inheritance, and runnable "done" oracles. |

## Templates (customize before use)

| Skill | Purpose | What to fill in |
|---|---|---|
| `templates/start-session` | Mandatory first-action grounding ritual. Reads operating contract + SSOT files, surfaces in-flight state, outputs a ~30-line Session Brief. | Your operating contract path; your SSOT file paths. |
| `templates/end-session` | Mandatory close-out. Synthesizes what changed, updates SSOTs, marks superseded docs, lists pending state. Closes the SSOT-decay loop. | Same as above; plus optional auto-memory directory. |
| `templates/design-check` | Design THINKING before code (composition, visual weight, spatial relationships), then loads the codified design system for execution. Includes WCAG contrast audit. | Your design system doc; your component tree; your brand color tokens. |
| `templates/pipeline-trace` | Five-layer trace (Source → Collection → Computation → Consumption → Feedback) with mandatory verify-don't-infer checks. Updates a pipeline SSOT after each trace. | Your migrations directory; your pipeline SSOT path. |
| `templates/voice-check` | Audits user-facing text against your project's voice/character doc. 5-test structure with PASS/FAIL output. | Your voice doc; your project's specific voice tests and format rules. |
| `templates/rosetta` | Translates plain-language friction into precise domain terms, acts on the translation, then teaches the term. Includes a domain corpus and append-only memory log. | `domains.md` (vocabulary corpus per discipline); your project name + user name. |

## Install

Drop a skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/raquelsiiings/claude-skills
cp -r claude-skills/<skill-name>/ ~/.claude/skills/
# Or for templates:
cp -r claude-skills/templates/<skill-name>/ ~/.claude/skills/
# Then open ~/.claude/skills/<skill-name>/SKILL.md and replace <PLACEHOLDER> markers.
```

After install, restart Claude Code and the skills will be discoverable. Invoke directly with `/<skill-name>` or let Claude pick them up when their description matches.

## Notes

- These skills assume you're working with Claude Code. Adaptations for Copilot CLI / Gemini CLI are not included.
- `writing-plans` and `writing-prompts` reference a `docs/plans/`, `docs/prompts/`, and `docs/research/` convention. If your project uses different paths, edit the skill files after copying.
- Templates marked with `<!-- TEMPLATE — Customize before use: -->` blocks at the top list every placeholder. Search for `<` to find every spot you need to edit.

## License

MIT — see [LICENSE](LICENSE).
