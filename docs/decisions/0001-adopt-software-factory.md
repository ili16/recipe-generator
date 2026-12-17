# 0001: Adopt the software factory
Status: accepted

recipe-generator follows the rules in the factory's `CLAUDE.md` and uses pstack as its agent workflow
(`.claude/settings.json` enables `pstack` and `factory`).

## Conforms
- Go backend, Postgres (pgx, goose migrations), Keycloak OIDC with JWKS validation.
- OTLP traces, metrics and logs, no-op unless `OTEL_ENABLED=true`. `service.name` and `project` are set on the resource.
- Draft-PR flow. No secrets in the repo.

## Deviations (each needs its own ADR or a fix)
- **API contract is prose.** `specs/API_CONTRACT.md` is hand-written Markdown, and the Expo client calls it by hand (`apiService.ts`). The factory wants OpenAPI or protobuf with generated clients. Fix: write the OpenAPI document from the routes in `cmd/main.go`, generate the TypeScript client, delete the hand-written one.
- **Local observability is not LGTM.** The backend reads `../observability/` (otel-collector, Prometheus, Grafana). Fix: use the factory `dev-stack/` and drop the sibling folder.
- **Client is Expo (React Native Web).** Web first holds. Native Android and Apple clients are not built, so ADR 0002's "always native" is not yet tested here.
- **Direct OpenAI SDK.** Intentional. The one call path is `internal/llm`, which records cost and telemetry for every call.
