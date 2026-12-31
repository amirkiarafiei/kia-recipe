# The setup of a train

The setup is what the human approves before anything is built. Write it on one screen. A human must
be able to read it in two minutes and say yes or no.

## How to cut the packages

A package is the work of one pull request.

- **Start from the milestones.** A small milestone is one package. A large milestone is cut along its
  own parts (its groups of deliverables), one package for each part.
- **A reviewer must be able to read it in one go.** When you would not want to review it yourself
  without a break, it is too big.
- **A failed package must be cheap to repeat.** When a wrong start would cost a day, cut it smaller.
- **Join what touches the same files.** Two small milestones in the same code are one package. Two
  pull requests that edit the same files after each other are slower than one.
- **Keep the order of the dependencies.** A package never starts before the packages it needs are
  merged.

## How to choose between solo, one lane and several lanes

Answer these questions for the train. Write the answers into the setup.

| Question | Solo | One lane | Several lanes |
|---|---|---|---|
| Is every decision the work needs already written in kiacontext? | Not needed | Yes | Yes |
| Could you write the brief without "and also remember that …" lines? | Not needed | Yes | Yes |
| Is the package long enough that passing it to another agent saves more than it costs? | No, or not sure | Yes | Yes, each lane |
| Do the parts touch different folders, with no shared file? | Not needed | Not needed | Yes, and each lane has a list of the folders it owns |
| Are the interfaces between the parts written and merged first? | Not needed | Not needed | Yes |
| Can each part be finished and tested without the others? | Not needed | Not needed | Yes |

One "no" in a column means: take the column to its left. When you are not sure, take solo. A wrong
"solo" costs some of your context. A wrong "several lanes" costs days of work that does not fit
together.

**For several lanes, three things come before the lanes start:**

1. **The contract package.** The planner writes the interfaces that the lanes share (types, routes,
   table definitions, file formats) and merges them first.
2. **The ownership list.** Each lane gets the folders that it alone may change. A file outside the
   list is not edited; the executor asks the planner.
3. **The merge order.** Which lane merges first when both are ready, and that the other then merges
   the new main branch into its own branch before its pull request is checked.

## How to choose the executor's model

- **Strong model, medium effort**: the work needs design decisions inside the package, has hard
  logic (concurrency, security, data migration), or many parts must fit together.
- **Middle model, high effort**: the work is routine and mature: a known pattern, a clear
  specification, the kind of code that exists a thousand times.
- When you are not sure which one, the package is probably not specified well enough to delegate.
  Build it solo, or specify it first.

## The template

```markdown
## Train T<n>: <short name>

**Milestones:** M.. to M.. (`kia-context/logs/PROGRESS.md`)   **Recipe version:** 0.1.0
**Proposed on:** <date>   **Approved by the human on:** <date, or "waiting">

### Packages, in order

| # | Package | From | Setup | Executor (one for each lane) | Lenses | Depends on |
|---|---|---|---|---|---|---|
| P1 | <name> | M5, lane 1 | solo | planner | acceptance, verifier, architecture | — |
| P2 | <name> | M5, lane 2 | one lane | strong model, medium | acceptance, verifier, bug-hunter, security | P1 |

### Why this setup
<Two to five lines. For each package that is not solo: why the handoff is safe. For lanes at the same
time: the folders each lane owns, the contract package, the merge order.>

### Reviews
<The usual count of reviewers for a pull request, the cap on rounds (default 3), when a bigger
reviewer is used, and who starts the reviewers: nested or switchboard (references/reviewers.md).>

### Principal
<When it looks: after the first merged package, then every <k> packages; with several lanes, at each
opened pull request.>

### Keeping the loop alive
<The schedule (tool and interval) and the wake-up prompt from references/loop.md. How it is stopped,
how you start it again, and when it expires. Or: "no schedule; the human starts each session".>

### Limits and stops
<Time, money and package limits, and how each is measured. The limit for a silent executor. Anything
in addition to the stops of the recipe.>

### Facts the loop reads
- Check command: <the one command that runs the project's checks>
- Folder of the installed skill: <path>
- Hosting: <GitHub with `gh` | another host | no remote: the reviews are in a file on the branch, and
  the merge is a local merge after the planner's check>
- How a subagent gets its model and its effort in this tool: <the fields or flags>

### What I need from you before the start
| # | What | Needed for | State |
|---|---|---|---|
| 1 | Permission to push branches, open pull requests and merge them in this repository | Every package | Open |
| 2 | If the repository asks for an approving review from a second account before a merge: who gives it | Every merge | Open |
| 3 | … | … | … |

### What I will not do without asking
<The actions that stay with the human in this train: deploys, deletions, new paid services, …>
```

## After the yes

Copy the setup into `kia-context/logs/TRAINS.md` and set the date of approval. From then on that
file is the record. A change of lanes, models, limits or permissions is shown to the human as a
change of the setup and gets its own yes.
