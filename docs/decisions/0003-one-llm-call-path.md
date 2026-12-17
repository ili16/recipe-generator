# 0003: All model calls go through internal/llm
Status: accepted

## Context
The factory prefers a gateway for model access. This service calls OpenAI directly (ADR 0001 lists it as an intentional deviation). Cost caps and telemetry only work if no call can bypass them.

## Decision
- Every model call uses `llm.Call[T]`, `llm.CallMessage` or `llm.Decide`. They record cost (`llm_usage_events`) and OTLP telemetry unconditionally.
- Prompts are `go:embed` text files in `internal/llm/prompts`. `PromptVersion` is a content hash of those that shape a saved recipe.
- Two model tiers: `LLM_MODEL` for recipes, `LLM_ASSIST_MODEL` for cheap work (grams, aliases, titles). Classification uses the Decisions API.
- Structured output uses JSON schema response formats, typed on the Go side.

## Consequences
- Adding a call site means picking a `CallType` so it shows in cost and metrics.
- Pricing lives in `internal/billing/pricing.go`. An unknown model falls back to the recipe model price, so add new models there.
- Swapping provider touches one package.
