# The master index: CONTEXT.md

*Layer 3, build. Suggested order only: enter at your question, stop when the question is answered.*

CONTEXT.md at the workspace root is the master index. The master index
is the entry point to everything stored in the workspace. The master
index points at areas, and the master index never contains the
areas. In chartroom terms, the master index is the chart on the
wall: it shows where everything is, and it is not the territory. One line per item: a path, and a short description of
what the path holds and when to open the path.

## Why an index instead of search

Search finds text. An index carries judgment. The index line says not
only that a folder exists, but what the folder is for, whether the
folder is canonical or scratch, and which contract governs the folder.
That judgment is exactly what an agent needs before loading anything,
because loading everything is how context windows fill with the wrong
material. The agent reads the index, classifies the task, and opens
only the areas the task needs.

## Rules for index lines

- **One line per item.** If an item needs a paragraph, the paragraph
  belongs in the item's own local index, and the master index line
  points at the local index.
- **Say what the item is for.** "memory/topics/" is a path. "Per-topic
  memory, one folder per topic; open the topic file before acting in
  that area" is guidance.
- **Mark canonical versus scratch.** The agent treats canonical files
  and scratch files differently, so the index says which is which.
  Scratch folders carry a closed date when the work ends.
- **Name the local contract.** When an area has its own rules,
  the index line names the area's CONTEXT.md, so the agent
  reads the local rules before writing there.

## Local indexes chain from the master index

Large areas carry their own CONTEXT.md. The memory area
has one. The topics folder has one. The workspace folder has one. Each
local index follows the same rules as the master index, at local
scale: pointers, one line each, canonical versus scratch marked.

The chain matters because the master index stays short. The master
index points at the workspace index; the workspace index points at
project folders; each project folder points back at the memory topic
that owns the project's state. Bidirectional pointers mean either end
is enough to find the other end.

## The same-pass rule

When durable structure is created, the index updates in the same pass.
A new top-level folder earns its index line in the edit that creates
the folder. A renamed folder updates its line in the edit that renames
the folder. A deleted folder loses its line in the edit that deletes
the folder.

The same-pass rule exists because deferred index updates do not
happen. The agent finishes the task, the session ends, and the index
quietly starts lying. A lying index is worse than no index: the agent
trusts the index, follows a dead pointer, and either wastes the
session or invents a replacement location.

## Re-entry after compaction

Context compaction summarizes the conversation and drops detail. The
index is the recovery path. After compaction, or at the start of a
session after a long break, the agent reads the global contract, then
the master index, then opens only the areas the task needs.
The index makes recovery a reading task instead of a memory task,
which matters because the agent's memory of the conversation is
exactly what compaction removed.
