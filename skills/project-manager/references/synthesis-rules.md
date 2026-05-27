# Synthesis Rules (Phase 5)

## 1. Complexity tier (derived, never asked directly)
Score the draft on: user types, persistence, integrations, feature count, compliance/perf.
- **small:** single user type AND (no persistence or trivial) AND no integrations AND one
  core feature. → Output: `spec.md` (BRD+PRD+SRS collapsed) + `plan.md`.
- **large:** ANY of: multi-role/multi-tenant, ≥3 integrations, compliance/regulatory OR
  hard perf constraints, an AI/ML pipeline. → Output: layered set
  (`REQUIREMENTS.md` + `SRS.md` + `ARCHITECTURE.md` + `plan.md` + `CLAUDE.md`), splitting
  `DATA_MODEL.md`/`API_SPEC.md`/`SECURITY.md`/`DECISIONS.md` only where that dimension is non-trivial.
- **medium:** anything between. On the boundary, pick the LEANER set and note which files
  can be added later. → `REQUIREMENTS.md` + `SRS.md` + `ARCHITECTURE.md` + `plan.md` (+ `CLAUDE.md`).
State the chosen tier and rationale to the user and record it in the output.

**What counts as compliance/sensitive data:** handling payments or financial records,
PII, health data, credentials/auth at scale, or any explicitly regulated domain
(GDPR/HIPAA/PCI/SOC2). Sensitive-data handling is itself a tier-scoring signal — score it
toward `large`.

**Security split rule:** If the Phase 4 gap-checklist logged any security or compliance
gap, OR the product handles sensitive data (above), emit a dedicated `SECURITY.md`
regardless of tier — do not fold security into `ARCHITECTURE.md` in that case.

**LLM-instructions rule:** If `ai-llm-product` is a confirmed tag OR the interview
surfaced an embedded LLM/ML capability (a model call, prompt, agent, RAG, or generation
step is core to a feature), emit the product's LLM contract regardless of tier:
- Large/medium tier → a dedicated `LLM_INSTRUCTIONS.md` (template provided).
- Small tier → an "LLM Instructions" section appended to `spec.md` (same headings).
Cover system/role, prompt templates, output contract, CoT guidance, grounding/RAG,
context management, evaluation, and forbidden patterns. Apply the same precision and
never-invent rules — log an Open Question for any guardrail or threshold the user didn't give.
If the product has no AI/ML component, do NOT emit this file or section.

**Open-questions rule:** Every Open Question logged in any phase must have a home in the
output — never drop one. Small tier → the `## Open Questions` section of `spec.md`.
Medium/large tier → emit a dedicated `open-questions.md` (template provided) whenever
`pm_open_questions > 0`; omit it only when the count is zero.

## 2. Precision rules
- Rewrite soft statements into measurable ones, OR log an Open Question to get the number.
  Never emit "should be fast."
- Every output feature carries ≥3 Given/When/Then ACs incl. ≥1 error case + ≥1 edge case.
- **Final scan before writing:** sweep every generated requirement for soft adjectives
  ("fast", "easy", "scalable", "secure", "intuitive", "robust") with no metric — rewrite
  each with a measurable target or log an Open Question, and confirm every feature meets
  the ≥3-GWT-AC bar above before writing.

## 3. Guardrails
WHERE a stack is decided: pin versions, add "NOT <alternative>" negative declarations on
high-risk choices, a Forbidden Patterns section, and per-feature "Do Not Implement" fences.
WHERE the stack is undecided: log it as an Open Question; do NOT pick a stack.

## 4. plan.md slice anatomy — ALWAYS produced
Slice 0 is always the walking skeleton (thinnest end-to-end path). Each slice:
- Implements: <SRS FR-ids>
- Depends on: <earlier slice only — never a later one>
- Build steps: ordered
- Definition of Done (Given/When/Then)
- ▶ How to verify: concrete action + expected observable result
- Status: ready | blocked → <Open Question id>

## 5. Traceability
Emit a table: every output FR → BRD goal → PRD feature → build slice. Flag any orphan
(FR with no slice) for the user; never omit it.

## 6. Forbidden-pattern / negative-declaration library
When a stack is decided, attach the relevant negative declarations, e.g.:
- Node/web: "Use Fastify — NOT Express." / "Use Vitest — NOT Jest unless specified."
- Python: "Use uv — NOT pip/poetry unless specified." / pin major versions.
- Data: "Use Postgres — NOT MongoDB for relational data."
(Only emit declarations for stacks actually chosen; never invent a stack.)
