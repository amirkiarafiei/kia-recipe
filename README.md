# kia-recipe

**A loop recipe to execute planned milestones with code agents. Built on
[Kia Context](https://github.com/amirkiarafiei/kia-context).**

![A train: the planner, two lanes with their executors, milestones, pull requests on GitHub and reviewers, and the observer](assets/hierarchy.drawio.png)

Kia Context keeps what a project decided and what it plans. kia-recipe is one skill that tells your
agent how to build the planned milestones: who builds, who reviews, who watches, and how the work
continues until all of it is done, without a new prompt from you for every step.

| Role | Who | Job |
|---|---|---|
| **Human** | You | Plans the milestones, approves the setup, approves each change of the recipe |
| **Planner** | The agent you talk to | Proposes the setup, builds or briefs, checks and merges every pull request |
| **Executor** | The planner itself, or a subagent for each lane | Builds a whole milestone and opens the pull request |
| **Reviewers** | Small agents, one persona each. The planner chooses them for each pull request | Review the pull request with the executor, in as many rounds as it needs |
| **Observer** | One free agent with no task | Walks around, finds what slows the work down and what can be learned from mistakes, reports to the planner only, changes no file |

A **train** is a group of milestones that are planned together and executed in one loop. A
**milestone** is built as a whole and is never split. A pull request holds one milestone; two small
milestones that cannot be tested apart may share one. A **lane** is a series of whole milestones
that one executor carries from start to end.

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

## The setup

![The human approves the setup, the setup starts the train, and what the observer learns adapts the setup](assets/setup.drawio.png)

Each train has its own **setup**: which milestones, which strategy, who builds, how many reviewers,
when the observer looks, and the limits. Your agent proposes it, and you approve it.

The setup **adapts to your project**. The observer sees what slows the work down, and the planner
writes what was learned into the setup. Small changes it makes alone; for bigger ones it asks you. The
next train in the same project starts from there. The principles stay the same, and so does the
installed skill ([setup.md](skills/kia-recipe/references/setup.md)).

## The loop

![The loop of kia-recipe](assets/loop.drawio.png)

## Reviewers

A reviewer is an ordinary subagent with a short system prompt, its **persona**. Each persona is one
file, so it works in every tool that can start a subagent. The planner chooses them for each pull
request, normally 1 to 5. There are 14 to start with:

| Persona | Looks at |
|---|---|
| [Product manager](skills/kia-recipe/references/personas/product-manager.md) | What was asked and what was delivered |
| [Systematic debugger](skills/kia-recipe/references/personas/systematic-debugger.md) | Runs it, and checks each claim |
| [Bug hunter](skills/kia-recipe/references/personas/bug-hunter.md) | Edge cases, error paths, timing |
| [Security engineer](skills/kia-recipe/references/personas/security-engineer.md) | Input from outside, rights, secrets |
| [System architect](skills/kia-recipe/references/personas/system-architect.md) | Fit with the decided architecture |
| [Software designer](skills/kia-recipe/references/personas/software-designer.md) | Names, structure, what can be deleted |
| [Test engineer](skills/kia-recipe/references/personas/test-engineer.md) | Whether the tests would catch a mistake |
| [Database engineer](skills/kia-recipe/references/personas/database-engineer.md) | Migrations, transactions, queries |
| [Operations engineer](skills/kia-recipe/references/personas/operations-engineer.md) | Configuration, logs, deploy and rollback |
| [Performance engineer](skills/kia-recipe/references/personas/performance-engineer.md) | Speed, memory and cost when the data grows |
| [API designer](skills/kia-recipe/references/personas/api-designer.md) | The shape of an interface, and changes that break callers |
| [UI/UX reviewer](skills/kia-recipe/references/personas/ui-ux-reviewer.md) | The screens, in a browser |
| [Non-technical user](skills/kia-recipe/references/personas/non-technical-user.md) | Words and first steps, as a user sees them |
| [Context keeper](skills/kia-recipe/references/personas/context-keeper.md) | Whether the project's documents are still true |

## Strategies

The simplest strategy that works is the best one. Agents that build at the same time are the
exception.

![The three strategies: solo, one lane, several lanes](assets/strategies.drawio.png)

## Two modes

![Single-developer mode, and multi-developer mode with the index issue that keeps the developers in sync](assets/modes.drawio.png)

A train runs in **single-developer mode** or in **multi-developer mode**. Each train has one
**index issue** on GitHub. It holds the map (who builds which milestone, and how
far it is), the rules for working at the same time, and the comments through which the agents of
different developers talk. Kia Context keeps the context of the project; the index issue keeps the
state of the train. The form is in [index.md](skills/kia-recipe/references/index.md).

## Compatibility with Kia Context

![The human and the agent between Kia Context and kia-recipe](assets/kia-context.drawio.png)

kia-recipe is built on [Kia Context](https://github.com/amirkiarafiei/kia-context) and needs it.
Kia Context keeps what the project decided and what it plans; kia-recipe takes the planned
milestones from it and says who builds them and how. The two are separate projects, so a change in
one can need a change in the other. They are checked against each other from time to time
([improving.md](skills/kia-recipe/references/improving.md)).

## Support

The recipe needs three things from a tool: subagents with a chosen model, a way to continue them,
and a way to wake the planner.

| Tool | Support | Models: strong · middle · small |
|---|---|---|
| [<img src="assets/tools/claude-code.svg" alt="" width="18" height="18" align="texttop" /> Claude Code](https://claude.com/claude-code) | ✓ | Opus, medium · Sonnet, high · Haiku, xhigh |
| [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tools/codex-cli-dark.svg"><img src="assets/tools/codex-cli.svg" alt="" width="18" height="18" align="texttop" /></picture> Codex](https://github.com/openai/codex) | | |
| [<img src="assets/tools/antigravity.svg" alt="" width="18" height="18" align="texttop" /> Antigravity](https://antigravity.google) | | |

Codex and Antigravity are not checked yet. The work is in
[issue 1](https://github.com/amirkiarafiei/kia-recipe/issues/1).

## Status

Prototype, version 0.3.0. The recipe improves from what happens when it is used: the planner writes
down what went wrong and proposes changes. It never changes the recipe itself. Each new version needs
your approval. The reasons behind the rules, with their sources, are in
[evidence.md](skills/kia-recipe/references/evidence.md).

References: [REFERENCES.md](REFERENCES.md).

License: MIT.
