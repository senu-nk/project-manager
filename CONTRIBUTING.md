# Contributing

Thanks for your interest in improving the Project Manager skill.

## How it's structured

There is no runtime or build step — the skill is Markdown that a Claude Code session
executes. Everything lives under `skills/project-manager/`:

- `SKILL.md` — the always-loaded core: a gated 6-phase interview state machine. Keep it small.
- `references/` — material loaded only for the phase that needs it (classification signals,
  universal questions, type-specific question banks, the gap checklist, synthesis rules).
- `assets/output-templates/` — the document templates Phase 5 renders.

Keep the always-resident `SKILL.md` lean; push detail into `references/` so it loads on demand.

## Adding or editing a question bank

Each bank in `references/question-banks/<type>.md` follows the same shape: a short
"ask only what the universal phase didn't cover, one at a time, options + escape" preamble
and a numbered `## Questions` list. Mirror an existing bank (e.g. `saas.md`) when adding one,
and add the new type's signals to `references/classification-signals.md`.

## Testing a change

Skills have no unit tests — verify behavior by running it:

1. Load the skill (`/plugin marketplace add ./` then install, or copy into `~/.claude/skills/`).
2. Start an interview with a representative idea and walk it through all phases.
3. Confirm the observable behavior: which questions it asks, and that Phase 5 writes the
   expected files to `docs/specs/` with valid traceability and a `plan.md`.

## Reporting issues

Open an issue at https://github.com/senu-nk/project-manager/issues — include the phase the skill was in, the input that triggered it, and what you expected vs. what happened.

## Pull requests

- Keep changes focused; explain the "why" in the description.
- Match the existing tone and structure of the file you're editing.
- Don't bloat `SKILL.md` — prefer `references/` for anything phase-specific.
