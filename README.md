# kia-recipe

**A loop recipe to execute planned milestones with code agents. Built on
[Kia Context](https://github.com/amirkiarafiei/kia-context).**

![A train: the planner, two lanes with their executors, milestones and reviewers, and the observer](assets/hierarchy.drawio.png)

Kia Context keeps what a project decided and what it plans. kia-recipe is one skill that tells your
agent how to build the planned milestones: who builds, who reviews, who watches, and how the work
continues until all of it is done, without a new prompt from you for every step.

| Role | Who | Job |
|---|---|---|
| **Human** | You | Plans the milestones, approves the setup, approves each change of the recipe |
| **Planner** | The agent you talk to | Proposes the setup, builds or briefs, checks and merges every pull request |
| **Executor** | The planner itself, or a subagent for each lane | Builds a whole milestone and opens the pull request |
| **Reviewers** | Small agents, one persona each. The planner chooses them for each pull request | Review the pull request with the executor, in as many rounds as it needs |
| **Observer** | One free agent with no task | Walks around, finds blockers and waste, reports to the planner only, changes no file |

A **train** is a group of milestones that are planned together and executed in one loop. A
**milestone** is built as a whole and is never split. A pull request holds one milestone, or more
than one whole milestone. A **lane** is a series of whole milestones that one executor carries from
start to end.

## The loop

![The loop of kia-recipe](assets/loop.drawio.png)

## Reviewers

A reviewer is an ordinary subagent with a short system prompt, its **persona**. Each persona is one
file, so it works in every tool that can start a subagent. There are 12 to start with:

product manager · systematic debugger · bug hunter · security engineer · system architect ·
software designer · test engineer · database engineer · operations engineer · UI/UX reviewer with a
browser · non-technical user · context keeper

The files are in [personas/](skills/kia-recipe/references/personas/).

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

It reads the project, proposes a setup on one screen, and waits for your yes. Then it runs the loop.

## Several developers

Each train has one **index issue** on GitHub. It holds the map (who builds which milestone, and how
far it is), the rules for working at the same time, and the comments through which the agents of
different developers talk. Kia Context keeps the context of the project; the index issue keeps the
state of the train. The form is in [index.md](skills/kia-recipe/references/index.md).

## Status

Prototype, version 0.1.0. The recipe improves from what happens when it is used: the planner writes
down what went wrong and proposes changes. It never changes the recipe itself. Each new version needs
your approval. The reasons behind the rules, with their sources, are in
[evidence.md](skills/kia-recipe/references/evidence.md).

License: MIT.
