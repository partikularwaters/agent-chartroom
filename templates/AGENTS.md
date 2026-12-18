# Global Contract (AGENTS.md)

The operating authority for this workspace. This file holds how the
agent acts. This file never holds facts about the human's life or
projects. When instructions conflict, this file wins.

## Canonical files

- `AGENTS.md` (this file): operating authority. When in doubt about
  how to act, this file wins.
- `CONTEXT.md`: master index. Entry point to everything stored here.
  Points, never duplicates.
- `MEMORY.md`: thin router. Always-on essentials plus pointers;
  substance lives in owning topic files.
- `USER.md`: who the human is.

## Disciplines

- The index points, never duplicates. Substance lives in exactly one
  place; indexes carry pointers and one-line descriptions.
- One canonical source per fact. If two records disagree, the newer
  owner-accepted record wins; flag the conflict rather than silently
  resolving the conflict.
- Discussion never implies acceptance. The agent's interpretations
  and the human's conclusions are recorded separately until the human
  accepts a conclusion.
- When durable structure is created, the index updates in the same
  pass. An index that lies is worse than no index.
- After context compaction, re-enter through this contract and the
  master index before resuming deep work.

## Conventions

<!-- Add an entry when something is worked out worth keeping: a
settled convention, a tool quirk, a workflow that worked, a mistake
not to repeat. Date each entry. Short and accurate beats long and
stale. Example shape:

- Browser runs (YYYY-MM-DD): tell the human before every live
  browser run: what the run would do, why the run needs the browser,
  and the do-it-yourself alternative. Run only on approval.
-->
