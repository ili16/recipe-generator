# 0005: Households share data through one scope predicate
Status: accepted

## Context
Partners cooking together need one fridge, one plan and one recipe library, and need to leave without anyone losing their recipes.

## Decision
- `households` table plus a nullable `household_id` on `users`, `recipes`, `pantry_items`, `meal_plans`. A user is in at most one household.
- Every foreign key is `ON DELETE SET NULL`, never cascade.
- Nothing is re-owned. `user_id` always records the author, which makes leave and disband a revert.
- Reads use one predicate, `inScope` (`storage/scope.go`): row's `household_id` equals the caller's, or the row has none and the caller owns it. Writes stamp the household.
- Pantry uniqueness is per household, so one household has one flour line. Collections stay personal.
- Exit: recipes and pantry revert to their authors, future plan days are deleted, past ones kept.

## Consequences
- Without a household the predicate collapses to the old `user_id` check, so the feature was inert until used.
- Any new table with user data must use `inScope` or state why not (`ingredient_grams` and `ingredient_alias` are deliberately global).
