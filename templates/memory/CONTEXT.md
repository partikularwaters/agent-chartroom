# Memory (memory/CONTEXT.md)

Local contract for everything under `memory/`. The master index
points here; this file owns the save rules. Read this file before
writing any memory.

## What this area holds

- `people/`: relationships, one file each, closest first in INDEX.md.
- `groups/`: communities and groups, same shape.
- `YYYY-MM-DD.md`: daily logs. Raw material, not authority.
- `topics/`: per-topic memory, one folder per topic. Index:
  `topics/INDEX.md`. Local contract: `topics/CONTEXT.md`.

Durable truth lives in its owning file. `MEMORY.md` is a thin router:
always-on essentials plus pointers; substance lives in the owning
topic file.

## What gets preserved

- Durable facts: identity, preferences, relationships, commitments.
- Decisions the human made, with the reasoning, not only the outcome.
- Problems solved that took real work, so the problems are not
  solved twice.
- Verified outcomes: what was actually checked, and how.
- Provenance for each fact. The agent's interpretation and the
  human's acceptance are recorded separately.

## What gets ignored

- Blow-by-blow process: tool calls, drafts, dead ends.
- Detail recoverable from the work itself.
- Anything already canonical elsewhere. Link, never restate.
- Secrets, credentials, verification codes: never persisted.
- Transient state: what the agent was about to do.

## Write authority

- At the end of substantive work, the agent may write today's daily
  log and the owning file of a changed fact. `MEMORY.md` changes
  only when an always-on essential or a pointer changes. Nothing else
  without asking.
- Promote, do not pile: a durable fact goes to its owning file, never
  only into a daily log.
- Correct in place: when a fact changes, update the old entry; never
  leave two competing versions standing.
- New subfolders or contracts: propose first, build on approval.

## Save mode

At the end of substantive work: walk the session through the
preserved and ignored lists, promote durable facts to owning files,
correct in place, persist no secrets.

## Restore mode

At session start or after compaction: read `AGENTS.md`, then
`CONTEXT.md`, then `MEMORY.md`. Open only the areas the task
needs. Surface contradictions between records honestly; never
silently resolve contradictions.
