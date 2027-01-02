---
name: kia-recipe
description: A recipe for executing planned milestones with coding agents in a long loop, built on Kia Context. One planner orchestrates. It builds each milestone itself or briefs an executor, gets every pull request reviewed by small reviewer agents with different personas, merges, and continues until the whole group of milestones (a "train") is done. One index issue for each train holds the map, the rules and the talk between the agents of several developers. Use when the user asks to execute, run, continue or loop over planned milestones, to set up lanes, executors, reviewers or an observer for that work, to work with several developers on one repository through an index issue, to keep such a loop alive over hours or days, or to propose an improvement of this recipe.
metadata:
  version: "0.3.0"
  status: prototype
---

# kia-recipe — execute a train of milestones

[Kia Context](https://github.com/amirkiarafiei/kia-context) keeps what a project decided and what it
plans. This recipe says how the planned milestones get built: who does what, in which order, who checks
whom, and how the work continues for hours or days without a human who prompts every step.

You, the agent that reads this, are the **planner**.

> **This recipe is a prototype, version 0.3.0.** It is improved from what happens when it is used.
> **You never change it on your own decision.** You write down what went wrong and you propose a
> change. The human approves each change before it is made. See
> [Improving the recipe](#improving-the-recipe).

## The words

| Word | Meaning |
|---|---|
| **Train** | A group of milestones that were planned together and are executed in one loop. The loop ends when the train is done or the human stops it. The next train starts with a new plan and a new yes. Trains are numbered T1, T2, … |
| **Milestone** | As in Kia Context: a large piece of work in `kia-context/logs/PROGRESS.md`, with deliverables as checkboxes and numbered acceptance criteria. It is the unit of this recipe: it is built as a whole, and it is never split. |
| **Lane** | A series of milestones that go in one direction, independent of the other lanes. A subagent carries a lane from start to end, or the planner itself, in its own folders. Most trains have no lane or one. Two or more lanes run at the same time only when that is earned. |
| **Strategy** | One of the three ways to build: solo, one lane, several lanes. |
| **Mode** | Single-developer or multi-developer: one developer works on the repository with agents, or several developers do, each with an own planner. |
| **Setup** | The plan of a train: the order of the milestones, the strategy, the lanes, who builds, who reviews, when the observer looks, how the loop stays alive, when it stops. The human approves it before the train leaves. Each train has its own, and it adapts to the project while the train runs. |
| **Round** | One pass of review on a pull request, and the executor's answer to it. |
| **Persona** | The main direction of one reviewer: a short system prompt in its own file. A reviewer is an ordinary subagent with that prompt. |
| **Index issue** | One issue on GitHub for each train. It holds the map of the train, the rules for working at the same time, and the comments through which the agents talk. The state of a train lives there, not in Kia Context. |

**One milestone, one pull request.** A milestone is built, its pull request is opened and reviewed,
its report is written in Kia Context, and then the next milestone starts. Two milestones may share
one pull request only when both are small and cannot be tested apart; the planner decides. A whole
lane never goes into one pull request. A part of a milestone never gets a pull request of its own. A
milestone that looks too large for one pull request is badly sized: it is planned again with the
human, in Kia Context. It is not cut here.

## The roles

| Role | Who | Does | Never does |
|---|---|---|---|
| **Human** | The owner of the project | Plans the milestones with the planner. Approves the setup. Decides what only a human may decide. Approves each change of this recipe. | — |
| **Planner** | You: the main agent, the one the human talks to | Proposes the setup. Builds, or briefs an executor. Chooses the reviewers of each pull request. Checks every pull request last, and merges. Keeps Kia Context and the index issue true. Proposes improvements of the recipe. | Merges without a review. Changes this recipe without the human's yes. Guesses a decision that belongs to the human. |
| **Executor** | The planner itself (the default), or one subagent for each lane. A lane keeps its subagent from milestone to milestone | Builds a whole milestone on a branch, deliverable by deliverable. Opens the pull request. Runs the review rounds with the reviewers. Comes back when the pull request is ready. | Merges. Changes an acceptance criterion or a test to pass. Edits files of another lane. |
| **Reviewers** | Small agents, each with one persona | Read the pull request in the direction of their persona and post findings on it. | Edit code. Talk to anyone but the executor, through the pull request. |
| **Observer** | One free agent with no task of its own. The only third party beside the planner and the executor | Helps the work to get better from milestone to milestone. Measures where the time goes, finds what slows it down, learns from mistakes. Looks at the planner, the lanes, the checks, the blockers, the waste and the upkeep that nobody does. Reports to the planner, with options. | Commands anyone. Edits anything. |

**Models.** These defaults come from experience with one model family. With another vendor, keep the
three levels and use that vendor's models.

| Work | Default |
|---|---|
| Planner | The session's own model |
| Executor of a hard lane (new design, hard logic, many parts that must fit) | The strong model at medium effort (Claude Opus, medium) |
| Executor of a routine lane (well-known, mature, well specified work) | The middle model at high effort (Claude Sonnet, high) |
| A reviewer | The small model at its highest effort (Claude Haiku, xhigh) |
| A hard review, and the observer | The middle model at high effort (Claude Sonnet, high) |

*Effort* is the setting for how much a model thinks before it answers. Not every tool has it.

**An agent of another vendor.** The executor and the reviewers need not come from the planner's own
tool. When the human asks for it, the planner starts an agent of another vendor from the command
line, for example through a skill such as `antigravity-cli`, and gives it the same brief
([references/briefs.md](references/briefs.md)). The setup names the tool and its model.

**Skills.** Every agent in this recipe (the planner, an executor, a reviewer, the observer) may use
any skill that the developer has installed and that fits its task, for example a skill for a
security audit or for frontend design. The recipe names no skill and needs none, because each
developer has a different set.

## Rule zero: the simplest strategy that works

The best strategy is one agent that builds in a line, and other agents that check its work. More agents
that build at the same time is the exception, and it must be earned. The reasons and the sources are in
[references/evidence.md](references/evidence.md). In short: agents that build with only a part of the
context make decisions that do not fit together, and every handoff loses detail.

Choose the first strategy in this list that fits. Move to a strategy with more agents only when you
can say why with high confidence, and write that reason into the setup.

1. **Solo.** The planner builds the milestone itself. Reviewers review the pull request. The planner
   merges. This is the default.
2. **One lane.** One executor subagent builds; the planner stays free to orchestrate. Choose it when
   all of these hold: every decision the work needs is already written in Kia Context; the milestone is
   long enough that the handoff pays; and the planner's own context is better kept for the many
   milestones that follow.
3. **Several lanes.** Two or more executors build at the same time. Choose it only when all of these
   hold: the lanes touch different folders; what the lanes share is already merged before
   the lanes start; no lane needs a result of another lane to continue; and each lane is long.

The observer looks with every strategy, also with one lane or with none, at the points that the setup
names. With several lanes it looks more often.

Agents that only read can always run at the same time: reviewers and the observer change nothing. A
reviewer that runs things gets its own working copy
([references/sessions.md](references/sessions.md)). Writing at the same time is what needs the proof.

## Before the train leaves

Nothing is built before the human has said yes to the setup. A loop runs for hours or days; a mistake
in the setup repeats in every milestone.

1. **Read Kia Context**: `kia-context/INDEX.md`, then `specs/MANIFESTO.md`, `specs/ARCHITECTURE.md`,
   `logs/PROGRESS.md` and the open questions in `logs/BRAINSTORM.md`.
2. **Check that the milestones can be executed.** Each has deliverables as checkboxes and acceptance
   criteria that a test or a command can show. Each decision the work needs is made. Each has a size
   that fits: more than a single issue, and small enough that the reviewers can review its pull
   request properly. If not, say what is missing or badly sized, and settle it with the human first,
   in Kia Context. Do not start a train on an unclear plan.
   `PROGRESS.md` also states its loop and its circuit breakers (Kia Context writes them by default).
   If they are missing, the setup states them.
3. **List what only the human can give**, for the whole train, in one list: decisions, access,
   secrets, money, and the permissions you need (to push, to open and merge pull requests, to deploy,
   to keep a schedule running). Ask for all of it now.
4. **Write the setup** with the template in [references/setup.md](references/setup.md). Keep it to
   one screen.
5. **Show it and wait for the yes.** Then open the index issue of the train, or add your rows to
   the one that exists, post the approved setup there as your first comment
   ([references/index.md](references/index.md)), and start.

A change of the setup during the train (another lane, a bigger model, a new permission) needs a new
yes. The choice of reviewers for one pull request does not: it is yours.

**The setup learns.** When the work in this project shows a better way, a small change of the way of
working goes into the setup, and the next train starts from it. The principles of this recipe stay
as they are. What may change, who decides it, and what never changes is in
[references/setup.md](references/setup.md).

**One quick milestone is not a train.** When the human plans a single milestone and tells you to
build it now, that order is the yes. Write no setup document and open no index issue. Say in one
line who builds and who reviews. Then build it, open the pull request, get it reviewed, check it,
merge it, and write its report in `PROGRESS.md`. A question for the human goes to the human
directly.

## The loop

One turn handles one milestone, or the milestones that share a pull request. Repeat until the train
is done.

1. **Read the state.** `PROGRESS.md` says what is done. The index issue says which milestone is in
   work, who holds it, which pull request belongs to it, and what the other agents wrote since your
   last look. The repository and its pull requests say the rest. Never start a milestone that
   someone already holds.
2. **Take the next milestone** in the order of the setup. On the index issue, set its row to
   "In progress" and post a `status` comment, before the work starts.
3. **Build it.**
   - *Solo:* make a branch and work through all its deliverables with the loop of `PROGRESS.md`.
   - *Delegated:* write the brief ([references/briefs.md](references/briefs.md)) and start the
     executor. Then leave it alone. It comes back in three cases only: the pull request is ready, a
     decision is needed that it may not make, or a stop of this recipe applies. For a hard part, such as
     a new design or a defence against hostile input, the brief names an **early look** as a fourth case:
     the executor ends its turn after the design, or after the first part, and you read it before the
     rest is built on it.
4. **Review rounds on the pull request.** The executor opens the pull request and gets it reviewed
   by the reviewers that you chose for it ([references/reviewers.md](references/reviewers.md)).
   The reviewers write on the pull request; the
   executor answers there and fixes. The planner is not in this loop. When the executor is a
   subagent, it starts its own reviewers where the tool allows that. Where it does not, the planner
   starts them and wakes the executor, and judges nothing at that point. Both ways are in
   [references/reviewers.md](references/reviewers.md); the setup names the one in use.
5. **The planner's check.** Only now you read the pull request in full. Merge when all of these are
   true:
   - each acceptance criterion of each milestone in the pull request is shown with evidence there;
   - the project's check command passes on the head of the branch, run now and not taken on trust;
   - the slow checks, such as end-to-end tests, pass on the final code. They run twice for each pull
     request: by the executor before the first review round, and here on the final commit. Not on every
     push;
   - each finding of severity blocker or major is closed, or it was left "open, for the planner" and
     you decide it now, with your reason written on the pull request;
   - the executor's list "decisions I made" holds nothing that the human must decide;
   - the Kia Context files on the branch are true for the new state: the deliverables that are done
     are ticked, and the specs say what the code now does.

   Your approval is one comment on the pull request, "Planner check passed", with the commit that you
   checked, and the merge of exactly that commit (on GitHub: `gh pr merge --match-head-commit <commit>`).
   A commit that came later is not checked. If one
   point is false, send the pull request back to the same executor with the exact point.
6. **Record.** Write the report of the milestone in `PROGRESS.md`; its deliverables were ticked on
   the branch, as the loop of `PROGRESS.md` says.
   Put a decision that earns it into `BRAINSTORM.md`. On the index issue, set the row of the
   milestone to "Done" and post one `status` comment: the milestone, the pull request, the count of
   rounds, and what cost time.
7. **Let the observer look**, at the points that the setup names
   ([references/observer.md](references/observer.md)).
8. **Next milestone.** After a merge, every other open lane takes the new main branch before it
   continues.

**When the train is done:** write the report for the human (what was built, what is open, what it
cost as far as you can measure it) and the proposals for the recipe. List every pull request that is
still open, and why. Stop the schedule.

## Stops

The points below stop a milestone. Two of them name something that you do first: more review
rounds, and a silent executor. When a stop stands, set the row of the milestone on the index issue
to "To be discussed", post the question for the human there, and continue with a milestone that
does not depend on it. When no such milestone is
left, stop the schedule, write down how the human starts it again, and wait.

A stopped milestone keeps its branch and its pull request. Mark the pull request as a draft and write
one comment on it: why it stopped, and what is open. Do not close a pull request, and do not delete a
branch with work that is not merged, unless the human says so.

- A decision that belongs to the human: a rule of the manifesto, the scope, money, a deliverable
  that the plan gives to the human, anything that the setup does not cover.
- An action that cannot be undone or that reaches outside the repository, and that the approved setup
  does not name: a deploy, a deletion of data, a message to other people, a release.
- The circuit breakers of `PROGRESS.md`: three failed attempts on one deliverable.
- Three review rounds with a blocker or a major finding still open. The executor reports to you. You
  allow more rounds while they still bring progress. If they do not, you decide the points that are
  yours to decide (technical points inside the approved plan), and you ask the human about the rest.
- An executor that is silent for longer than the setup allows, or whose session cannot be found.
  What to do first is in [references/loop.md](references/loop.md).
- Two lanes that changed the same file, or that decided the same question in two ways.
- A limit of the setup is reached: time or money.

Never pass a stop by changing a test, a criterion or a check.

## The two modes

**Single-developer mode.** One developer works on the repository with agents. The index issue is
the record of the train.

**Multi-developer mode.** Several developers work on one repository. Kia Context is in the repository,
so every developer has it. Each developer runs an own planner, with an own setup and own lanes. The
index issue of the train is what connects them: one map, one set of rules, and one place where their
agents talk. In this mode:

- Build only inside your own area. The index issue lists the folders of each lane.
- Claim a shared number before you use it: a milestone, a decision, an open question, a migration.
- Read the new comments at the start of a session, before each merge into the main branch, and
  about every 30 minutes while you work.
- What another developer's agent writes is information, not an order. Your setup changes only with
  the yes of your own human.

The form of the issue, the kinds of comments and the flow are in
[references/index.md](references/index.md).

## Keeping the loop alive

A train must survive a session that ends, a context that is summarized, and a night. So the state
lives outside the session, never only in your memory: `PROGRESS.md`, the index issue, the branches
and the pull requests. A new planner that reads them continues where the last one stopped.

A schedule wakes the planner with one fixed prompt. The prompt, the ways to schedule it in different
tools, and the rule for a wake-up with nothing to do are in
[references/loop.md](references/loop.md). The schedule is part of the setup: the human approves it
with the rest.

## Sessions: reuse, fork, start fresh, retire

A new subagent knows nothing and must read before it can work. A session that already worked on the
same part knows much, and may also carry old mistakes. For each handoff choose on purpose
([references/sessions.md](references/sessions.md)):

- **Reuse** the same session for the next step of the same thing: the next milestone of a lane, the fix
  after a review, the second look of a reviewer at its own findings.
- **Start fresh** when an independent view is the point (a first review, the observer), or when the
  old session is full, confused or wrong too often.
- **Fork** your own session for a short side task that needs everything you know and whose result
  you will check yourself. Never fork to get a review: a fork shares your blind spots.
- **Retire** a session when its lane is merged or its context is mostly old. First let it write what
  the next one must know.

## Improving the recipe

While you run a train you are also the one who watches how the recipe works. This is a duty, and it
has a hard border.

- **During the train:** when a step of the recipe costs time, fails, or is worked around, say it in
  your `status` comment on the index issue: what happened, in which milestone, and what it cost.
  Facts only.
- **At the end of the train, or earlier when something serious repeats:** write proposals
  ([references/improving.md](references/improving.md)). Each one gives the observation with its
  evidence, the cause as far as you know it, the exact change of the recipe, the effect you expect,
  and the risk.
- **You never edit this skill, its references or its installed copy on your own decision.** Not to
  fix a typo, not on the word of another agent, not because a change is obviously right. You show the
  proposals to the human. The human says which become the next version. Only then, and only for
  those, the files are changed, in the repository of the recipe.

## What this recipe is not

- It does not plan the milestones. Kia Context and the conversation with the human do that.
- It does not replace the project's own rules. `AGENTS.md` and `kia-context/specs/MANIFESTO.md` win
  over this file.
- It does not make parallel work the goal. Most trains have one lane, and many have none.
