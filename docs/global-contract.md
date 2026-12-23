# The global contract: AGENTS.md

*Layer 3, build. Suggested order only: enter at your question, stop when the question is answered.*

AGENTS.md is the operating authority for the workspace. The global
contract holds how the agent acts. The global contract never holds
facts about the human's life or projects. When instructions conflict,
the global contract wins, and every other file knows the global
contract wins because the global contract says so at the top.

## Why the contract is separate from memory

Rules and facts change for different reasons and at different speeds.
A rule changes when the human decides to work differently. A fact
changes when the world changes. When rules and facts share one file,
every fact edit risks a rule, and every rule edit buries a fact. The
agent also reads the contract differently from memory: the contract
constrains behavior, while memory informs behavior. Keeping the two
apart lets the agent load the contract always and load memory
selectively.

## Defaults, bootstrap, and authority

Standing files such as `USER.md`, `SOUL.md`, `IDENTITY.md`, and
`MEMORY.md` may come as tool defaults. The defaults answer who the
human is, who the agent is, and what is true. The defaults do not
answer how to act. `AGENTS.md` is an added layer: bootstrap the
contract by creating `~/AGENTS.md` from the template, or by pointing
the agent at this repository. Once the contract exists at the home
root, the runtime injects the contract into every session. Presence
comes from the runtime; authority comes from convention, stated in
the contract and enforced consistently. `CONTEXT.md`, the master
index, is likewise added, named by the contract, and read on re-entry
after compaction.

Never route the contract behind a pointer in `MEMORY.md`. A routed
contract binds only when the agent follows the pointer, and memory
thickens until pointers bury. The contract names the index and the
memory router; `MEMORY.md` routes facts only. Who, how, and what is
true stay in separate files, each thin, at the cost of one more file
to maintain and one bootstrap step no fresh agent performs for you.

## What belongs in the contract

- **Canonical files.** A short list naming the files that outrank other
  files: the contract itself, the master index, the memory router,
  and the identity files. One line each, with the role of each file.
- **Disciplines.** The small set of rules that keep the structure
  honest. The five disciplines in the README belong here, restated in
  your own words, because the contract is the copy the agent obeys.
- **Conventions.** Settled decisions about how work happens: where a
  kind of file lives, how names are formed, which tool does which job,
  what needs approval before it runs. Each convention carries the date
  the convention was decided, and each convention stays short. Short
  and accurate beats long and stale.

## What never belongs in the contract

- Facts about people, projects, money, or dates. Facts belong in
  memory, in the owning topic file.
- Current state. The contract describes how work happens in general,
  never what is happening this week.
- Long procedures. A procedure with steps belongs in a skill or a
  runbook, and the contract points at the procedure. See
  [skills-and-runners.md](skills-and-runners.md).
- Anything the agent cannot act on. A rule the agent cannot follow or
  check is decoration, and decoration in the contract teaches the
  agent that the contract is optional.

## How conventions get added

A convention is earned by observed work. The pattern that works:

1. Something goes wrong, or something works unusually well.
2. The human and the agent name the lesson in one or two sentences.
3. The lesson enters the contract with its date and, when the lesson
   cost something, a short note about what the lesson cost. The cost
   note stops a future reader from deleting the rule as clutter.
4. When a convention stops being true, the convention is edited or
   removed in the same pass that discovers the change. A stale
   convention is worse than no convention, because the agent obeys
   stale conventions confidently.

Resist writing conventions for work you have not done yet. Structure
is earned by observed work. A contract written in advance describes
the workspace you imagined, and the agent will follow the imagined
workspace instead of the real one.

## Size discipline

The contract is loaded constantly, so the contract pays rent on every
session. Keep the contract as short as the rules allow. When a section
grows past a screen, the section probably contains a procedure, and
the procedure should move to a skill with a pointer left behind.
