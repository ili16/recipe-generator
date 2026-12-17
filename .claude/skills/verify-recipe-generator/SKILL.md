---
name: verify-recipe-generator
description: Prove a change to the recipe-generator Go backend works. Runs build, vet and tests, then (when Docker is available) boots the API against local Postgres and checks /health. Use before declaring any backend task done.
---

# verify-recipe-generator

Surface: an HTTP API on `:8080` (`cmd/main.go`). Evidence is command output and HTTP responses.

## 1. Static and unit (always)

```bash
go build ./... && go vet ./... && go test ./...
```

Passing means exit code 0 for all three. Paste the `go test` summary lines as evidence. This needs no database, Keycloak or OpenAI key.

## 2. Launch (needs Docker)

`auth.New` fetches the Keycloak JWKS at startup, so the API does not boot without a reachable Keycloak realm. Start the factory dev stack (`dev-stack/compose.yaml` in `welt-67/software-factory`: Postgres, Keycloak on `:8080`, LGTM) and create a realm in it. Run the API on another port, because Keycloak holds `:8080`.

```bash
make migrate-up   # DB_URL must point at the dev stack's Postgres
export OPENAI_KEY=dummy PORT=8081
export KEYCLOAK_URL=http://localhost:8080/realms/<realm>
go run ./cmd/ &  echo $! > /tmp/recipe-api.pid
```

Ready means `curl -fsS localhost:8081/health` returns `{"status":"Healthy"}`.

## 3. Doctor

Postgres answers (`pg_isready`), `make migrate-status` shows no pending migration, and the realm's `/protocol/openid-connect/certs` returns keys.

## 4. Drive

- Anonymous: `GET /health`, `GET /api/v1/tools` (public kitchen tools, no model call).
- Authenticated routes need a token from that realm.
- Never call `/api/v1/chat` or `/transcribe` in a verification run unless the task is about them. They spend real OpenAI money, capped per user by `internal/billing`.

## 5. Cleanup

`kill $(cat /tmp/recipe-api.pid)`, then stop the dev stack you started. Use `down -v` only if you created the data.

## Gotchas

- Startup fails fast if `OPENAI_KEY`, `DB_URL` or `KEYCLOAK_URL` is unset (`validateEnvVars`).
- Section 2 onward was written from the code and has not been run end to end. The authoring environment had no Docker daemon. Fix this file the first time you run it for real.
- Set `OTEL_ENABLED=true` and `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318` to see traces in the factory LGTM stack. Every signal should carry `project=recipe-generator`.
