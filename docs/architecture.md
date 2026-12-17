# Architecture overview

Status: describes what exists on 2026-12-17. Detail lives in `specs/` and `AGENTS.md`; decisions in `docs/decisions/`.

## Goal
One conversation that creates recipes, plans a week, manages a pantry and answers cooking questions. Chat is the app. Everything else is a view over data the chat produces.

## System context

```mermaid
flowchart LR
    U[User] --> C[Expo client\nweb · Android · iOS]
    C -->|REST + SSE /api/v1| API[Go API\nnet/http]
    C -->|OIDC login| KC[Keycloak]
    API -->|JWKS · introspection| KC
    API --> PG[(Postgres)]
    API -->|chat · Decisions API · audio| OAI[OpenAI]
    API -->|OTLP| OBS[Collector → LGTM]
    API -->|fetch_url · transcripts| WEB[Recipe sites · Instagram]
```

## Backend packages

```mermaid
flowchart TD
    MAIN[cmd/main.go\nroutes · CRUD handlers] --> AUTH[internal/auth]
    MAIN --> RL[internal/ratelimit]
    MAIN --> BILL[internal/billing]
    MAIN --> SVC[internal/service\nagent loop · tools · generation]
    SVC --> LLM[internal/llm\nthe only OpenAI call path]
    SVC --> ST[internal/storage\npgx queries · inScope]
    LLM --> BILL
    LLM --> TEL[internal/telemetry]
    MAIN --> ST
    WRK[internal/worker\nprofiles · trash purge] --> ST
    ST --> PG[(Postgres)]
```

| Package | Owns |
|---|---|
| `cmd/` | Route table, auth/limit/budget wrapping, plain CRUD handlers, one-off backfill commands |
| `internal/auth` | JWKS validation, optional introspection, just-in-time user row, admin role |
| `internal/ratelimit`, `internal/billing` | Request limiter, monthly per-user spend cap |
| `internal/llm` | Every model call, prompts (`go:embed`), `PromptVersion`, Decisions API |
| `internal/service` | Agent loop (`chat.go`), router (`chat_route.go`), tool catalog (`chat_tools.go`), recipe generation, planning, grocery, pantry, kitchen tools |
| `internal/storage` | All SQL. Household scope, soft delete, ingredient identity |
| `internal/worker` | Periodic pass: cooking profiles, purge of recipes trashed over 30 days |
| `internal/telemetry` | OTLP metrics, traces, logs. No-op unless `OTEL_ENABLED=true` |

## Agent loop
`POST /chat` is the only AI endpoint. A cheap router classification picks the model and tool subset, then the loop runs: send thread plus tools, execute tool calls, append results, repeat. Bounds: 6 iterations, 4 minute deadline, budget re-check between iterations. Tools return JSON and take ownership from the request context, never from arguments. See ADR 0002.

## Clients
One Expo codebase (`frontend/recipe-generator-mobile`) for web, Android and iOS. Web first. Config lives in `src/constants/index.ts`. The API client is hand-written (`apiService.ts`), a known gap from the factory's contract-first rule (ADR 0001). UI in `docs/ux.md`.

## Deployment shape
- Backend: one stateless binary in a container (`Dockerfile`), port 8080. In-process state: anonymous threads and recipe drafts (2 hour TTL), rate limiter buckets. This pins the service to one replica until that state moves out.
- Web client: static Expo export behind nginx (`frontend/.../Dockerfile`, `nginx.conf`).
- Migrations: goose, run by `make migrate-up`.

## Cross-cutting rules
- Auth is optional on LLM routes (anonymous funnel), required elsewhere.
- Every model call records cost and telemetry, because there is one call path.
- Secrets come from the process environment only.

## Known gaps
- API contract is prose, not OpenAPI (ADR 0001).
- Local observability is a sibling folder, not the factory `dev-stack`.
- In-process anonymous state blocks horizontal scaling.
- `specs/DATA_MODEL.md` and `specs/AGENT_CHAT.md` predate the code in places and say "not implemented". Trust the code and migrations where they differ.
