# 0004: Postgres is the only store, recipes are structured
Status: accepted

## Context
Early versions mixed object storage and cloud services. Recipes were free-form markdown, which cannot drive grocery lists, nutrition or scaling.

## Decision
- Postgres via pgx, schema by goose migrations in `db/migrations`. No object storage, no cloud SDKs. Photos travel inline and are not stored, except a capped feedback screenshot.
- A saved recipe is rows: `recipes`, `recipe_ingredients`, `recipe_steps`, `step_ingredients`, `recipe_versions`, `recipe_timeline_events`, `sources`, tags. `recipes.content` still holds rendered markdown for display.
- `storage.AddRecipeStructured` is the only write path. Every edit adds a version with a change note.
- The schema was created from scratch. Migrations are forward only in practice.

## Consequences
- Aggregates (grocery, pantry match, graph) are SQL.
- `specs/DATA_MODEL.md` lags the migrations. Read the migrations.
