# Claude Code Skills

A small collection of personal Claude Code skills covering planning, prompt-writing, code review, and verification discipline.

## What's in here

| Skill | Purpose |
|---|---|
| `brainstorming` | Turns ideas into approved designs through one-question-at-a-time dialogue. Hard-gates implementation until a design is approved. |
| `writing-plans` | Turns a spec into a TDD-shaped, bite-sized implementation plan. Pre-planning checks for data flow, control boundaries, ground-truth verification. |
| `writing-prompts` | Authors handoff prompts for other agents/sessions. Enforces source-anchored claims, CLAUDE.md constraint inheritance, and runnable "done" oracles. |
| `requesting-code-review` | Dispatches a code-reviewer subagent at the right checkpoints with the right context. |
| `verification-before-completion` | Iron-law gate: no completion claims without freshly-run verification evidence. |

## Install

Drop a skill folder into your Claude Code skills directory:

```bash
git clone <this-repo> claude-skills-public
cp -r claude-skills-public/<skill-name> ~/.claude/skills/
```

Or pick and choose — copy only the skills you want.

After install, restart Claude Code and the skills will be discoverable. Invoke directly with `/<skill-name>` or let Claude pick them up when their description matches.

## Notes

- These skills assume you're working with Claude Code. Adaptations for Copilot CLI / Gemini CLI are not included.
- `writing-plans` and `writing-prompts` reference a `docs/plans/`, `docs/prompts/`, and `docs/research/` convention. If your project uses different paths, edit the skill files after copying.
- `requesting-code-review` dispatches a `superpowers:code-reviewer` subagent — install the [superpowers plugin](https://github.com/anthropics/claude-code) or adapt the dispatch target to whichever reviewer agent you have available.

## License

MIT — see [LICENSE](LICENSE).
