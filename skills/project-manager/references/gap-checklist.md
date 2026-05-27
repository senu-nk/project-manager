# Gap Checklist (Phase 4 — Adversarial Review)

Evaluate the working draft against every item. For each gap: ask a targeted follow-up,
or (if the user can't/won't answer) log it as an Open Question with the affected
requirement noted. NEVER fabricate a value to fill a gap.

## Checklist
- [ ] **Happy-path-only:** every feature has its non-happy behavior defined.
- [ ] **Empty states:** what shows when there's no data yet?
- [ ] **Error handling:** what happens when an action fails / input is invalid?
- [ ] **Vague/untestable ACs:** any "fast", "easy", "intuitive" with no metric? → make
      measurable or log an Open Question.
- [ ] **Unconstrained scope:** any feature with no boundary / "Do Not Implement" fence?
- [ ] **Missing NFRs:** performance, security, scale, accessibility as relevant to the type.
- [ ] **Undefined personas:** every persona referenced is behaviorally defined.
- [ ] **Missing edge cases:** boundaries, limits, concurrency, permissions.

## Output of this phase
Record in the draft which items passed and which were logged as Open Questions
(increment `pm_open_questions`). If a security or compliance gap is found, mark the draft
as requiring a dedicated `SECURITY.md` at synthesis (see synthesis-rules.md §1).
