# kia-recipe

**A loop recipe to execute planned milestones with code agents. Built on
[Kia Context](https://github.com/amirkiarafiei/kia-context).**

![The loop of kia-recipe](assets/loop.drawio.png)

Kia Context keeps what a project decided and what it plans. kia-recipe is one skill that tells your
agent how to build the planned milestones: who builds, who reviews, who watches, and how the work
continues until all of it is done, without a new prompt from you for every step.

| Role | Who | Job |
|---|---|---|
| **Human** | You | Plans the milestones, approves the setup, approves each change of the recipe |
| **Planner** | The agent you talk to | Proposes the setup, builds or briefs, checks and merges every pull request |
| **Executor** | The planner itself, or a subagent for each lane | Builds a whole milestone and opens the pull request |
| **Reviewers** | Small agents, one lens each | Review the pull request with the executor, in as many rounds as it needs |
| **Principal** | A free agent with no task | Walks around, finds blockers and waste, reports to the planner only |

A **train** is a group of milestones that are planned together and executed in one loop. A
**milestone** is built as a whole and is never split. A pull request holds one milestone, or more
than one whole milestone.

## Three setups

The simplest setup that works is the best one. Agents that build at the same time are the exception.

![Three setups](assets/setups.drawio.png)

## Install

```bash
npx skills add amirkiarafiei/kia-recipe
```

It works with every agent that the [skills CLI](https://github.com/vercel-labs/skills) supports.
Your project needs Kia Context, with milestones in `kia-context/logs/PROGRESS.md`.

## Use

Ask your agent:

> Use kia-recipe to execute milestones M5 to M8.

It reads the project, proposes a setup on one screen, and waits for your yes. Then it runs the loop
and keeps its state in `kia-context/logs/TRAINS.md`.

## Status

Prototype, version 0.1.0. The recipe improves from what happens when it is used: the planner writes
down what went wrong and proposes changes. It never changes the recipe itself. Each new version needs
your approval. The reasons behind the rules, with their sources, are in
[evidence.md](skills/kia-recipe/references/evidence.md).
