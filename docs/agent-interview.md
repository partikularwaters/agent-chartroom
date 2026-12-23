# Agent-led adoption: point your agent at this repository

*Layer 2, adopt. Suggested order only: enter at your question, stop when the question is answered.*

You do not have to adopt this process by hand. You can point your
agent at this repository and let the agent run the adoption, with you
deciding at the gates. The agent reads the documents and the
templates, interviews you only where your context is missing,
proposes a structure fitted to your work, and scaffolds the
structure after you approve the proposal.

The interview exists for one reason. The templates are blank on
purpose, and the blanks are personal: who you are, what work recurs,
which rules apply to every task, and which decisions stay yours. An
agent that guesses those blanks builds structure for an imaginary
user. An agent that asks, briefly and with defaults offered, builds
structure for you.

## The instruction to give your agent

Copy this instruction, adjust the workspace path, and send the
instruction to your agent:

> Read this repository: the README first, then the documents in
> `docs/`, then the templates in `templates/`. Then set up this
> process in my workspace.
>
> First, read what already exists in my workspace, and skip every
> question my existing files already answer. Interview me only where
> context is missing. Keep the interview bounded: one question at a
> time, a default offered with each question, and no question whose
> answer changes nothing.
>
> Then propose the structure: the files you will create, the topics
> you suggest, and where existing substance will move. Include the
> companion projects, Galleon and Mailbox Runners, in the proposal:
> the exact pin you will install for each, where each pin gets
> recorded, and the weekly improvement check you propose to run. If
> my work is development, include the ASE catalog fetched through
> the Galleon catalog as a default, pinned the same way. If my work
> is not development, do not propose the ASE catalog; fetch the
> catalog only if I ask for the catalog.
> Stop and wait for my approval before writing anything.
>
> After I approve, scaffold from the templates, migrate existing
> substance into its owning files, update every index in the same
> pass, and verify that every pointer resolves. Report what you
> created, what you moved, and what you left alone.

## What the interview covers

Seven areas, and only the areas your existing files leave blank:

1. **Use case.** What kind of work fills the workspace: teaching or
   academic work, office work, creative work, running a business, or
   development. The use case names the starting topics, the likely
   always-on rules, the gates that matter most, and which companion
   installs fit, including whether the ASE catalog is a default
   (developers) or fetchable only on request (everyone else). The
   starting shapes are in [use-cases.md](use-cases.md). Mixed work
   picks the closest section and corrects the section from observed
   work.
2. **Identity.** Your name, what the agent calls you, your timezone,
   and the few facts the agent needs in every session. These answers
   fill USER.md and the always-on essentials in MEMORY.md.
3. **Work areas.** The threads of work that recur. Recurring threads
   become candidate topics. One-off work stays in daily logs until
   the work recurs and earns a topic folder.
4. **Always-on rules.** Rules that apply to every task, stated
   exactly: writing rules, screening rules, reporting rules. Rules
   that apply to one area belong in that area's topic file, not in
   the router.
5. **Gates and approvals.** Which decisions stay yours: sending,
   publishing, committing, deleting, spending. The agent records
   each gate in the global contract, so the gate survives context
   compaction. See [gates.md](gates.md).
6. **Existing files to migrate.** What already exists: a thick
   memory file, scattered notes, project folders. The agent
   inventories the existing files before proposing, and the
   inventory is evidence for your review, never approval to move or
   delete.
7. **Naming preferences.** Plain names from the templates, or your
   own names for the pieces. Names are yours to choose; the
   separations are the process. The author's own naming, as one
   worked example, is in [authors-practice.md](authors-practice.md).

## How the interview stays bounded

- **Files answer first.** The agent reads your workspace before
  asking anything. A question your files already answer is a wasted
  question, and wasted questions teach you to stop answering.
- **One question at a time, default offered.** Each question carries
  a proposed default, so "yes" is always a complete answer. You
  correct the default only where the default is wrong.
- **Skip what changes nothing.** If an answer would not change a
  file, a rule, or a gate, the agent does not ask the question.
- **Stop when the proposal can be written.** The interview ends
  when the agent can propose the full structure. Remaining unknowns
  become defaults in the proposal, flagged for your correction at
  the approval gate.

## The approval gate

The agent proposes before the agent writes. The proposal names every
file to create, every topic suggested, and every existing file whose
substance will move, with the destination named. The proposal also
names the companion project installs: Galleon and Mailbox Runners,
each at an exact recorded pin, plus the weekly improvement check
the agent proposes to run against both repositories. For developers,
the proposal also names the ASE catalog fetched through the Galleon
catalog, pinned and covered by the same weekly check. For
non-developers, the proposal omits the ASE catalog; the catalog is
fetched only when the human asks for the catalog. Installing
either project, recording a pin, and scheduling the weekly check
all sit inside this approval; none of the three happens on the
agent's own initiative. You approve, amend, or decline. Approval
covers exactly the proposal you approved; a wider migration needs a
wider approval.

This gate is the same discipline the rest of the process runs on:
discussion never implies acceptance, and the human decides. See
[gates.md](gates.md).

## After approval: scaffold, migrate, verify, report

1. **Scaffold from the templates.** The agent copies the templates
   and fills the templates from the interview answers. Template
   comments get deleted as sections fill in.
2. **Migrate substance to owning files.** Existing facts move to
   exactly one owning file each. The old locations become pointers
   or get retired, as the proposal said. When a thick MEMORY.md is
   the starting point, the migration follows
   [memory-router.md](memory-router.md).
3. **Update indexes in the same pass.** Every new folder gets its
   index line in the same edit that creates the folder.
4. **Verify pointers resolve.** The agent checks every pointer in
   the master index, the router, and the topic index against the
   filesystem, and checks that no migrated fact was lost: every
   substance block from the old files appears in exactly one new
   home.
5. **Report.** What was created, what moved where, what was left
   alone and why, and which defaults from the interview you may
   want to revisit. The report is evidence, and the evidence is
   yours to check.

## What the agent must not do

- Write files before the approval gate.
- Invent your context where the interview left a blank. A blank
  stays blank, or carries a flagged default.
- Move or delete existing files beyond the approved proposal.
- Install Galleon, Mailbox Runners, or the ASE catalog at an
  unrecorded version, or upgrade any of the three without a proposal
  and approval. Pins are recorded; upgrades are deliberate. See
  [skills-and-runners.md](skills-and-runners.md).
- Push the ASE catalog on a non-developer. The catalog is a default
  for developers and fetchable on request for everyone else.
- Copy facts into indexes to make the indexes feel complete.
  Indexes point; owning files hold substance.
- Treat the interview as acceptance of anything beyond the
  structure. Your answers establish context; your approvals decide
  actions.
