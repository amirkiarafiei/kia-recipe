---
description: >
  The record of the trains of this project. A train is a group of milestones that agents execute in
  one loop, with the skill kia-recipe. For each train this file holds the setup that the human
  approved, the state of its packages, the sessions in use, a journal, the reports of the principal,
  what waits for the human, and at the end the report and the proposals for the recipe. The planner
  reads it at every wake-up and writes to it at every step.
  NOT here: what a milestone must deliver (PROGRESS.md), why a design decision was made
  (BRAINSTORM.md), or any rule that outlives the train (MANIFESTO.md / ARCHITECTURE.md).
authority: state
writes: agent (the planner), at every step of a train
status: active
covers: "Train T1 onward"
last_updated: "<date>"
---

# TRAINS — how the milestones are executed

> Copy this file to `kia-context/logs/TRAINS.md` when the first setup is approved, and add it to
> `kia-context/INDEX.md`. Delete this note. One section for each train; the newest train is last.
> Never renumber a train or a package.

## Train T1: <short name>

**Milestones:** M.. to M..   **Recipe version:** 0.1.0
**Proposed on:** <date>   **Approved by the human on:** <date>   **State:** running | waiting | done

### Setup (approved)

<The setup, as the human approved it. Template: references/setup.md of the skill. A later change is
added below it with its own date and its own yes; the approved text is not rewritten.>

### Packages

| # | Package | From | Executor | Branch | Pull request | State | Rounds |
|---|---|---|---|---|---|---|---|
| P1 | <name> | M.., lane .. | planner | train-T1/P1-<name> | #.. | planned / in work / in review / ready / merged / blocked | .. |

### Sessions

| Name or id | Role | Holds | State |
|---|---|---|---|
| <name> | executor of lane .. | P2 | active / idle / retired |

### Waiting for the human

| # | Since | What is needed | Blocks |
|---|---|---|---|
| 1 | <date> | <the exact question, with the options> | P.. |

### Journal

One line for each merged package, and one line for each observation about the recipe. Newest last.
Facts only: what happened, in which package, what it cost.

- <date> P1 merged (#..), 2 rounds. <What cost time.>
- <date> Observation: <a step of the recipe that was skipped, failed or cost much>.

### Principal reports

<Each report as it came, with its date. Under each point, the planner's answer: acted (what), or
not acted (why).>

### Report (when the train is done)

<What was built. What is open. What it cost, as far as it was measured. What the next train should
know.>

### Proposals for the recipe

<Form: references/improving.md of the skill. The human answers each one: yes, no, or changed.>
