# Workspace Index (workspace/CONTEXT.md)

Router for everything under `workspace/`. Points, never duplicates:
each zone keeps substance in its own files. The master index points
here. When a new top-level folder appears, add the folder's line here
in the same pass; a folder with no line is uncharted.

## Canonical work

- `goals/`: durable goals, one folder each with GOAL.md; user-facing
  documents in the goal's `files/`, agent bookkeeping in
  `hidden_files/`.
- `projects/`: project working copies. Each project index points
  back to the owning memory topic.

## Scratch

<!-- Scratch folders are named as scratch and dated when work
closes, so the agent never treats scratch as canonical. -->

- `example-scratch/`: what the scratch holds. Closed YYYY-MM-DD;
  canonical state lives in [owning location].

## Runtime-owned (read when needed; never reorganize)

<!-- Folders the agent tool owns. Naming the folders here prevents
reorganization of runtime state. -->
