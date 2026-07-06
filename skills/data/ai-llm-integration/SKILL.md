---
name: ai-llm-integration
description: Building LLM features provider-agnostically — model selection by capability tier, versioned prompts, tool use/structured outputs, RAG, evals as a hard requirement, streaming UX, cost/latency, safety, privacy, and observability. Use when adding or reviewing any AI/LLM feature (chat, extraction, RAG, agents, structured generation).
---

# AI / LLM Integration

Apply when building or reviewing any LLM-backed feature. This skill is **provider-agnostic**: everything here applies whether the team uses Anthropic, OpenAI, Google, or another provider. The project's ADR names the provider (choosing or changing it is a gated architecture decision); your job is to use whichever is approved well. The core discipline: an LLM feature without evals is untested code — treat missing evals like missing tests, and never ship one.

## Model selection

- Think in **capability tiers**, not brand names. Every major provider ships three: a **reasoning tier** (hardest problems — e.g. Claude Opus, GPT reasoning models, Gemini Ultra), a **balanced tier** (the default — e.g. Claude Sonnet, GPT standard, Gemini Pro), and a **fast/cheap tier** (high-volume, simple tasks — e.g. Claude Haiku, GPT mini, Gemini Flash). Check the provider's current model list at build time — names and generations change; the tier structure doesn't.
- Pick the **smallest tier that meets the quality bar** — validate against your eval set, not vibes. Start smaller, upgrade only if evals demand it.
- Wrap the provider SDK behind a **thin internal client interface** (one module owns model ids, retries, and telemetry) so swapping providers is a config + adapter change, not a codebase sweep.
- Pin explicit model ids in config; never rely on an implicit "latest" alias in production. **Document the choice** (which model, why, what quality bar it passed) next to the feature.
- Consider a **tiered** approach: cheap model for the common path, escalate to a stronger model on low confidence / hard cases.

## Prompt engineering

- **System prompts live in the repo, versioned** — as files/constants, not inline string literals scattered across code, and never edited only in a vendor console.
- Structure inputs with **XML tags** (`<context>`, `<document>`, `<question>`) so the model reliably separates instructions from data. Put static content first to benefit from prompt caching.
- Use **few-shot examples** for format/tone/edge cases; keep them in the versioned prompt.
- **Prompt changes are reviewed like code** (PR + eval run). A prompt tweak can regress behavior as badly as a logic change.

## Tool use & structured outputs

- When you need machine-readable output, define a **JSON schema** (via tool use / structured output) rather than parsing free text.
- **Validate** every model output against the schema. On failure, **retry** (re-prompt with the error, bounded attempts) or fall back — never pass unvalidated model output downstream.
- Keep tool definitions small, well-described, and side-effect-aware; the model's tool choice is untrusted input (see safety).

## RAG

- **Chunking**: chunk on semantic boundaries (headings/paragraphs) with sensible size + overlap; store metadata (source, section) for citation. Document the strategy.
- **Evaluate retrieval before shipping**: measure retrieval quality (recall/precision on a labeled query set) separately from generation. Bad retrieval, not the model, is the usual failure.
- **Citation grounding**: the model answers only from retrieved context and cites sources; instruct it to say it doesn't know rather than fill gaps. Show citations in the UI so answers are verifiable.
- Re-embed on content change; keep the embedding model pinned and record which version produced each vector.

## Evals — hard requirement

- **No AI feature ships without evals.** This is a gate, equivalent to test coverage.
- Build a **golden set** per feature: representative inputs with expected outputs / acceptance criteria, including edge and adversarial cases.
- Define **graded criteria** (correctness, format validity, groundedness, safety, tone) — code-graded where possible, LLM-as-judge or human where needed.
- Establish a **baseline before optimizing**; measure every prompt/model/RAG change against it so you can prove improvement, not just movement.
- Run **regression evals in CI** on prompt/model/pipeline changes; a drop below threshold blocks merge.

## Streaming UX

- Stream tokens for anything interactive. **Next.js**: stream from route handlers / RSC (`ReadableStream`, `streamText`-style) so first tokens render fast. **React Native**: render incrementally as chunks arrive; keep the UI responsive and cancelable.
- Always support **cancellation** (abort the request when the user navigates away) and show partial-progress + error states.

## Cost & latency engineering

- Use **prompt caching** for large stable prefixes (system prompt, few-shot, retrieved context reused across turns).
- **Batch** independent requests where latency allows; use the Batches API for offline/bulk work.
- Set **output-token budgets** (`max_tokens`) — unbounded generations cost and stall.
- Define **fallback tiers**: on timeout/overload, degrade to a faster model or a cached/canned response rather than failing hard.
- Track cost per feature (see observability) and treat a cost regression like a perf regression.

## Safety

- **Prompt-injection defenses** for tool-using / RAG agents: treat retrieved content and user input as untrusted; never let it silently override the system prompt or trigger privileged tools. Isolate instructions from data with structure.
- **Validate tool calls** before executing (allowlist, argument checks, human confirmation for destructive/irreversible actions). Bound **agent loops** with a max-iteration/step cap — never an unbounded while-loop.
- **Filter outputs** before display/action (PII leakage, injected links, unsafe content).
- **Graceful degradation** when the API errors/rate-limits: retry with backoff, then fall back — never hang or crash the surface.

## Privacy

- **Sending user PII to any third-party API is a gated architecture decision** (see `docs/02-approval-gates.md`) — get ADR approval before routing personal data to the LLM provider. Prefer redaction/minimization first.
- Set/record **data-retention flags** (e.g. zero-retention where required) and honor the contractual data-use terms. Document what data leaves the system.

## Observability

- **Log prompts, completions, model id, token counts, latency, and cost** keyed by a request/trace id — with **PII redacted** in logs.
- Track **cost per feature** and quality signals (validation-failure rate, retry rate, thumbs-down) over time; alert on regressions.
- Sample real traffic into the eval set to keep goldens representative.

## Anti-patterns to flag

- **Prompt tweaks shipped to prod without evals** → silent regressions.
- **Unbounded agent loops** or unlimited tool recursion → runaway cost/hangs.
- **Trusting model output without validation** (parsing free text, executing tool calls unchecked).
- Prompts as scattered inline literals / edited only in a console → unversioned, unreviewable.
- Hardcoded model alias with no documented rationale or eval backing.
- Sending PII to the provider without a gate.
- Skipping retrieval evaluation and blaming the model for RAG failures.
