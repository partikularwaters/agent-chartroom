# Master Index (CONTEXT.md)

The index of this workspace. Start here at the beginning of any task,
and re-read after context compaction to re-orient. This index points
at areas; this index never contains the areas. One line
each: follow a pointer only when the task needs depth.

## Standing files

- `AGENTS.md`: global contract, the operating authority (how to act).
- `USER.md`: who the human is.
- `MEMORY.md`: thin router: always-on essentials plus pointers into
  `memory/`; substance lives in owning topic files.

## Memory

- `memory/`: daily logs, people, groups, topics. Local contract:
  `memory/CONTEXT.md` (read the local contract before writing any
  memory).
- `memory/topics/`: per-topic memory, one folder per topic. Index:
  `memory/topics/INDEX.md`; contract: `memory/topics/CONTEXT.md`.
- `memory/people/` and `memory/groups/`: relationships, each folder
  with its own INDEX.md.

## Workspace

- `workspace/`: active work and deliverables. Local index:
  `workspace/CONTEXT.md`.
- `workspace/goals/`: durable goals, one folder each.
- `workspace/projects/`: project working copies; each project index
  points back to the owning memory topic.

## Runtime-owned (read when needed; never reorganize)

<!-- List folders your agent tool owns: runtime state, caches,
session data. Naming the folders here stops the agent reorganizing
folders the agent does not own. -->

## Re-entry

After compaction: read the global contract, then this index, then
open only the areas the task needs.
