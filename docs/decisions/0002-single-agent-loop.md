# 0002: One tool-calling agent loop over server-held threads
Status: accepted

## Context
The first design had one endpoint and one hardcoded prompt per capability, and four incompatible stateless-resend chat protocols. Each resend uploaded every full recipe again, with no cap. The user chose actions by picking a screen, so "make it vegan" worked only on one screen.

## Decision
`POST /api/v1/chat` is the only AI endpoint. The client sends one message and a `conversation_id`. The server holds the thread (`conversations`, `conversation_messages`), runs a loop over a tool catalog, and streams SSE events (`token`, `tool_start`, `tool_end`, `artifact`, `done`, `error`).
- Bounds: 6 iterations, 4 minute deadline, budget re-check between iterations, 40 message cap with compaction into one summary.
- A cheap router classification picks model and tool subset. Any router failure runs the full loop.
- Tools return JSON. Ownership comes from the request context, never from arguments. A tool error goes back to the model as an authored message, not `err.Error()`.
- Recipes are drafts in the session until `save_recipe`. Anonymous threads and drafts live in memory for 2 hours.

## Consequences
- Per-capability endpoints (`/generate`, `/refine-recipe`, `/suggest`, `/cooking-chat`) are deleted. New capability means a new tool.
- The client keeps only `conversation_id`.
- In-memory anonymous state pins the service to one replica until moved to Postgres or Redis.
- Detail: `specs/AGENT_CHAT.md`. Where it says "not implemented", the code wins.
