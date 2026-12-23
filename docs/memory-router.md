# The memory router: MEMORY.md

*Layer 3, build. Suggested order only: enter at your question, stop when the question is answered.*

MEMORY.md is a thin router. The router carries always-on essentials
and pointers. Substance lives in exactly one owning file per topic,
and the router points at the owning files. The router is not a
summary of memory. The router is the table of contents for memory,
plus the small set of facts the agent needs in every session.

## Why the router must stay thin

MEMORY.md is loaded into every session, whether the session needs the
memory or not. Every line in MEMORY.md therefore costs context on
every task. A thick MEMORY.md also fails in a second way: thick files
attract more thickness. When the memory file already contains project
state, the next project update naturally lands in the same file, and
the file grows until the agent spends its context reading history
instead of doing work.

The thin router breaks that cycle with a save rule:

> A new durable fact goes to its owning topic file, not to MEMORY.md.
> MEMORY.md changes only when an always-on essential changes or a
> pointer changes.

The save rule is the whole mechanism. Without the save rule, the
router re-thickens within weeks, because writing to the file that is
already open is always easier than opening the owning file.

## What counts as always-on

Always-on essentials are facts and rules that change behavior in
nearly every session:

- Who the human is, in two or three lines, with a pointer to the full
  profile topic.
- Rules that apply to every task, stated in short form, with pointers
  to the full rules. A screening rule, a writing rule, or an approval
  rule belongs here in one or two lines; the full rule with edge cases
  belongs in the owning topic.
- Standing commitments about cadence: reports, watches, and anything
  the agent must not restart, duplicate, or forget.
- The instruction to verify live state before acting on open threads,
  with a pointer to the topic that lists the open threads.

The test for always-on is behavioral: if removing the line would
change nothing in most sessions, the line belongs in a topic file, and
the router keeps only the pointer.

## The routing table

Below the essentials, the router carries a routing table: one line per
topic file, with the topic's scope and the trigger for opening the
topic. "Open before acting in its area" is the standard trigger, and
specific triggers beat general triggers. A topic that holds unsent
drafts says "open before reviving any draft," because that is the
moment the topic matters.

The routing table duplicates nothing. The routing table names files
and scopes, and the substance stays in the named files. When a topic
is created, renamed, or retired, the routing table changes in the
same pass.

## Migrating a thick memory file to a router

Most adopters start with a thick file, because the thick file is how
everyone starts. The migration that worked in practice:

1. Read the whole thick file and sort every block by owner: profile,
   project topics, open commitments, rules.
2. Move each block verbatim into its owning topic file, under a dated
   heading that records the move. Verbatim matters: rewriting during
   migration loses nuance and hides mistakes.
3. Verify preservation mechanically. Count the original blocks, then
   confirm every block exists in its new home. Zero missing is the
   only acceptable result.
4. Write the router last: essentials distilled from the moved blocks,
   plus the routing table.
5. Update every contract that described the old thick shape in the
   same pass. A save rule elsewhere that still says "promote facts
   into MEMORY.md" will quietly re-thicken the router.
