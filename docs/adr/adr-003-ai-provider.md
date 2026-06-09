# ADR-003 — AI Provider: Anthropic Claude API

**Date:** June 2026  
**Status:** Accepted  

---

## Context

StudyPilot AI's core value proposition depends on high-quality AI generation
of flashcards, quizzes, and summaries from study material. The quality,
reliability, and ease of integration of the AI provider is critical. We
evaluated three providers: Anthropic Claude, OpenAI GPT, and open-source
models via Ollama.

---

## Options Considered

### Option A — Anthropic Claude API
- Claude models perform exceptionally well on structured output tasks
  (generating JSON flashcards, quiz questions with specific formats)
- Long context window — can process lengthy documents in a single call
- Reliable API with clear documentation
- Strong instruction-following — prompt engineering is straightforward
- claude-haiku-4-5 provides a fast, cost-effective option for generation tasks

### Option B — OpenAI GPT API
- Highly capable and widely used
- GPT-4o has strong structured output support
- More expensive at scale than Claude Haiku
- Both are viable — this is a judgement call rather than a clear winner

### Option C — Open-source models via Ollama (Llama, Mistral)
- Free to run locally
- Requires significant hardware (GPU) for good performance
- Cannot be easily hosted in a cost-effective way for a web app
- Output quality for structured generation tasks is less reliable than
  frontier models
- Not practical for a hosted production application

---

## Decision

**Anthropic Claude API (claude-haiku-4-5 for generation tasks).**

Claude's strong instruction-following and structured output capabilities make
it well-suited for generating flashcards and quizzes in a consistent JSON
format. The long context window means we can pass full document text without
complex chunking logic in v1. Claude Haiku provides fast response times at
a low cost, which is important for a good user experience during generation.

---

## Consequences

- API key is stored as an environment variable, never committed to the repo
- All AI calls go through a dedicated `services/ai_service.py` module
- Prompts are stored as templates in `services/prompts/` for easy iteration
- We implement retry logic with exponential backoff for API failures
- We set max_tokens limits per task type to control cost
- Rate limiting is handled at the service layer to prevent runaway costs