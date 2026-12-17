# 0008: LLM routes are rate limited and budget capped, anonymous allowed
Status: accepted

## Decision
LLM routes (`/chat`, `/transcribe`, `/meal-plan/variants/:id`) are wrapped `Optional(rl.Guard(billing.Guard(handler)))`.
- One in-memory token bucket on a 10 minute window: 5 per IP anonymous, 15 per user (env tunable). Returns 429 `rate_limited`.
- Monthly spend cap per authenticated user, default 2 USD, override per user by an admin (`PATCH /admin/users/:id/budget`). Returns 429 `budget_exceeded`. Anonymous calls track no cost.
- `/feedback` has its own hourly limiter and accepts anonymous callers.

## Why
Anonymous try-out is the acquisition path, and a model bill must stay bounded per person.

## Consequences
Limiter state is per process (see ADR 0002 on replicas). Anonymous abuse is bounded only by the IP limit.
