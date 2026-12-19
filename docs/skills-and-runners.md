# Skills as thin entry points, and mailbox runners

Two mechanisms extend the workspace without bloating the contract:
skills for procedures, and mailbox runners for execution on a machine
the agent cannot run commands on.

## Skills are entry points, never heavy lifters

A skill is a named, invocable procedure: "save memory," "restore this
topic," "run the checks." The skill file itself stays thin. The skill
file states when to use the skill, which contract governs the skill,
and what the skill must never do. The procedure itself lives in the
owning contract, beside the data the procedure touches.

The memory skill is the clearest example. The skill exposes save and
restore commands. The skill owns no procedure. The memory local
contract owns the preserved list, the ignored list, and the write
authority, and the skill points at the contract. When the procedure
changes, the contract changes once, and every entry point stays
correct.

Rules that keep skills thin:

- A skill never restates its contract's procedure. If the skill file
  starts duplicating the contract, trim the skill file.
- New modes are proposed to the human, added to the contract on
  approval, and then referenced by the skill. Never the reverse.
- Ambiguity in the contract is a question for the human, not an
  invitation for the skill to invent procedure.
- Folder and file structure determines the contract and the routing.
  The skill is only the door; the rooms are the contracts and the
  topic files.

## Mailbox runners: execution where commands run

A common setup splits the agent from the work. The agent runs in a
cloud workspace and can read and write files on the human's computer,
but the agent cannot execute commands there. Tests, builds, and git
operations then depend on the human running commands by hand and
pasting output back, which makes the human the transport layer.

A mailbox runner closes that loop without giving the agent a shell. A
small script inside each repository watches a mailbox folder. The
agent writes numbered job files naming fixed verbs. The script runs
the verb and writes a result file back. The agent reads the result
before issuing the next job.

Design rules that make mailbox runners safe enough to trust:

- **Fixed verbs only.** A job names a verb and validated arguments. A
  job can never carry a command line. Commands run as argument lists,
  never through a shell.
- **Fail closed.** An unknown verb, a malformed job, invalid
  arguments, or a timeout halts the runner and logs the reason. The
  agent never improvises around a halt; the agent reports the halt.
- **A failed command is a normal result.** Red tests and rejected
  commits are outcomes, not halts. The loop continues.
- **Paths stay inside the repository.** Every path in a job's
  arguments must resolve inside the repository the runner serves.
- **One job at a time.** Jobs are numbered, written to a temporary
  name, renamed into place, and answered with a result file. The
  agent reads each result before writing the next job. Never batch
  blind.
- **Execution lives where commands run.** Each repository carries its
  own runner, committed with the repository, with verbs pinned to
  that repository's stack. A central engine cannot know every stack,
  and a central engine becomes a single point of compromise.
- **The human starts the runner.** Starting is the human's hand step,
  and starting is also the consent step. Mutating verbs carry a
  confirmation argument that must match the verb.
- **Evidence over self-report.** The runner's result file is evidence.
  The agent's claim that work passed is not evidence. Verification
  reads results, diffs, and status files, never summaries alone.

A working implementation, with the watchdog, conductor, and worker
architecture that grew from daily use, is public:
[mailbox-runners](https://github.com/partikularwaters/mailbox-runners).
This document describes the pattern; that repository carries the code,
so the pattern and the code each have one home.

## Strong recommendation: install Galleon and Mailbox Runners, pinned

Two companion projects carry much of this process in working form, and
installing both is a strong recommendation, not a requirement:

- **[Galleon](https://github.com/partikularwaters/Galleon)** supplies
  the structure, scaffold, audit, and catalog skills that shape a
  project and check the shape against the approved plan.
- **[Mailbox Runners](https://github.com/partikularwaters/mailbox-runners)**
  supplies the fixed-verb execution layer described above.

Install both inside the agent workspace (the virtual machine or
equivalent environment where the agent runs), so the skills and the
runner code live beside the contracts that govern them. Install at a
pinned version. A pin is a recorded, exact reference: a release tag
when one exists, otherwise a full commit hash with the date the pin
was taken. As of 2026-12-18, neither repository publishes tags or
releases, so the honest pins are commits:

| Project | Pin recorded 2026-12-18 | Version stated |
|---|---|---|
| Galleon | commit `faea40c2ae558b45c8567084788570532fb1c630` | unversioned early-development edition |
| Mailbox Runners | commit `492d9807e7c3f9e552dd03676be8217e765d6a82` | 0.1.0, stated in the repository README |

Record each pin where the workspace records standing facts: one line
in the global contract or the master index, naming the project, the
pin, and the date. The pin line is the single source for which
version the workspace runs, so a later session never has to guess
whether the installed copy is current, stale, or half-upgraded.

## The ASE catalog: a default for developers

The ASE catalog is the curated skill catalog the Galleon catalog
points agents at: human-curated entries an agent consults before
inventing procedure. For developers, fetching the ASE catalog is a
default recommendation, in the same pass that installs Galleon and
Mailbox Runners. Clone or fetch the catalog through the Galleon
catalog, install the catalog inside the agent workspace beside the
companion projects, and record the catalog pin beside the Galleon
and Mailbox Runners pins: one line naming the catalog, the pin, and
the date.

Catalog updates follow the companion rule. The installed catalog
stays at the recorded pin. The weekly improvement check covers the
catalog alongside Galleon and Mailbox Runners. When the catalog
moves, the agent proposes the new pin with a diff summary and stops
for approval. The agent never refreshes the catalog silently, because
a silently refreshed catalog changes which procedures the agent
reaches for, and procedure changes belong behind a gate.

For non-developers, the ASE catalog is not a default and the agent
does not push the catalog. Teachers, office workers, creatives, and
business owners start with the contract, the index, and the router.
The catalog stays fetchable: when a non-developer asks for the
catalog, the agent fetches the catalog through the Galleon catalog,
records the pin, and applies the same gated update rule from that
point on. Asked-for is the trigger; the agent never installs the
catalog on speculation. See [use-cases.md](use-cases.md) for how the
installs fit each kind of work.

Upgrades are deliberate, never automatic. An agent that silently
tracks a moving main branch changes its own procedure without a
gate, and procedure changes are exactly what the approval gates
exist to catch. The installed copy stays at the recorded pin until
the human approves a new pin.

## Weekly improvement check

Both projects improve in the open, so the agent can watch for
improvements on a weekly cadence. Weekly is a recommendation, not a
rule: the cadence exists so improvements surface while the diff is
still small enough to review in one sitting.

Once a week, the agent checks each repository for movement since the
recorded pin: new releases or tags first, then the changelog, then
commits on the default branch. The check is read-only. The agent
fetches and reads; the agent installs nothing.

When movement exists, the agent proposes the upgrade and stops. The
proposal names the current pin, the proposed pin, and a diff summary
in plain words: what changed, what the change means for this
workspace, and anything that touches gates, write authority, or
installed files. The human approves, amends, or declines. Only after
approval does the agent update the installed copy, run the relevant
checks, and rewrite the pin line with the new pin and date. A week
with no movement needs no report; silence is the correct output.

A scheduled job makes the cadence durable. Generic shape, adapted to
whatever scheduler the workspace has:

```
Schedule: weekly, one fixed weekday, human's timezone
Task: For Galleon, Mailbox Runners, and the ASE catalog when the
catalog is installed, compare the upstream repository against the
pin recorded in the global contract. Read releases, changelog, and
commits since the pin. If nothing moved, stay silent. If something
moved, propose the upgrade with a diff summary and stop for
approval. Install nothing.
```

The scheduled check proposes; the human still decides. The weekly
job holds no authority the interview did not grant, and an upgrade
proposal is a discussion until the human accepts the proposal.

## When to build a runner, and when not to

Build a runner when the same repository needs repeated execution:
tests during debugging, status checks before commits, verification of
another agent's work. Do not build a runner for a one-off command;
the human running one command by hand is cheaper than a runner. A
repository earns its runner when work in the repository starts, not
before.
