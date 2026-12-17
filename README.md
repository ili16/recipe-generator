# recipe-generator

> **Personal vibe-coding playground — work in progress.** Code quality and features are
> evolving; expect rough edges.

Go REST API backend for an AI-powered recipe generator. Generates and refines structured
recipes with OpenAI, persists them to PostgreSQL, and authenticates via Keycloak OIDC.

For the full API contract, code map, and known constraints see [AGENTS.md](AGENTS.md).
For where this is headed (agentic tool-calling chat) see [specs/AGENT_CHAT.md](specs/AGENT_CHAT.md).

## Docs

- [Architecture](docs/architecture.md), [data flow](docs/data-flow.md), [UI/UX](docs/ux.md)
- Decisions: [docs/decisions/](docs/decisions/)
- Specs: [specs/](specs/)

## Stack

- **Language:** Go 1.25 (stdlib `net/http`, no framework)
- **Database:** PostgreSQL via `pgx/v5`, migrations with goose
- **Auth:** Keycloak OIDC — JWKS validation + optional token introspection
- **LLM:** OpenAI (`github.com/openai/openai-go`)
- **Local dev:** Docker Compose (Postgres)

## Getting Started

### Prerequisites

- Go 1.25+
- Docker & Docker Compose
- A Keycloak instance with a realm and client configured (see `../keycloak/`)
- An OpenAI API key

### Setup

```bash
docker compose up -d     # Postgres
make migrate-up          # schema
OPENAI_KEY=... DB_URL=... KEYCLOAK_URL=... go run ./cmd/
```

The API listens on `:8080`. Override with `PORT`.

> There is no `.env` wiring and no `.env.example` — configuration is read from the process
> environment only. Export the variables or prefix the `go run` line as above.

## Environment Variables

Required: `OPENAI_KEY`, `DB_URL`, `KEYCLOAK_URL`.

Everything else (auth tuning, rate limits, LLM budget caps, OpenTelemetry) is optional and
documented in [AGENTS.md](AGENTS.md#required-environment-variables).

## API

33 routes under `/api/v1`, grouped by auth requirement (public · optional-auth LLM ·
authenticated · admin). The canonical, up-to-date table lives in
[AGENTS.md](AGENTS.md#api-contract-current) — it is kept in sync with `cmd/main.go`'s route
registration and is the one to trust.

## Development

```bash
go test ./...       # tests
go vet ./...        # vet
make migrate-up     # apply migrations
make migrate-down   # roll back one
make migrate-status
```

## Notes

- Azure has been fully removed from code, dependencies, and runtime. PostgreSQL is the only
  persistence layer.
- Port 8080 may conflict with `kubectl port-forward`. Use `PORT=8090 go run ./cmd/`.
