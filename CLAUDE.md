# recipe-generator

Go backend and Expo web/mobile client for the recipe app. A project of the
[software factory](https://github.com/welt-67/software-factory); the factory's rules apply here.

@AGENT.md

## Factory rules
- Never push to `main`; open a PR. Agents open draft PRs.
- No secrets in the repo. Least-privilege tokens.
- Go backend, Postgres, Keycloak (OIDC). Clients are web first, native elsewhere only on demand.
- Observability is OTLP only. Every signal carries `service.name` and `project` (`internal/telemetry`).
- Record decisions as ADRs in `docs/decisions/`. Do not silently change the stack.
- Known gaps against the factory: `docs/decisions/0001-adopt-software-factory.md`.

## How to work (pstack)
- Start any non-trivial task with `/pstack:poteto-mode`. It picks the playbook (feature, bug fix, refactor, investigation).
- Name the data shape before you write logic. Prefer deleting code over adding it.
- Fix root causes. Test behavior, not implementation.
- Prove it works against the real artifact. `/verify-recipe-generator` is the project's check.
- Strip comments that restate code before review (`no-comments`). Keep comments that record a constraint.
- Reply short. No filler, no long dashes.
- Plugins load from `.claude/settings.json`. Run `/pstack:setup-pstack` once per machine to pick models.
