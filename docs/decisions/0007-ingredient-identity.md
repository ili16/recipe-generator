# 0007: Ingredient identity is a bare food key, with canonical names and grams
Status: accepted

## Context
Pantry match, grocery consolidation and cooked deduction all need to know that `onion`, `Medium onion, sliced` and `Zwiebel` are one food, without a hand-curated database.

## Decision
- `recipe_ingredients.item` keeps the written text and is what renders. The key is `NormalizeItem`: cut at the first comma or bracket, lowercase, drop a leading size word. Two copies exist (Go `model.NormalizeItem`, SQL `normalize_item()`). Change both. Tests pin them.
- `ingredient_alias.canonical` merges the same food under another name (`zwiebel` to `onion`). `class` is a substitutable food (`spaghetti` to `pasta_dry`) and must never reach matching, grocery or deduction. Only a future substitution feature may read it.
- `ingredient_grams` stores weight per (item, unit), keyed per language. Grams are never merged through canonical.
- `ToGrams` receives the original wording, since the size word lives there.
- Both tables are filled by the cheap model after a recipe save (`LearnAliases`, `LearnGrams`), idempotent, with backfill commands. Cheap, global, no user data.
- Deduction skips what it cannot convert. It never estimates.

## Consequences
A new language or unit needs no code, only model fills. Wrong fills are fixable by a migration (see `00046`, `00048`, `00050`).
