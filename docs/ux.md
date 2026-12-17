# UI/UX

Status: describes the shipped client on 2026-12-17. The visual target (tokens, elevation, accent roles) is `frontend/specs/DESIGN_SYSTEM.md`. Screen mockups are in `frontend/specs/stitch_smart_meal_and_recipe_hub/`.

## Principles
1. Chat first. The model picks the action, so no screen needs an AI button.
2. Artifacts, not prose. A recipe or plan is a card in the thread that later turns change in place.
3. Anonymous can try. Chat and Tools work without an account. Everything durable asks for sign-in at the moment it is needed.
4. Hands-free in the kitchen. Cooking mode is large type, one step at a time, voice and swipe.
5. German and English from day one. All strings go through `src/i18n`.

## Information architecture

```mermaid
flowchart TD
    SHELL[App shell\nrail on wide · tab bar on narrow]
    SHELL --> CHAT[Chat]
    SHELL --> REC[Recipes]
    SHELL --> MP[Meal plan]
    SHELL --> GR[Grocery list]
    SHELL --> PAN[Pantry]
    SHELL -.top row / footer.-> HIST[History: chat threads]
    SHELL -.-> TOOLS[Tools: calculators, seasonal]
    SHELL -.-> PROF[Profile]
    PROF --> PREF[Preferences]
    PROF --> HH[Household]
    REC --> COOK[Cooking mode]
    MP --> COOK
    CHAT --> COOK
    REC --> MAP[Map: ingredient graph]
```

Five tabs only, because a sixth does not fit a phone. A tab must point at a screen that exists.

## Core flows

| Flow | Path |
|---|---|
| Make a recipe | Chat → type, paste URL, attach photo or speak → recipe card → "make it vegan" edits the card → Save (sign-in if anonymous) |
| Plan a week | Chat "plan my week" or Meal plan screen → draft plan → apply → grocery list fills |
| Shop | Grocery list groups by aisle, merges the same food across recipes, subtracts pantry, ticks persist |
| Cook | Recipe → Cooking mode: overview, steps, done. Mark cooked deducts the pantry and records a rating |
| Stock the fridge | Pantry → add by hand or scan a photo → shows which saved recipes it enables |
| Share | Recipe or plan share link opens a public read-only page, no account |
| Cook together | Household: join by code, shared recipes, pantry and plan |

## Screens

| Screen | Purpose | Key states |
|---|---|---|
| Chat | Composer (text, URL, image, voice), streamed answer, tool progress, inline cards, option chips | empty, streaming, budget exceeded, rate limited, signed out |
| History | Thread list, rename, delete | empty |
| Recipes | Library, quick filters, collections, trash, edit, vote, history of versions | empty, trash, filtered |
| Meal plan | Week view, day card, today banner, picker, batch cooking, share | empty week, leftovers |
| Grocery list | Aisle-grouped lines with ticks | empty, all ticked |
| Pantry | Items, staples, stock level | empty |
| Cooking mode | Overview, step, refined, done phases | hands-free on/off |
| Profile, Preferences, Household | Account, diet and dislikes, language, budget use, household code | no household |
| Tools | Dough, brine, vinaigrette, salt maths, seasonal calendar | no account needed |
| Login | Keycloak OIDC, Google hint | |
| Shared recipe / plan | Public read-only | invalid token |

## Cross-screen conventions
- Responsive shell: rail from the wide breakpoint, bottom tab bar below it.
- Errors from the API carry a `code`. The client maps codes (`rate_limited`, `budget_exceeded`, `draft_expired`) to translated messages, never raw text.
- Feedback sheet and a periodic pulse are reachable everywhere, signed in or not.
- Dark and light themes via `ThemeContext`. Known problem: one accent colour serves every role. The design system spec is the fix.

## Open UX work
- Real token set and accent roles (`DESIGN_SYSTEM.md`).
- Discover and creator feed tables exist in the schema but have no screen. Do not add a tab before the screen exists.
