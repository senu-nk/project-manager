# AI / LLM Product — Type-Specific Questions (Phase 3)

Ask only what the universal phase didn't already cover. One at a time, options + escape.

## Questions
1. **Model(s).** "Which model(s) are in scope — a hosted API (OpenAI, Anthropic, etc.) or
   a self-hosted / fine-tuned model?" Options: Hosted API (specify provider) / Self-hosted open model /
   Fine-tuned / Not decided.
2. **Grounding / RAG.** "Does the model need to answer from private or up-to-date documents?" Options:
   No — general knowledge only / Yes — retrieval-augmented generation (RAG) / Not sure.
3. **Eval & quality bar.** "How will output quality be measured and what is the acceptable failure rate?" Free-text;
   probe for human review, automated evals, or acceptance thresholds.
4. **Guardrails & safety.** "What content or behavior must the product never produce?" Free-text; probe for
   topic restrictions, PII redaction, jailbreak mitigations.
5. **Cost & latency budget.** "What is the acceptable response time and per-query cost ceiling?" Free-text;
   probe for p95 latency target and monthly cost cap.
6. **Human-in-the-loop.** "Are there decisions where a human must review before the output is acted on?" Options:
   Fully automated / Human review for edge cases / Always human-approved / Not sure.
