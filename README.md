# Agent Chartroom

Agent Chartroom (`agent-chartroom`) is how I run a personal AI agent
workspace over a long period. The workspace holds the agent's rules,
records, and the work we do together. Without a structure, the
workspace collapses into one giant memory file, facts get duplicated,
and instructions get buried where nobody finds them again.

The name comes from a chartroom, the room where the charts, the
index, the contract, and the records live. The agent reads the
contract first, checks the index next, follows the index to the file
that owns the topic, and only then starts the work. This repository
documents how to build that room.

I should be plain about what this repository is. Agent Chartroom
describes a practice, not a proven system. I am John Madrid, and I use
this process daily with my own agent. The process grew because my
workspace kept failing in the same ways: the memory file got thicker
every month, the same fact ended up in three places that disagreed,
and indexes described folders that no longer existed. Every rule here
exists because one of those failures happened first. Copy the parts
that answer a failure you actually have. Leave the rest until your
own work shows you need the rest.

## No Muse account yet? Start here

Registration requires a USA location. Outside the USA, install
UrbanVPN or any working VPN, set the location to USA, and keep
the VPN on throughout registration.

1. Go to https://muse.ai/join and follow the prompts. The
   email address for sign-up and the age verification are two
   different steps. For sign-up, do not use an email address
   associated with a Facebook or Instagram account; use a
   different email address. Age verification comes after
   sign-up, and age verification asks you to connect a Facebook
   or Instagram profile, or a USA credit card if available, so
   Meta can confirm your age.
2. With a working Muse agent, go to Settings, then General, and
   enter a referral code for a free lifetime allowance of
   1 billion tokens. The code belongs to the person who shared
   this repository with you, not to the repository. Ask that
   person for the code.
3. Point your agent to this repository,
   https://github.com/partikularwaters/agent-chartroom.git, and
   follow the adoption order below.

Star and watch the repository for updates.

## The problem this process solves

A personal agent accumulates state as you work together: facts about
you, decisions you made together, project status, preferences, and
commitments still open. The agent needs to read that state at the
start of a session, because the context window does not survive
between sessions, and context compaction summarizes detail away.
Detail that only lived in the conversation is detail the agent loses.

The failure follows a pattern. Everything goes into one memory file,
and the memory file grows until it crowds out the task itself. Facts
get copied into project folders, and the copies drift apart. Indexes
keep pointing at folders renamed months ago. Eventually the agent
contradicts its own records, you stop trusting the records, and then
you stop maintaining them. The structure rots from there.

The process prevents that failure by separating five things that are
usually mixed together:

1. **How to act** lives in one global contract. The contract holds
   rules, and the contract does not hold facts.
2. **Where things are** lives in one master index. The index holds
   pointers, and the index does not hold content.
3. **What is always true** lives in a thin memory router. The router
   holds essentials that apply to every task, plus pointers to the
   files that hold substance.
4. **Substance** lives in exactly one owning file per topic. Indexes
   point at the substance, and indexes never copy the substance.
5. **History** lives in daily logs. Daily logs record what happened,
   and daily logs do not describe current state.

The separations exist for a practical reason: one kind of change
should touch one file. A new rule changes the contract and nothing
else. A new folder changes the index. A new fact changes the topic
file that owns the fact. A change that touches only one file is easy
to check, and it cannot quietly break a copy somewhere else.

## Defaults versus the contract

Some agent tools include standing files by default. `USER.md` holds
who the human is, `SOUL.md` holds the agent's persona and approach,
`IDENTITY.md` holds the agent's name and vibe, and `MEMORY.md` holds
records. Those defaults answer who the human is and what is true.
They do not answer how the agent should act, and operating rules put
inside a persona file or a records file get buried as that file grows.

`AGENTS.md` is not a default, so you create the contract yourself.
Copy the template in this repository to `~/AGENTS.md`, or point your
agent at this repository and let the agent propose the file for your
approval. Once `~/AGENTS.md` exists at the home root, the runtime
injects the contract into every session alongside the defaults.
Injection gives the contract presence, but presence alone does not give
authority. Authority comes from convention: the contract states that
the contract wins on how to act, and you enforce that statement
consistently. `CONTEXT.md`, the master index, is also an added layer,
not a default. The contract names the index, and after context
compaction, re-entry means reading the contract first and the index
second.

Keep the contract always-on and injected. Never route the contract
behind a pointer inside `MEMORY.md`, because a routed contract binds
only when the agent chooses to follow the pointer, and a thickening
memory file buries pointers. The direction runs the other way: the
contract names the index and the memory router, and `MEMORY.md`
routes facts only.

The gain is separation. Identity files say who, the contract says
how, and memory says what is true through pointers to owning files.
Each file stays thin because each file holds one kind of thing. The
cost is real: you maintain one more file, a fresh agent does not
create the contract for you, and contract and persona can contradict
each other, so a winner must be named before the contradiction
happens. The contract is that winner, on how to act only. The contract
does not win on who the human is or on what is true.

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
kept stable so every session, skill, and index points at the same
files. Keep the names. Change the contents to fit your work.

## The five disciplines

Folders alone do not hold a workspace together. The disciplines below
do, because they govern what you and the agent do when the structure
changes.

1. **The index points, and the index never duplicates.** Substance
   lives in exactly one place. Indexes carry pointers and one-line
   descriptions, and nothing else, because anything else becomes a
   second copy that can drift.
2. **One canonical source per fact.** When two records disagree, the
   newer owner-accepted record wins. Flag the conflict where a reader
   will see it. Do not resolve the conflict silently, because silent
   resolution hides which record changed and why.
3. **Discussion never implies acceptance.** The agent's interpretations
   and your conclusions stay recorded separately until you accept a
   conclusion. A draft is not a decision, and treating a draft as a
   decision is how unapproved plans become standing instructions.
4. **Structure and index change in the same pass.** When you create a
   folder, add the folder's line to the index in the same edit. An
   index that lies is worse than no index: with no index, the agent
   knows to look; with a lying index, the agent trusts the index and
   stops looking.
5. **Re-enter through the contract and the index.** After context
   compaction or a long break, the agent reads the global contract
   first, the master index second, and then only the areas the task
   needs. Loading everything to be safe wastes context and buries the
   parts that matter.

## How to adopt this process

### Faster path: let your agent adopt it

Point your agent at this repository and let the agent run the adoption
with you. The agent reads the documents and the templates, then
interviews you only where your context is missing, because the agent
should not ask questions your existing files already answer. From the
interview, the agent proposes a structure fitted to your work and
stops for your approval before writing anything. After you approve,
the agent scaffolds the structure from the templates, migrates
existing substance into its owning files, verifies that every pointer
resolves, and reports what changed.

The copy-paste instruction, the six interview areas, and the rules
that keep the interview bounded are in
[docs/agent-interview.md](docs/agent-interview.md).

### Manual path: adopt it yourself

Use the manual path when you would rather build the structure by hand,
or when no agent is available to run the interview.

Start small. The full structure is where the process ends up after
months of use, not where you start on day one.

First, find your kind of work in
[docs/use-cases.md](docs/use-cases.md). Teachers and academics,
office workers, creatives, business owners, and developers each start
from different topics, rules, gates, and companion installs, so read
the section that matches your work before you copy any template.

Then adopt in this order:

1. Copy `templates/AGENTS.md` to your workspace root. Write your own
   operating rules into the template. Keep the template short, because
   a long contract is a contract nobody rereads.
2. Copy `templates/CONTEXT.md` to your workspace root. List what
   actually exists today. Give each item one line. Do not list folders
   you plan to create later, because the index must describe the
   workspace as the workspace is now.
3. Copy `templates/MEMORY.md` to your workspace root. Put only
   always-on essentials in the router: who you are, rules that apply
   to every task, and pointers to owning files.
4. Create `memory/` with the local contract from
   `templates/memory/CONTEXT.md`, and start daily logs the same day.
   Daily logs are raw material, cheap to write, and history belongs
   there.
5. Create a topic folder only when a thread of work recurs. A topic
   earns a folder from observed work, not from a plan, because planned
   topics often never recur and empty folders teach the agent to
   ignore folders.
6. Add people and groups folders when relationships start mattering
   to the agent's work. Add the folders then, and not before.

The full adoption checklist is in
[docs/adoption-checklist.md](docs/adoption-checklist.md). The checklist
records the order that worked in practice, week by week.

## Companion projects, installed pinned

Companion projects carry this process in working form. Installing
them in the agent workspace is a strong recommendation, because the
companions do work the documents alone cannot do.

[Galleon](https://github.com/partikularwaters/Galleon) provides the
structure skill, the scaffold skill, the audit skill, and the catalog
skill. [Mailbox Runners](https://github.com/partikularwaters/mailbox-runners)
provides fixed-verb execution on machines where the agent has no
shell. [deep-dive-research](https://github.com/partikularwaters/deep-dive-research)
provides evidence-graded research.

The research skill is a default recommendation for every use case in
[docs/use-cases.md](docs/use-cases.md), because every kind of work
researches questions where claims must trace to sources. The skill
bounds the question before searching, inventories the sources before
reading them, and grades every claim A to D with an exact locator, so
a reader can check the claim against the source.

Install each companion at a pinned version, and record the pin in the
global contract or the master index so the pin stays findable. Upgrade
only on approval, never automatically, because an automatic upgrade
changes the process without a decision. The deep-dive-research pin
recorded 2026-12-22 is commit
`911a8ef78937c6eed8d21cd29b461478e6d89d1c`. The agent checks the
companion repositories weekly and proposes upgrades with a diff
summary. The agent never upgrades a companion on its own.

Teachers and academics get one specialist addition:
[Academic Research Skills (ARS)](https://github.com/Imbad0202/academic-research-skills),
pinned at version 3.24.1, for research-to-publication work with
integrity gates. ARS is link-only here, never bundled, because ARS
carries a CC BY-NC 4.0 license for noncommercial use only. Check the
license yourself before any commercial use. ARS is not a default for
the other use cases, because those use cases do not publish papers.

Developers get one more default: fetching the ASE catalog through
the Galleon catalog, pinned and gated the same way as the companions.
For everyone else, the ASE catalog is not a default and stays
fetchable on request. The agent does not push the catalog at people
whose work does not need it.

Pins, the weekly check, and a scheduled job example are in
[docs/skills-and-runners.md](docs/skills-and-runners.md).

## Documents in this repository

The documents group into suggested layers, a hierarchy for finding
answers and never a fixed reading order. Enter at the layer that
matches your question, and stop when the question is answered. Each
document names its layer at the top.

**Layer 0, get an agent.** Human steps, taken before any agent exists.

- [docs/macos-setup.md](docs/macos-setup.md): How do I install
  the Muse Mac app and pair my Mac for local file access?
- [docs/windows-setup.md](docs/windows-setup.md): How do I install
  the Muse Windows app when my region hides the app?

**Layer 1, decide.** Is this process for me, and which shape fits my
work?

- [docs/use-cases.md](docs/use-cases.md): How does the process fit
  teachers and academics, office workers, creatives, business
  owners, and developers?

**Layer 2, adopt.** How adoption runs, and who decides during
adoption.

- [docs/agent-interview.md](docs/agent-interview.md): How does my
  agent adopt this process with me at the gates?
- [docs/adoption-checklist.md](docs/adoption-checklist.md): How do
  I adopt by hand, week one onward?
- [docs/gates.md](docs/gates.md): Where does work stop for my
  decision?

**Layer 3, build.** The four structural documents.

- [docs/global-contract.md](docs/global-contract.md): What belongs
  in AGENTS.md, and what never belongs there?
- [docs/master-index.md](docs/master-index.md): How does the index
  stay honest?
- [docs/memory-router.md](docs/memory-router.md): Why does
  MEMORY.md stay thin, and where does substance go?
- [docs/topics-and-logs.md](docs/topics-and-logs.md): Where do
  topics, logs, people, and groups live?

**Layer 4, operate.** Daily practice, after the structure stands.

- [docs/skills-and-runners.md](docs/skills-and-runners.md): How do
  skills and mailbox runners extend the workspace?
- [docs/cleanup-and-sorting.md](docs/cleanup-and-sorting.md): How
  do folders and files stay sorted without losing records?
- [docs/optional-copy-standards.md](docs/optional-copy-standards.md):
  How does drafted prose stay clean?

**Layer 5, reference.** Examples. Reference documents are never
required reading.

- [docs/authors-practice.md](docs/authors-practice.md): How does
  the author's own workspace name these pieces?

## Templates

Blank starting points live in `templates/`. Each template carries
comments explaining what belongs in the file. Delete the comments as
you fill the template in, because leftover comments become
instructions nobody intended.

## What this process does not do

This process does not make an agent remember; a folder structure
cannot do that. What the process does is make memory auditable. You
can open the files, read what the agent believes, and correct the
record in one place, where the correction is the only copy and cannot
drift against a duplicate.

The process also does not replace judgment. You still decide what is
true, what is accepted, and what happens next. The structure makes
those decisions durable and findable later, when you or the agent need
to know why a decision was made.

## License

MIT. See [LICENSE](LICENSE).
