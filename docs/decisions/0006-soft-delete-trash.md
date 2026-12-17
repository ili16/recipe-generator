# 0006: Recipe delete is soft, with 30 days in the trash
Status: accepted

## Decision
`DELETE /delete-recipe/:id` sets `recipes.deleted_at`. `GET /recipes/trash` lists, `POST /recipes/:id/restore` undoes. `internal/worker` purges rows trashed over 30 days (`trashRetention`). Queries for the library ignore deleted rows. Account deletion (`DELETE /account`) removes the user's data and the Keycloak account.

## Why
Chat and voice make accidental deletes cheap. The column existed from the first migration, so the cost was queries and a worker.

## Consequences
Anything counting or listing recipes must filter `deleted_at IS NULL`. The purge is the one place data is truly destroyed.
