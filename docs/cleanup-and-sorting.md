# Cleanup and sorting: folders and files

*Layer 4, operate. Suggested order only: enter at your question, stop when the question is answered.*

Workspaces rot at the edges first. Downloads land in the root.
Screenshots pile up beside finished work. Two folders hold two copies
of the same record, and the copies drift. An index describes folders
that were renamed months ago. Cleanup is the discipline that keeps
the structure honest after adoption, and cleanup runs on rules, not
on mood.

## Inventory before anything moves

Cleanup starts with an inventory, and the inventory is evidence for
review. The agent lists what exists: folders, files, sizes, dates,
and duplicates found. The agent proposes a destination for each item
and a reason for each destination. The human approves the proposal,
amends the proposal, or declines the proposal.

The inventory is never approval. A list of what exists does not
authorize moving, renaming, archiving, or deleting anything on the
list. Approval covers exactly the moves named in the approved
proposal. A wider cleanup needs a wider approval.

## One canonical home per thing

Every file has exactly one canonical home: the folder whose topic owns
the file. Copies elsewhere become pointers. A pointer is a line in an
index naming the canonical home, or a shortcut the operating system
resolves to the canonical home. A copy is a second file with the same
content, and a copy is a future disagreement.

When two copies already exist and the copies disagree, do not merge
the copies silently. Name both copies, show the difference, and let
the human pick the canonical copy. The losing copy gets archived or
deleted at the gate, with the decision recorded in the daily log.

The master index points and never duplicates. The index carries
pointers and one-line descriptions. Substance lives in the owning
folder. An index that copies substance becomes one more copy to keep
current, and the index copy goes stale first.

## The inbox: one door for loose material

Loose material needs one door, not twelve. Keep one inbox folder at a
known location. Downloads, screenshots, exports, attachments, and
scratch output land in the inbox or in a dated scratch folder, never
in the root and never inside a topic folder by accident.

The inbox is triage, not storage. Sorting the inbox means each item
gets one of four outcomes: filed to its canonical home, archived,
deleted at the gate, or left in the inbox with a date and a reason.
An inbox that only grows is a root folder with a nicer name.

Scratch folders carry retirement labels. A scratch folder created for
one job gets the job name and the closing date when the job ends.
Closed scratch either gets archived whole or deleted at the gate.
Unlabeled scratch is how workspaces fill with folders nobody dares to
touch.

## Naming that sorts itself

Names carry the sorting information, so sorting does not depend on
memory:

- Dates first when order matters: `2026-12-20-topic-name`, so a plain
  alphabetical sort is also a chronological sort.
- The owning topic or client in the name when the file may travel
  outside its folder, so the file still names its home after the file
  moves.
- Version words that mean one thing: draft, final, delivered. A file
  named final that gets edited again gets a new name or a new date,
  never a quiet overwrite of the delivered version.
- No spaces-versus-underscores war. Pick one convention per workspace,
  write the convention in the contract, and apply the convention to
  new files. Renaming old files wholesale is a gated migration, not a
  cleanup side effect.

## Archive versus delete

Archiving and deleting are different decisions, and the difference
matters.

Archive when the material is finished, superseded, or closed, but the
material still answers a future question: what was delivered, what
was decided, what the old version said. Archived material moves to an
archive folder with its index line updated in the same pass, so the
archive stays findable. An archive nobody can search is a delete with
extra steps.

Delete only at a gate, with the exact items named. Before any
deletion, verify the surviving copy first: the canonical home, the
backup, or the pushed repository. Committed is not pushed, and
pushed is not backed up. Name the evidence honestly: a sampled check
is a sampled check, and a full comparison is a full comparison. The
agent states which check ran before the human approves the deletion.

Deletion approval is item-scoped. Approving the deletion of one set
does not approve the deletion of the next set the agent finds while
deleting the first set. New findings go into a new proposal.

## Sorting rules that hold

- **Sort by owner, not by type.** A contract, a screenshot, and a
  note about the same project live with the project. Folders named
  documents, images, and miscellaneous sort by type and scatter every
  project across three places.
- **Promote folders from evidence.** A folder earns subfolders when
  the folder's contents stop fitting on one screen or one index line
  stops describing the contents honestly. Structure follows observed
  work.
- **Empty folders are claims.** An empty folder claims work will
  happen there. Keep the claim only when the work is real and dated;
  otherwise remove the folder at the gate and remove the index line
  in the same pass.
- **Loose files at the root get imported in the same pass.** When
  cleanup notices a stray file at the root, the stray file gets filed,
  archived, or proposed for deletion in that pass. Noticing without
  acting teaches the root to collect strays.

## The periodic sweep

Cleanup runs on a cadence, because rot accumulates on a cadence.
Weekly suits most workspaces: sort the inbox, check the root for
strays, and confirm new folders got index lines. Monthly suits the
deeper pass: duplicates, archive candidates, scratch folders past
their retirement dates, and index lines pointing at folders that no
longer exist.

The sweep is read-only until the proposal gate. The agent inventories,
proposes moves with destinations and reasons, and stops. The human
approves. Then the agent moves exactly the approved items.

A scheduled job makes the cadence durable. Generic shape, adapted to
whatever scheduler the workspace has:

```
Schedule: weekly, one fixed weekday, human's timezone
Task: Inventory the inbox and the workspace root. List strays,
duplicates, and scratch folders past their retirement dates.
Propose a destination and a reason for each item. Move nothing.
Delete nothing. If the inbox is empty and the root is clean, stay
silent.
```

## Verify after every move

Moves break pointers. After an approved cleanup pass, the agent
verifies before reporting:

1. Every index line touched by the pass points at a folder or file
   that exists at the new location.
2. Every moved file exists at the destination, with the expected size
   or count, and no copy remains at the source unless the proposal
   said a copy remains.
3. The master index, the workspace index, and the topic index agree
   with the filesystem after the pass, in the same pass, not in a
   later pass.
4. The daily log records what moved, what was archived, what was
   deleted, and what was left alone, so the next session can audit
   the pass from the record.

The report names counts and destinations. The report never asks the
human to eyeball a long file list to prove the pass worked; the
verification checks prove the pass worked, and the report summarizes
the checks.
