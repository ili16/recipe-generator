# Data flow

Status: describes what exists on 2026-12-17.

## 1. A chat turn

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware
    participant L as Agent loop
    participant O as OpenAI
    participant S as Storage
    C->>M: POST /chat {conversation_id, message, attachments}
    M->>M: Optional auth → rate limit → budget guard
    M->>L: caller (user id or IP)
    L->>S: load thread (or in-memory thread if anonymous)
    L->>O: router classification (Decisions API)
    loop up to 6 iterations, 4 min
        L->>O: thread + tool defs
        O-->>L: tokens / tool calls
        L-->>C: SSE token · tool_start
        L->>S: tool reads/writes, scoped to caller
        L-->>C: SSE tool_end · artifact
        L->>S: record llm_usage_events (cost)
    end
    L->>S: append messages, compact if over 40
    L-->>C: SSE done {conversation_id}
```

Anonymous callers get an in-memory thread and drafts (2 hour TTL). Tools that touch durable state return a sign-in-required error to the model.

## 2. Recipe lifecycle

```mermaid
flowchart LR
    IN[text · URL · photo] --> GEN[generate_recipe]
    GEN --> DRAFT[draft in session\nartifact card]
    DRAFT -->|transform_recipe| DRAFT
    DRAFT -->|save_recipe or\nchat/drafts/save| REC[(recipes + ingredients\n+ steps + versions)]
    REC -->|PATCH update-recipe| REC
    REC -->|delete| TRASH[deleted_at set]
    TRASH -->|restore| REC
    TRASH -->|30 days, worker| GONE[purged]
```

Drafts never touch the database. Saving is the single write path (`AddRecipeStructured`) and fills the recipe row, ingredients, steps, a version, timeline events and sources together.

## 3. Planning to shopping to cooking

```mermaid
flowchart LR
    PLAN[plan_week / set_plan_day] --> MP[(meal_plans · items)]
    MP --> GL[grocery list\nconsolidated by canonical food]
    PAN[(pantry_items)] --> GL
    GL --> TICK[(grocery_ticks)]
    MP -->|mark cooked| COOK[one transaction]
    COOK --> CT[cooked_at on plan item + recipe]
    COOK --> DED[pantry deduction\nconverted via ingredient_grams]
```

Ingredient names are matched by their bare food (`NormalizeItem`, then `canonical_item()` aliases). The deduction skips anything it cannot convert rather than guessing. See ADR 0007.

## 4. Identity and scope

```mermaid
flowchart LR
    T[Bearer token] --> V[JWKS verify\n+ introspection if secret set]
    V --> U[users.oauth_id upsert → user id in context]
    U --> Q[storage queries]
    Q --> SC{inScope}
    SC -->|row.household_id = caller's| OK[visible]
    SC -->|no household and row.user_id = caller| OK
    SC -->|else| NF[not found]
```

## 5. Cost and limits
Every model call goes through `internal/llm`, which records tokens and estimated USD in `llm_usage_events` and emits telemetry. `billing.Guard` compares the month's spend to the cap (default 2 USD, per-user override) before a call, and the loop re-checks between iterations. `/transcribe` uses a flat per-call estimate.

## 6. Background and derived data
- Worker: recompute `user_cooking_profiles`, purge recipes trashed over 30 days.
- Learn on save: `LearnGrams` and `LearnAliases` fire detached after a recipe save and fill `ingredient_grams` and `ingredient_alias` from the cheap model.
- Backfills for older data: `backfill-aisles`, `backfill-aliases`, `backfill-grams`. Run aliases before grams on a cold database.
- Video transcripts are cached globally by Instagram shortcode (`video_transcripts`).

## 7. Observability
OTLP out only. Resource attributes `service.name` and `project`. Metrics for LLM calls, tokens, generate and save volume. Logs via `slog`.
