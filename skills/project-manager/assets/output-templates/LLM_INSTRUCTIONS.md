# <Product> — LLM Instructions

> Emitted only when the product embeds an LLM/ML capability (confirmed `ai-llm-product`
> tag or an AI component surfaced in the interview). This file makes the spec itself a
> prompt contract the build agent and the running product can execute against.

## System / Role Definition
<the model's role, persona, and hard guardrails — what it is, what it must never do or reveal>

## Prompt Templates
<for each LLM-backed feature: the system message + 1–2 few-shot user/assistant exchanges
that anchor format and tone; mark variables as {{like_this}}>

## Output Contract
<exact output format the model must produce — plain text / JSON schema / Markdown — with a
concrete example; state what happens on malformed output>

## Chain-of-Thought / Reasoning Guidance
<when the model should reason step-by-step vs. answer directly; whether reasoning is shown
to the user or hidden; any intermediate artifacts (refined requirements, plan) it must emit first>

## Grounding & Retrieval (RAG)
<knowledge sources the model must ground answers in; retrieval/query strategy; what to do when
no relevant context is found; acceptable hallucination rate and how it's detected>

## Context Management
<context-window budget; chunking/summarization strategy; what conversation history to keep vs.
truncate; any persistent memory/notes file the agent maintains>

## Evaluation & Feedback
<how output quality is measured (human review, automated evals, acceptance thresholds);
self-check prompts; the metric and target that defines "good enough" to ship>

## Forbidden Patterns
<topics/behaviors the model must never produce; PII handling; jailbreak/prompt-injection
mitigations; cost/latency ceilings it must not exceed>
