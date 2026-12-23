# Topics, logs, people, and groups

*Layer 3, build. Suggested order only: enter at your question, stop when the question is answered.*

Substance lives in topic files. History lives in daily logs.
Relationships live in people and groups files. Each kind of record has
one home, one shape, and one local contract that states the save
rules for that home.

## Topic folders

A topic is a durable thread of work or interest: a project, a research
line, a recurring concern. Each topic gets one folder,
`memory/topics/<slug>/`, with a lowercase hyphenated slug. The folder
name is the topic's canonical reference.

Each topic folder holds `TOPIC.md`. TOPIC.md is itself a router, not
a container. TOPIC.md holds what the topic is, where the topic's
material lives, the topic's current state in brief, open threads, and
one-line settled decisions. When a section of TOPIC.md outgrows a
screen, the section splits into a companion file in the same folder,
and TOPIC.md links to the companion file. History never restates in
TOPIC.md; TOPIC.md links to daily log dates instead.

Topic rules that keep topics clean:

- A topic holds topic-local state only. Identity, whole-workspace
  preferences, and cross-topic commitments live in their owning
  topics, never duplicated into other topic folders.
- Creating a topic is proposed first and built on approval. The
  proposal names the slug and a one-line scope. A topic seeded with
  more than what the topic is, where material lives, and current
  state is a topic seeded with speculation.
- Every TOPIC.md names its owning workspace folders, and every
  project folder's index names its owning topic. Bidirectional
  pointers mean either end finds the other end.
- `memory/topics/INDEX.md` lists every topic and companion file.
  Creating a topic or a companion adds the index line in the same
  pass.

## Daily logs

Daily logs are `memory/YYYY-MM-DD.md`, one file per day. Daily logs
are raw material, not authority. The daily log records what happened:
decisions made, outcomes verified, state changes, and provenance. The
daily log is cheap to write because the daily log does not need to be
final. Durable facts promote from the daily log to the owning topic
file, and the topic file becomes the authority. When a topic file and
a daily log disagree, the topic file wins, because promotion is the
act of deciding what is true.

## People and groups

Relationships get one file per person under `memory/people/` and one
file per group under `memory/groups/`, each folder with an INDEX.md
ordered by closeness. A person file holds the facts and the nature of
the relationship, consolidated in one place. The agent reads the
person file before acting or writing about that person. The
consolidated file prevents the common failure where the agent knows
three facts about a person from three chats and contradicts two of
them.

## What gets preserved, and what gets ignored

The memory local contract, `memory/CONTEXT.md`, owns these lists. The
lists below are the starting point that worked in practice.

Preserved:

- Durable facts: identity, preferences, relationships, commitments.
- Decisions the human made, with the reasoning, not only the outcome.
- Problems solved that took real work, so the problems are not solved
  twice.
- Verified outcomes: what was actually checked, and how the check ran.
- Provenance for each fact: a message, a file, a link. The agent's
  interpretation and the human's acceptance are recorded separately.

Ignored:

- Blow-by-blow process: tool calls, drafts, dead ends.
- Detail recoverable from the work itself.
- Anything already canonical elsewhere. Link, never restate.
- Secrets, credentials, and verification codes. Never persisted in
  any form.
- Transient state: what the agent was about to do.

## Write authority

Write authority states what the agent may write without asking. A
workable starting grant:

- At the end of substantive work, the agent may write today's daily
  log and the owning file of a changed fact.
- MEMORY.md changes only when an always-on essential or a pointer
  changes.
- New subfolders and new local contracts are proposed first and built
  on approval.
- Corrections happen in place. When a fact changes, the old entry is
  updated; two competing versions never stand side by side.

## Save and restore

Two modes cover the memory lifecycle. Save mode runs at the end of
substantive work: walk the session through the preserved and ignored
lists, promote durable facts to owning files, correct in place, and
persist no secrets. Restore mode runs at session start and after
compaction: read the contract, the master index, and the router, then
open only the compartments the task needs.

Four questions make save and restore portable across tools:

1. What durable state matters? The preserved list answers.
2. Where does the workspace keep the state? The index answers.
3. What must another session recover? Open commitments, current
   state, and next steps answer.
4. What must not be copied into a second authority? The ignored list
   answers.

A thin skill can expose save and restore as commands. The skill owns
no procedure; the memory contract owns the procedure, and the skill
points at the contract. See
[skills-and-runners.md](skills-and-runners.md).
