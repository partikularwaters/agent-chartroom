# MEMORY.md: Router

Thin router only. Substance lives in exactly one owning file; this
file carries always-on essentials and pointers. Open the pointed file
before acting in its area. Contracts: `AGENTS.md` (how to act),
`CONTEXT.md` (master index), `memory/CONTEXT.md` (save rules),
`memory/topics/CONTEXT.md` (topic rules).

## Always-on essentials

<!-- Facts and rules that change behavior in nearly every session.
Two or three lines on who the human is, with a pointer to the full
profile. Rules that apply to every task, in short form, with pointers
to the full rules. Standing cadence commitments. The test: if
removing the line changes nothing in most sessions, the line belongs
in a topic file. -->

- [Name], called [preferred name]. [Timezone]. Profile, principles,
  and preferences in full: profile topic.
- [Rule that applies to every task, short form.] Full rule:
  [owning topic].
- Open threads: verify live state before acting; unsent drafts stay
  unsent until the human approves. Current list: commitments topic.

## Routing table

<!-- One line per topic file: scope, plus the trigger for opening
the topic. Specific triggers beat general triggers. -->

- `memory/topics/profile/TOPIC.md`: who the human is, principles,
  preferences in full.
- `memory/topics/commitments/TOPIC.md`: dated open threads; open
  before reviving any draft.
- `memory/people/INDEX.md`, `memory/groups/INDEX.md`: relationships.
- `memory/YYYY-MM-DD.md`: daily logs, raw material, not authority.
- `memory/topics/INDEX.md`: every topic and companion file.

## Save rule

A new durable fact goes to its owning topic file, not here. This
router changes only when an always-on essential or a pointer changes.
