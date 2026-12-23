# Adoption checklist

*Layer 2, adopt. Suggested order only: enter at your question, stop when the question is answered.*

The order below is the order that worked in practice. Each step earns
the next step. Skipping ahead builds structure for work you have not
observed yet, and unobserved structure rots first. Before week one,
find your kind of work in [use-cases.md](use-cases.md); the use case
names your starting topics, rules, gates, and companion installs.

## Two ways in: by hand, or agent-led

Adopt by hand with the checklist below, or point your agent at this
repository and let the agent run the adoption. The agent-led path:
the agent reads the documents and templates, reads your existing
workspace first, interviews you only where context is missing
(identity, recurring work areas, always-on rules, gates, existing
files to migrate, naming preferences), proposes the structure, and
stops for your approval before writing. After approval, the agent
scaffolds from the templates, migrates substance to owning files,
updates indexes in the same pass, verifies every pointer resolves,
and reports. The copy-paste instruction and the bounded-interview
rules are in [agent-interview.md](agent-interview.md). The checklist
below remains the order of work either way; the agent-led path
compresses week one into one approved pass.

## Week one: contract, index, router

- [ ] Copy `templates/AGENTS.md` to the workspace root. Write the
      canonical files list and the five disciplines in your own
      words. Add no conventions yet; conventions are earned.
- [ ] Copy `templates/CONTEXT.md` to the workspace root. List what
      exists today, one line each, canonical versus scratch marked.
- [ ] Copy `templates/MEMORY.md` to the workspace root. Essentials
      and pointers only. If the router passes one screen, substance
      is hiding in the router; move the substance out.
- [ ] Tell the agent the re-entry rule: contract first, index second,
      areas only as needed. Put the rule in the contract.

## When memory starts accumulating

- [ ] Create `memory/` with `templates/memory/CONTEXT.md` as the
      local contract. Start daily logs the same day.
- [ ] Promote the first durable fact from a daily log to an owning
      file, and feel the difference between raw material and
      authority.
- [ ] When a thread of work recurs for the third time, propose a
      topic folder: slug, one-line scope, approval, then create from
      `templates/memory/topics/example-topic/TOPIC.md`. Add the topic
      to the topics index and the router table in the same pass.
- [ ] When the agent first needs relationship context, create
      `memory/people/` and `memory/groups/` from the templates, one
      file per person or group, indexes ordered by closeness.

## When the workspace grows

- [ ] Give `workspace/` its own CONTEXT.md when top-level folders
      pass what you can hold in your head. One line per folder,
      scratch folders dated when work closes.
- [ ] Add bidirectional pointers: topic files name workspace folders,
      project indexes name owning topics.
- [ ] Turn save and restore into a thin skill when you catch yourself
      typing the same memory instructions repeatedly. The skill
      points at the memory contract and owns no procedure.
- [ ] Build a mailbox runner for a repository when execution there
      recurs and the agent cannot run commands there. Fixed verbs,
      fail closed, one job at a time. See
      [skills-and-runners.md](skills-and-runners.md).

## Ongoing disciplines

- [ ] Sort the inbox and sweep the root on a weekly cadence:
      inventory, propose destinations, stop for approval, move
      exactly the approved items, verify pointers after the pass.
      See [cleanup-and-sorting.md](cleanup-and-sorting.md).
- [ ] Every new folder gets its index line in the same pass.
- [ ] Every convention enters the contract with a date and the lesson
      that earned the convention.
- [ ] Every durable fact lands in exactly one owning file. Copies
      become pointers.
- [ ] Every approval stays item-scoped. Drafts stay drafts until the
      human accepts.
- [ ] When MEMORY.md thickens, run the router migration in
      [memory-router.md](memory-router.md) before the router crowds
      out the work.

## Signs the process is working

- The agent finds records by following pointers instead of searching
  and guessing.
- Correcting a fact means editing one file, and the correction holds
  everywhere.
- The index and the filesystem agree, because the same-pass rule
  keeps the index and the filesystem in agreement.
- You can open any file and read what the agent believes, then fix
  the belief at the source.
