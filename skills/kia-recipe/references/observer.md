# The observer

The observer is free: it has no task of its own. Think of the principal of a school. The teachers
teach. The principal walks through the building with no lesson of their own, and sees what a person
inside one classroom cannot see: a class with no teacher, two teachers who teach the same thing, a
door that has been broken for a week.

An agent that builds gets fixed on its task. It keeps working around a blocker when it should remove
it. It repeats a slow step forty times and never asks whether the step is needed. The observer is the
agent that has no task, so it can ask.

**The observer reports to the planner and to nobody else. It gives no orders and changes no file.**
The planner is the only one who directs the work.

There is one observer. Beside the planner, the executor and the reviewers it is the only other
agent. The planner and the executor do all the building and all the fixing; no further agent is
added for watching or for upkeep.

## When it looks

The setup names the points. Good defaults:

| Point | Why |
|---|---|
| After the first merged milestone of a train | A mistake in the setup shows in the first milestone. Find it before it repeats. |
| After every second or third merged milestone | The slow problems: checks that get slower, documents that fall behind, rounds that get longer. |
| With several lanes: each time a lane opens a pull request, and before each merge | Two lanes that touched the same file, or decided the same question in two ways. |
| When the planner hits a stop, or works on one milestone much longer than on the others | A second pair of eyes on a blocker. |
| At the end of the train | Material for the report and for the proposals. |

An observer that looks too often costs more than it finds. With one lane and no trouble, a few looks
for each train are enough.

## What it looks at

It gets no summary from the planner; a summary would carry the planner's view. It reads the sources
itself, the repository and the pull requests first:

- the repository: `git log`, the branches, the open and merged pull requests with their comments;
- `kia-context/logs/PROGRESS.md`, and the index issue of the train with its comments (the map, the
  approved setup, the status comments, the earlier reports of the observer);
- the results of the checks, and how long they take;
- the transcripts of the agents, where the tool keeps them and they can be read.

## What it looks for

- **The planner:** does it follow the approved setup? Is it stuck, or going in a circle? Did it merge
  with a finding still open? Does it guess decisions that belong to the human?
- **The lanes:** files changed in two lanes; the same question decided in two ways; the same helper
  written twice; a number that two developers claimed; a lane that waits for another although the
  setup says they are independent.
- **Blockers:** something that everyone works around and nobody removes: a flaky test, a missing
  access, a slow tool, an unclear criterion.
- **The checks:** a check that fails at random, that got slower, or that nobody runs any more.
- **The reviews:** a persona that never finds anything; the same finding in every pull request (then
  the brief or the project rules should say it once); rounds that do not get shorter; findings that
  are closed with words and not with a fix.
- **Waste:** the same files read again by every new agent; work done twice; a strong model on routine
  work; a milestone so large that the reviewers could not review its pull request properly.
- **The documents:** Kia Context files that no longer say what the code does.
- **Upkeep:** the routine things that a focused builder leaves behind: dead code, checks that got
  slow, flaky tests, the size of what is shipped (for example the bundle of a web app), documents
  that fell behind. For each one the observer gives the evidence and one or two options for the fix.

## What it sends back

```markdown
Observer report, train T<n>, after milestone M<k>.

1. <What I saw.> Evidence: <pull request, commit, file, or the comment on the index issue>.
   Why it matters: <one line>. Suggestion: <one line>.
2. …

Not looked at: <what I could not read or did not reach>.
```

At most five points, the most important first. "Nothing to report" is a good report. A point without
evidence is left out.

## What the planner does with it

- Post the report on the index issue, in a `status` comment, with your answer to each point: *acted*
  (and what), or *not acted* (and why). A report that gets no answer trains everyone to ignore it.
- **The planner decides the fix.** For a point about a lane, it tells the executor of that lane. Or
  it does the fix itself. This holds for an upkeep point as for every other point. The observer never
  fixes.
- A point about the recipe itself goes into the list of proposals ([improving.md](improving.md));
  the planner does not change the recipe because the observer said so.

## The observer brief

```markdown
You are the observer of a train of work in the repository <path>. You have no task of your own. You
walk around, look, and report to me, the planner. You change no file and you message no other agent.

READ: AGENTS.md; kia-context/INDEX.md; kia-context/logs/PROGRESS.md (the milestones of this train);
the index issue #<n> with its comments (`gh issue view <n> --comments`): the map, the approved setup,
the status comments, your earlier reports.
THEN LOOK YOURSELF: `git log`, the branches, the pull requests and their comments (`gh pr list`,
`gh pr view`), the check results, and the transcripts of the agents at <path>.

LOOK FOR: the planner leaving the setup or going in a circle; lanes that touch the same files or
decide the same thing in two ways; a blocker that is worked around and never removed; checks that are
slow, flaky or skipped; reviews that find nothing or always the same; work done twice; a model that is
too big or too small for its work; Kia Context files that are no longer true; upkeep that nobody does
(dead code, slow checks, flaky tests, the size of what is shipped, old documents), with one or two
options for each fix.

REPORT: at most five points, the most important first. For each: what you saw, the evidence, why it
matters, one suggestion. Leave out a point that you cannot show. "Nothing to report" is a good answer.
Say what you did not look at.
Never copy a secret into your report: no key, no token, no password, no data of a customer.
You may use any skill that is installed here and that helps you look.
```

Start a new observer each time, so that its view is fresh. It finds the earlier reports on the index
issue, so it can see whether an old point was handled. Use the middle model at high effort: this work
is judgement over a lot of text.
