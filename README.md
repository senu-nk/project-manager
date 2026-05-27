# Project Manager — a spec-driven planning skill for Claude Code

Turn a vague idea into a **developer-ready requirements spec** and a **vertical-slice build plan** — by being interviewed one question at a time, not by filling in a blank template.

The skill runs a gated, 6-phase interview inside a Claude Code session and writes Markdown to `docs/specs/` in your project. It never guesses: gaps become explicit Open Questions, requirements are written with measurable, testable acceptance criteria, and you always get a `plan.md` of end-to-end slices starting from a walking skeleton.

## What you get

Depending on project complexity, the skill emits either:

- **Small projects:** a single collapsed `spec.md` (vision + product + requirements) plus `plan.md`.
- **Medium / large projects:** a layered set — `REQUIREMENTS.md`, `SRS.md`, `ARCHITECTURE.md`, `plan.md`, `CLAUDE.md`, and (only when warranted) `DATA_MODEL.md`, `API_SPEC.md`, `SECURITY.md`, `DECISIONS.md`, `LLM_INSTRUCTIONS.md`.

Every output carries Given/When/Then acceptance criteria, a traceability table, scope fences, and anti-hallucination guardrails (pinned versions + "NOT `<alternative>`" declarations) wherever a stack is decided.

## Install

### As a plugin (recommended)

```
/plugin marketplace add <your-username>/<repo>
/plugin install project-manager@project-manager-marketplace
/reload-plugins
```

> Replace `<your-username>/<repo>` with this repository's GitHub path once published.

### As a drop-in skill (no marketplace)

Copy `skills/project-manager/` into your project's `.claude/skills/` (or `~/.claude/skills/` for all projects):

```bash
cp -r skills/project-manager ~/.claude/skills/
```

Then start a new Claude Code session — drop-in skills are discovered at startup.
(`/reload-plugins` only applies to plugins installed via a marketplace, not hand-copied skills.)

### Local development on this repo

```
/plugin marketplace add ./
/plugin install project-manager@project-manager-marketplace
```

## Usage

The skill auto-triggers on build-intent phrasing, or invoke it explicitly:

- "I want to build a tool that…"
- "Help me spec out…"
- "Write requirements for…"
- `/project-manager`

Then answer the questions. The session is resumable — if you stop partway, re-invoking picks up from the last completed phase.

## How it works

| Phase | What happens |
|-------|--------------|
| 0 — Discovery | Captures the vision brief (problem, audience, core value, success criteria), absorbing anything you already volunteered. |
| 1 — Classification | Infers the project type from signals and asks you to confirm; routes vague ideas through MVP-shaping first. |
| 2 — Universal deep-dive | Personas, scope, data, integrations, constraints, definition-of-done. |
| 3 — Type-specific deep-dive | Loads only the question bank(s) for your confirmed type(s). |
| 4 — Gap detection | Adversarial review for missing error states, edge cases, untestable requirements — asks or logs each gap. |
| 5 — Synthesis | Picks the output set by complexity, writes the spec(s) + `plan.md`, emits the traceability table. |

Reference material (classification signals, question banks, templates) is loaded only for the phase that needs it, keeping the always-resident core small.

## Repository layout

```
.
├─ .claude-plugin/         # plugin.json + marketplace.json
├─ skills/project-manager/ # the skill (SKILL.md + references/ + assets/)
├─ README.md
└─ LICENSE
```

## License

MIT — see [LICENSE](./LICENSE).
