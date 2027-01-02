# The setup of a train

The setup is what the human approves before anything is built. Write it on one screen. A human must
be able to read it in two minutes and say yes or no.

## Milestones and pull requests

The unit is the milestone. There is nothing smaller in this recipe.

- **A milestone is built as a whole.** One branch, one pull request, one review, one report in
  `PROGRESS.md`. Then the next milestone starts. A milestone is never split into parts.
- **One milestone, one pull request** is the normal case. Two milestones share a pull request only
  when both are small and cannot be tested apart. A whole lane never goes into one pull request. The
  setup says what is planned. An executor may propose to join two whole milestones; the planner
  decides.
- **Check the size before the train leaves.** A milestone is more than a single issue. And it is
  small enough that the team of reviewers can review its pull request properly. A milestone that
  looks so large that it would need more than one pull request is badly sized. Do not cut it in the
  setup. Tell the human, and plan it again in `PROGRESS.md`; the train starts after that.
- **Keep the order of the dependencies.** A milestone never starts before the milestones it needs
  are merged, or are built before it in the same pull request.

## How to choose the strategy: solo, one lane or several lanes

Answer these questions for the train. Write the answers into the setup.

| Question | Solo | One lane | Several lanes |
|---|---|---|---|
| Is every decision the work needs already written in Kia Context? | Not needed | Yes | Yes |
| Could you write the brief without "and also remember that …" lines? | Not needed | Yes | Yes |
| Is the milestone long enough that passing it to another agent saves more than it costs? | No, or not sure | Yes | Yes, each lane |
| Do the lanes touch different folders, with no shared file? | Not needed | Not needed | Yes, and each lane has a list of the folders it owns |
| Is everything that the lanes share already merged? | Not needed | Not needed | Yes |
| Can each lane be finished and tested without the others? | Not needed | Not needed | Yes |

If you cannot give the answer that a column needs, take the column to its left. When you are not
sure, take solo. A wrong "solo" costs some of your context. A wrong "several lanes" costs days of
work that does not fit together.

**For several lanes, three things come before the lanes start:**

1. **What the lanes share is already merged.** The types, routes, table definitions and file formats
   that more than one lane uses come from a milestone that is merged. If they do not exist yet, the
   lanes are not independent: run those milestones one after the other.
2. **The ownership list.** Each lane gets the folders that it alone may change. A file outside the
   list is not edited; the executor asks the planner.
3. **The merge order.** Which lane merges first when both are ready, and that the other then merges
   the new main branch into its own branch before its pull request is checked.

## How to choose the executor's model

- **Strong model, medium effort**: the work needs design decisions inside the milestone, has hard
  logic (concurrency, security, data migration), or many parts must fit together.
- **Middle model, high effort**: the work is routine and mature: a known pattern, a clear
  specification, the kind of code that exists a thousand times.
- When you are not sure which one, the milestone is probably not specified well enough to delegate.
  Build it solo, or specify it first.

## The setup adapts to the project

The recipe gives principles and starting values. The setup says how this train works, in this
project, with this developer. Two projects can have different setups, also when the same developer
runs both: one has slow tests and needs a rule for them, the other does not.

So the setup learns while the train runs:

1. **Somebody suggests a change of the way of working:** the observer, the planner or the human. It
   names what happened in this project, and what it cost.
2. **The planner decides a small one** (when a check runs, how often the observer looks, the usual
   count of reviewers). **The human decides a bigger one:** lanes, models, limits, permissions, money.
3. **The planner writes it into the setup,** under "How we work here", in a comment on the index
   issue. Every later session reads it there.
4. **The next look of the observer checks it.** A rule that did not help goes out again. Keep the list
   short: it is better to change a rule than to add one.

**The next train in the same project starts from the last setup,** with the rules that helped. A new
project starts from the values of the recipe.

**What never adapts:** the human approves the setup and decides what belongs to a human; a milestone is
built as a whole; no merge without a review and the planner's check; the observer changes nothing;
the stops; and no check, test or criterion is made weaker to go faster. These changes stay in the
project. They are never written into the skill.

## The template

```markdown
## Train T<n>: <short name>

**Milestones:** M.. to M.. (`kia-context/logs/PROGRESS.md`)   **Recipe version:** 0.3.0
**Mode:** <single-developer | multi-developer>
**Proposed on:** <date>   **Approved by the human on:** <date, or "waiting">

### Milestones, in order

| Milestone | Lane | Strategy | Executor (one for each lane) | Reviewers (a first idea) | Depends on |
|---|---|---|---|---|---|
| M5 <name> | — | solo | planner | product manager, system architect, test engineer | — |
| M6 <name> | A | one lane | strong model, medium | systematic debugger, bug hunter, security engineer | M5 |

The reviewers in the table are a first idea. The planner chooses them for each pull request, from
what the milestone touches and risks (references/reviewers.md).

Each milestone has its own pull request. <Or: M7 and M8 share one pull request, because both are
small and cannot be tested apart.>

### Why this strategy
<Two to five lines. For each milestone that is not solo: why the handoff is safe. For lanes at the
same time: the folders each lane owns, what they share and where it is merged, the merge order.>

### Reviews
<The usual count of reviewers for a pull request, the round after which the executor reports back
(default 3), when a bigger reviewer is used, and who starts the reviewers: nested or switchboard
(references/reviewers.md).>

### Observer
<When it looks: after each merged milestone, and once inside a long one; with several lanes, also at
each opened pull request. Where the transcripts of the agents can be read, or that they cannot.>

### Keeping the loop alive
<The schedule (tool and interval) and the wake-up prompt from references/loop.md. How it is stopped,
how you start it again, and when it expires. Or: "no schedule; the human starts each session".>

### How we work here
<What this project does differently from the recipe's values, and why. Taken over from the last
train, and added while the train runs. Empty in the first train.>

| Rule | Why: what happened here | Since | Did it help? |
|---|---|---|---|
| <for example: the slow checks also run before the pull request is opened> | <faults came too late in M6> | <date> | <yes, no, not known yet> |

### Limits and stops
<Time and money limits, and how each is measured. The limit for a silent executor. Anything in
addition to the stops of the recipe.>

### Facts the loop reads
- Check command: <the one command that runs the project's fast checks>
- Slow checks: <the command for end-to-end tests and other slow checks. They run twice for each pull
  request: before the first review round, and on the final commit>
- Index issue: <#number, after the yes | with no GitHub: the local file that holds the same body>
- The planner's own notes (the sessions that it started): <a local file that is not committed>
- Folder of the installed skill: <path>
- Hosting: <GitHub with `gh` | another host | no remote: the reviews are in a file on the branch, and
  the merge is a local merge after the planner's check>
- How a subagent gets its model and its effort in this tool: <the fields or flags>
- An agent of another vendor, if the human asked for one: <for which role, the tool, its model, and
  the command or skill that starts it>

### What I need from you before the start
| # | What | Needed for | State |
|---|---|---|---|
| 1 | Permission to push branches, open pull requests and merge them in this repository | Every milestone | Open |
| 2 | If the repository asks for an approving review from a second account before a merge: who gives it | Every merge | Open |
| 3 | … | … | … |

### What I will not do without asking
<The actions that stay with the human in this train: deploys, deletions, new paid services, …>
```

## After the yes

Set the date of approval. Open the index issue of the train, or add your rows to the one that
exists, and post the setup there as your first comment ([index.md](index.md)). From then on that
comment is the record. A change of lanes, models, limits or permissions is shown to the human as a
change of the setup, gets its own yes, and is posted as a new comment. A small change of the way of
working is posted in the same way, without waiting for a yes.
