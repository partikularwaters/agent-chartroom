# Agent Chartroom

Agent Chartroom (`agent-chartroom`) is a documented process for running a long-lived personal AI agent workspace
without the workspace collapsing into one giant memory file, duplicated
facts, and instructions nobody can find again.

The name is the figure for the whole process. A chartroom is the room
where the charts, the index, the contract, and the records live, kept
in one known place and kept current. The agent orients in the
chartroom before acting anywhere else: read the contract, check the
index, follow the router to the owning file, then work. This
repository documents how to build that room.

This repository describes a practice, not a proven system. The author,
John Madrid, uses this process daily with a personal agent. The process
grew from observed failures: memory files that got thicker every month,
the same fact recorded in three places with three values, and indexes
that described folders which no longer existed. Each rule in this
repository answers one of those failures. Copy the parts that answer a
failure you actually have. Leave the rest until your own work earns it.

## The problem this process solves

A personal agent accumulates state. The agent accumulates facts about
you, decisions you made together, project state, preferences, and open
commitments. That state has to live somewhere the agent can read at the
start of a session, because the agent's context window does not survive
between sessions, and context compaction summarizes away detail.

The failure mode is predictable. Everything goes into one memory file.
The memory file grows until it crowds out the actual task. Facts get
copied into project folders, and the copies drift apart. Indexes point
at folders that were renamed months ago. The agent starts contradicting
its own records, and the human stops trusting the records, so the human
stops maintaining the records, and the whole structure rots.

This process prevents that failure with five separations:

1. **How to act** lives in one global contract, separate from facts.
2. **Where things are** lives in one master index, separate from content.
3. **What is always true** lives in a thin memory router, separate from
   substance.
4. **Substance** lives in exactly one owning file per topic, separate
   from every index that points at the substance.
5. **History** lives in daily logs, separate from current state.

Each separation exists so that one kind of change touches one file. A
new rule changes the contract. A new folder changes the index. A new
fact changes its owning topic file. Nothing else moves.

## Defaults versus the contract

Some agent tools include standing files by default: `USER.md` for who the
human is, `SOUL.md` for the agent's persona and approach,
`IDENTITY.md` for the agent's name and vibe, and `MEMORY.md` for
records. The defaults answer who, and what is true. The defaults do
not answer how to act, and putting operating rules in a persona file
or a records file buries the rules as those files grow.

`AGENTS.md` is not a default. Bootstrap the contract by creating
`~/AGENTS.md` from the template in this repository, or by pointing
your agent at this repository and letting the agent propose the file.
Once `~/AGENTS.md` exists at the home root, the runtime injects the
contract into every session alongside the defaults. The runtime gives
the contract presence; the authority is convention, stated in the
contract itself and enforced consistently: on how to act, the contract
wins. `CONTEXT.md`, the master index, is likewise an added layer, not
a default. The contract names the index, and re-entry after compaction
reads the contract, then the index.

The contract must stay always-on and injected, never routed behind a
pointer in `MEMORY.md`. A routed contract binds only if the agent
chooses to follow the pointer, and a thickening memory file buries
pointers. The direction runs the other way: the contract names the
index and the memory router, and `MEMORY.md` routes facts only.

The gain is separation: who in the identity files, how in the
contract, what is true in memory through pointers, each file thin
because each file holds one kind of thing. The cost is one more file
to maintain, a bootstrap step a fresh agent does not do for you, and
a stated winner when contract and persona ever contradict. The
contract is that winner, on how to act only.

## The structure at a glance

```
~/
  AGENTS.md          Global contract: how the agent acts. Wins conflicts.
  CONTEXT.md         Master index: where everything is. Points, never duplicates.
  MEMORY.md          Thin router: always-on essentials plus pointers.
  USER.md            Who the human is.
  memory/
    CONTEXT.md       Local contract: memory save rules.
    YYYY-MM-DD.md    Daily logs. Raw material, not authority.
    topics/
      CONTEXT.md     Local contract: topic rules.
      INDEX.md       Every topic and companion file, one line each.
      <topic>/
        TOPIC.md     One topic: state, open threads, pointers.
    people/          One file per person, plus INDEX.md.
    groups/          One file per group, plus INDEX.md.
  workspace/
    CONTEXT.md       Workspace index, one line per top-level folder.
    goals/           One folder per durable goal.
    projects/        Project working copies.
```

The names AGENTS.md, CONTEXT.md, and MEMORY.md are plain conventions,
kept stable so every session, skill, and index can point at the same
files. Keep the names. Change the contents to fit your work.

## The five disciplines

These disciplines hold the structure together. The structure without the
disciplines is just folders.

1. **The index points, never duplicates.** Substance lives in exactly
   one place. Indexes carry pointers and one-line descriptions, and
   indexes carry nothing else.
2. **One canonical source per fact.** If two records disagree, the newer
   owner-accepted record wins, and the conflict gets flagged rather
   than silently resolved.
3. **Discussion never implies acceptance.** The agent's interpretations
   and the human's conclusions are recorded separately until the human
   accepts a conclusion. A draft is not a decision.
4. **Structure and index change in the same pass.** When you create a
   folder, you add the folder's index line in the same edit. An index
   that lies is worse than no index, because the agent trusts the index.
5. **Re-enter through the contract and the index.** After context
   compaction or a long break, the agent reads the global contract
   first, then the master index, then only the areas the task
   needs. The agent never loads everything to be safe.

## How to adopt this process

Start small. The full structure is the end state, not the starting
point. First find your kind of work in
[docs/use-cases.md](docs/use-cases.md): teachers and academics,
office workers, creatives, business owners, and developers each
start from different topics, rules, gates, and companion installs.
Then adopt in this order:

1. Copy `templates/AGENTS.md` to your workspace root. Write your own
   operating rules into the template. Keep the template short.
2. Copy `templates/CONTEXT.md` to your workspace root. List what
   actually exists today, one line per item.
3. Copy `templates/MEMORY.md` to your workspace root. Put only
   always-on essentials in the router: who you are, rules that apply to
   every task, and pointers.
4. Create `memory/` with the local contract from
   `templates/memory/CONTEXT.md`. Start daily logs. Daily logs are raw
   material, and raw material is cheap to write.
5. Create a topic folder only when a thread of work recurs. A topic
   earns its folder from observed work, not from a plan.
6. Add people and groups folders when relationships start mattering to
   the agent's work, and not before.

The full adoption checklist, with the order that worked in practice, is
in [docs/adoption-checklist.md](docs/adoption-checklist.md).

## Faster path: let your agent adopt it

You can also point your agent at this repository and let the agent
run the adoption. The agent reads the documents and the templates,
interviews you only where your context is missing, proposes a
structure fitted to your work, and stops for your approval before
writing anything. After approval, the agent scaffolds from the
templates, migrates existing substance into its owning files,
verifies that every pointer resolves, and reports what changed.

The copy-paste instruction for your agent, the six interview areas,
and the rules that keep the interview bounded are in
[docs/agent-interview.md](docs/agent-interview.md).

## Companion projects, installed pinned

Companion projects carry this process in working form, and
installing the companions in the agent workspace is a strong
recommendation: [Galleon](https://github.com/partikularwaters/Galleon)
for the structure, scaffold, audit, and catalog skills,
[Mailbox Runners](https://github.com/partikularwaters/mailbox-runners)
for fixed-verb execution, and
[deep-dive-research](https://github.com/partikularwaters/deep-dive-research)
for evidence-graded research. The research skill is a default
recommendation for every use case in
[docs/use-cases.md](docs/use-cases.md): teachers and academics,
office workers, creatives, business owners, and developers all
research questions where claims must trace to sources, and the
skill bounds the question, inventories the sources, and grades
every claim A to D with exact locators. Install each companion at
a pinned version, record the pin in the global contract or the
master index, and upgrade only on approval. The deep-dive-research
pin recorded 2026-12-22 is commit
`911a8ef78937c6eed8d21cd29b461478e6d89d1c`. The agent checks the
companion repositories weekly for improvements and proposes
upgrades with a diff summary; the agent never upgrades on its own.
For teachers and academics only, one specialist addition earns a
link: [Academic Research Skills (ARS)](https://github.com/Imbad0202/academic-research-skills),
pinned at version 3.24.1, for research-to-publication work with
integrity gates. ARS is link-only in this process, never bundled,
and ARS carries a CC BY-NC 4.0 license, so ARS is for
noncommercial use only; check the license before any commercial
use. ARS is not a default for the other use cases. For developers,
fetching the ASE catalog through the Galleon catalog is also a
default recommendation, pinned
and gated the same way. For everyone else, the ASE catalog is not a
default and stays fetchable on request; the agent does not push the
catalog. Pins, the weekly check, and a scheduled job example are in
[docs/skills-and-runners.md](docs/skills-and-runners.md).

## Documents in this repository

- [docs/use-cases.md](docs/use-cases.md): the same process fitted to
  teachers and academics, office workers, creatives, business
  owners, and developers: topics, rules, gates, companion installs,
  and the first week for each.
- [docs/cleanup-and-sorting.md](docs/cleanup-and-sorting.md):
  inventory before anything moves, one canonical home, the inbox,
  archive versus delete, naming, the periodic sweep, and pointer
  verification after every move.
- [docs/global-contract.md](docs/global-contract.md): what belongs in
  AGENTS.md, what never belongs there, and how conventions get added.
- [docs/master-index.md](docs/master-index.md): how the index stays
  honest, and how local indexes chain from the master index.
- [docs/memory-router.md](docs/memory-router.md): why MEMORY.md stays
  thin, what counts as always-on, and where substance goes instead.
- [docs/topics-and-logs.md](docs/topics-and-logs.md): topic folders,
  daily logs, people and groups, and the save and restore rules.
- [docs/skills-and-runners.md](docs/skills-and-runners.md): skills as
  thin entry points, and mailbox runners for work on a machine the
  agent cannot execute commands on.
- [docs/gates.md](docs/gates.md): the human decides at every gate, and
  how proposals, approvals, and records stay separate.
- [docs/optional-copy-standards.md](docs/optional-copy-standards.md):
  an optional module for people who draft prose with the agent.
- [docs/adoption-checklist.md](docs/adoption-checklist.md): the
  adoption order that worked in practice, week one onward.
- [docs/agent-interview.md](docs/agent-interview.md): point your
  agent at this repository; the agent interviews you where context
  is missing, proposes, stops for approval, then scaffolds.
- [docs/authors-practice.md](docs/authors-practice.md): how the author's
  own workspace names these pieces, as a worked example, plus the
  public repositories the same practice produces: Mailbox Runners,
  Galleon, and the Adaptive Scope Mapping Protocol.
- [docs/windows-setup.md](docs/windows-setup.md): installing the
  Muse Windows app when the Microsoft Store hides the app in your
  region: UrbanVPN, a temporary Settings region change, install,
  sign in, pair, then revert both changes.

## Templates

Blank, copy-paste starting points live in `templates/`. Each template
carries comments that explain what belongs in the file. Delete the
comments as you fill the template in.

## What this process does not do

This process does not make an agent remember. The process makes memory
auditable: you can open the files, read what the agent believes, correct
the record in one place, and trust that the correction is the only copy.
The process also does not replace judgment. The human still decides
what is true, what is accepted, and what happens next. The structure
only makes those decisions durable and findable.

## License

MIT. See [LICENSE](LICENSE).
