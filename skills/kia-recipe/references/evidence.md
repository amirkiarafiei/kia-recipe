# Why the recipe is built this way

This file gives the reasons behind the rules, and where each reason comes from. Each source is
marked as **measured** (a study with numbers), **opinion** (the experience of one team), or
**documentation** (what a tool says about itself). All of them were read on 31 December 2026.
Nothing here was measured by this recipe itself; what the recipe learns in use goes into the status
comments on the index issue of a train and into the proposals.

## What the sources say

### Many builders at once is not better by default

- **Measured.** *Towards a Science of Scaling Agent Systems* (arXiv 2512.08296) compared one agent
  with four kinds of multi-agent system, across 260 configurations and six benchmarks. The change
  against one agent went from +80.8% on a task that splits into independent parts, to −70.0% on
  sequential planning. Its abstract also says that tool-heavy tasks pay a cost for coordination, and
  that systems without a central check pass errors on more than systems with one.
- **Measured.** *Why Do Multi-Agent LLM Systems Fail?* (arXiv 2503.13657) studied more than 1,600
  traces from 7 frameworks and found 14 ways of failing, in three groups: the design of the system,
  agents that do not agree with each other, and the check of the result.
- **Opinion.** Cognition, *Don't Build Multi-Agents*: "Actions carry implicit decisions, and
  conflicting decisions carry bad results." And: "The simplest way to follow the principles is to
  just use a single-threaded linear agent." The same text accepts a subagent that only answers a
  question and writes no code.
- **Documentation.** Claude Code says about its agent teams that they "use significantly more tokens
  than a single session", and that for sequential tasks, edits of the same file, or work with many
  dependencies, a single session or subagents are more effective. Antigravity says that a swarm
  "uses quota much faster than a single conversation".

**In the recipe:** rule zero. Solo is the default. A lane must be earned. Several lanes need
different folders, shared parts that are already merged, and independent work.

### A handoff loses context

- **Opinion.** Cognition: "Share context, and share full agent traces, not just individual messages."
- **Opinion.** LangChain, *New context engineering challenges in late 2026*: subagents are useful to
  keep a context small ("Subagents for context isolation"); and about agents that are left alone
  with a goal: "they may cheat in ways that we cannot anticipate".

**In the recipe:** the six-field brief that points at the Kia Context files; the list "decisions I
made" in every pull request; reuse of the session that wrote the code; the planner's own check that
runs the checks again; the rule never to change a test or a criterion to pass.

### Reading at the same time is safe; writing at the same time is not

- **Documentation.** Antigravity's Teamwork gives each worker "Exclusive file ownership", to prevent
  merge conflicts and race conditions. In its Swarm, "Workers don't message each other privately":
  everything is on one shared board.
- **Other recipes.** The *superpowers* skills forbid it directly: "Never dispatch multiple
  implementation subagents in parallel (conflicts)".

**In the recipe:** reviewers and the observer run at the same time, because they change nothing.
Each lane owns its folders. The pull request is the one shared board.

### A check must come from outside the builder

- **Measured.** The scaling study above: systems without a central check pass more errors on.
- **Documentation.** Antigravity's Teamwork passes each milestone through roles that did not build
  it (a critic, a challenger, an auditor) before it is approved.
- **Other recipes.** *superpowers* reviews each task with a fresh agent, and caps the rounds ("Five
  rounds maximum per task").

**In the recipe:** fresh reviewers with one persona each; a reviewer that runs things when something
can be run; a report to the planner after three rounds; the planner as the last, central check
before a merge.

### A long-running orchestrator degrades

- **Documentation.** In Antigravity's Teamwork the orchestrator "hands off to a fresh successor
  between milestones to prevent context degradation".

**In the recipe:** the state lives in files, so that a new planner can continue; a new planner
session between milestones is normal.

## Where this recipe differs from the others, and why

| Other recipe | It does | This recipe does | Why |
|---|---|---|---|
| superpowers | A fresh builder subagent for each small task, always | The planner builds by default; a subagent takes a whole lane, and only when the handoff is safe | For a strong model, each handoff costs more context than it saves. This is the owner's experience, in line with the Cognition text; it is not measured here. |
| superpowers | One reviewer with two verdicts for each task | Several small reviewers with one persona each, for each pull request | The owner's experience: several narrow views find more than one wide one. To be checked in use. |
| Antigravity Teamwork | A fixed team of roles | Roles that are added only when the setup earns them | Most trains need no team. |
| All three | The human approves a plan | The human approves the setup, and every change of the recipe itself | The recipe is a prototype; its own rules are under test. |

## What is not known

- **Whether several small reviewers beat one large one.** This is the working assumption of the
  recipe, from the owner's experience. No measurement was found. The status comments should record, for
  each pull request, which persona found what.
- **The right count of rounds, and the right rhythm for the observer.** The defaults are starting
  values.
- **The Claude Code page on workflows, which the owner named, is not used here.**
- **Two articles that the owner named could not be read**, because their site refuses automated
  readers: Letta, *Studying swarm architectures* and *Swarm harness*. Nothing from them is used here.
  A person can read them and add what they show.
- **The tools change.** What a tool allows (nested subagents, messages between agents, schedules) was
  read in its documentation on the date above. Check it again at the start of a train.

## Sources

- arXiv 2512.08296, *Towards a Science of Scaling Agent Systems* (abstract)
- arXiv 2503.13657, *Why Do Multi-Agent LLM Systems Fail?* (abstract)
- Cognition, *Don't Build Multi-Agents*: <https://cognition.com/blog/dont-build-multi-agents>
- LangChain, *New context engineering challenges in late 2026*:
  <https://www.langchain.com/blog/context-engineering-challenges-late-2026>
- Claude Code documentation: <https://code.claude.com/docs/en/agent-teams>,
  <https://code.claude.com/docs/en/sub-agents>, <https://code.claude.com/docs/en/scheduled-tasks>
- Antigravity documentation: <https://antigravity.google/docs/teamwork/>,
  <https://antigravity.google/docs/swarm/>, <https://antigravity.google/docs/boost/>
- superpowers: <https://github.com/obra/superpowers>
