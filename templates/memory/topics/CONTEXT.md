# Topic-scoped memory (memory/topics/CONTEXT.md)

Local contract for per-topic memory. A topic is a durable thread of
work or interest that deserves its own continuity without dragging
the whole workspace along.

## Folder per topic

- One folder per topic: `memory/topics/<slug>/`, lowercase and
  hyphenated. The folder name is the topic's canonical reference.
- Each topic folder holds `TOPIC.md`: what the topic is, current
  state, open threads. History stays in daily logs; link, never
  restate.

## What a topic folder holds, and does not hold

- Holds: topic-local state, open questions, decisions made within
  the topic, pointers to material.
- Does not hold: identity, whole-workspace preferences, cross-topic
  commitments. Those live in their owning topics, pointed to by the
  `MEMORY.md` router.

## Creating a topic

Propose the slug and a one-line scope to the human first; create on
approval. Seed `TOPIC.md` with what the topic is, where material
lives, and current state. Nothing more until observed work earns
more.

## Growing without bloat

`TOPIC.md` is a router, not a container. When a section outgrows a
screen, split the section into a companion file in the same folder
and link the companion file from `TOPIC.md`. Link, never duplicate.
Substance lives in exactly one file.

## Bidirectional pointers

- Every `TOPIC.md` names its owning workspace folders under
  `## Material`.
- Every project index names its owning memory topic at the top.

## Index

`memory/topics/INDEX.md` lists every topic and companion file.
Creating a topic or a companion adds the index line in the same pass.
