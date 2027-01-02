# Briefs: how to hand work to another agent

An agent that you start knows only what you write. It did not see the conversation with the human, the
decisions, or the paths you agreed not to take. Each of its actions carries decisions; with half the
context it makes them differently than you would. A good brief is the main protection.

## Rules for every brief

1. **Six fields in every brief for work**: goal, decisions, scope, constraints, verification, output.
   The reviewer brief and the observer brief are fixed texts with their own fields.
2. **Point at files; do not retell them.** Name the Kia Context files and sections to read. A retold
   decision is a second copy, and the copy is the one that will be wrong.
3. **Give the goal of the human, not only the task.** An agent that knows why can decide small things
   well.
4. **Say what was ruled out.** Otherwise the agent finds the rejected idea again and builds it.
5. **Say what it may decide and what it may not.**
6. **Say when to come back.** An agent with no return rule comes back too early, or never.
7. **Test the brief.** If you could not do the work from this brief alone, it is not finished. If it
   needs many lines of "and remember that …", the work is not ready to be handed over: write those
   decisions into Kia Context first, or build the milestone yourself.

## The executor brief

```markdown
You are the executor of milestone M<..> in the repository <path>. You build the whole milestone, open
a pull request, get it reviewed, and come back when the pull request is ready.
<If more than one milestone goes into this pull request, name all of them, here and below.>

GOAL
<What the human wants from this train in one or two lines, then what this milestone adds to it.>

READ FIRST
- AGENTS.md
- kia-context/INDEX.md, then kia-context/specs/MANIFESTO.md and kia-context/specs/ARCHITECTURE.md §<..>
- kia-context/logs/PROGRESS.md: milestone M<..>, all its deliverables and its acceptance criteria
- <any note or file with facts this milestone depends on>

DECISIONS ALREADY MADE (do not reopen)
- <decision, with its number in BRAINSTORM.md>
- Ruled out: <idea> because <reason>.

SCOPE
- Build: milestone M<..> as a whole, every deliverable.
- You own: <folders>. Do not change a file outside them. If you must, stop and report.
- Not part of this milestone: <the neighbours that look related>.

WHAT YOU MAY DECIDE
- Names, structure inside your folders, tests, small libraries of the kind the project already uses.
- You may NOT decide: a new dependency of weight, a change of an interface that another milestone or
  lane uses, a change of scope, anything the manifesto forbids. For these, stop and report.

CONSTRAINTS
- Branch: <train-T1/M6-name>, from the current main branch.
- Work through the deliverables with the loop and the circuit breakers of PROGRESS.md. Tick each
  deliverable there, on your branch, when it is done.
- Commit and push your branch after each deliverable, so that the planner can see where you are.
- Never change a test, a check or an acceptance criterion to make it pass.
- Clean up what you started, each thing by its name. Never run a command that cleans the whole machine
  (for example `docker volume prune`): other projects run there.
- <project rules that matter here: language, commit style, no secrets in the repository, …>
- You may use any skill that is installed here and that fits the task.

VERIFICATION
- The check command: <command>. It must pass.
- The slow checks, such as end-to-end tests: <command>. Run them once, before the first review round.
  After a repair, run only those that it touches. I run all of them again on the final commit.
- Each acceptance criterion of this milestone is shown by a test or a command whose output you put into
  the pull request.

THE PULL REQUEST
- Open it when the verification passes. Its description holds: what was built; the evidence for each
  acceptance criterion; "Decisions I made" (every choice that was not in this brief); "Not done" (what
  you left out, and why).
- Then get it reviewed by reviewers with these personas: <persona names>. You may add one when the
  diff needs it.
  <Nested: start the reviewers yourself. Each one gets the reviewer brief in
  <skill folder>/references/reviewers.md with its blanks filled in and its rules kept as they are, and
  the text of its persona file from <skill folder>/references/personas/. A reviewer that runs things
  gets its own copy of the pushed branch first. What the reviewers need from the project: <the
  paths of the documents for each persona; how to start the app>.>
  <Switchboard: end your turn with one line, "pull request #<n> is open, reviews wanted". I start
  the reviewers and wake you when the reviews are on the pull request.>
- Answer every finding on the pull request: fixed (with the commit) or not taken (with the reason).
  Repeat as long as it is needed. After <3> rounds with a blocker or a major still open, report.

COME BACK ONLY WHEN
1. The pull request has no open finding of severity blocker or major, except points that you marked
   "open, for the planner": say "ready", with its number.
2. You need a decision that you may not make: say exactly which, with the options you see.
3. A circuit breaker applies, or three rounds did not close the findings: say what is open.
4. <Only for a hard milestone, an early look: "the design is written, before any code" or "<the first
   part> is pushed". End your turn there. A message does not reach you while you work.>

WHAT YOU SEND BACK
The pull request number, the state (ready, needs a decision, or stopped), the count of rounds, the
decisions you made, the points that are open for the planner, the serious notes of the reviewers, what is not done, and anything in the
recipe or in the project that cost you time.
```

## The return of an executor

Read what comes back as a report, not as proof. The planner's own check (step 5 of the loop) runs the
check command again and reads the pull request. A "ready" that does not pass the check goes back to
the same executor with the exact point; it knows the code.

On the index issue, the row of the milestone stays "In progress" until the merge. "Needs a decision"
and "stopped" become "To be discussed"; when the human must decide, the question goes into a comment
there.

## A brief for an agent of another vendor

When the human asks for it, an executor or a reviewer may be an agent of another vendor. Start it
from the command line in its mode without a screen, with the skill for that tool if one is installed
(for example `antigravity-cli`). It gets the same brief in one message: the six fields for an
executor, or the reviewer brief with one persona for a reviewer. It cannot read your tool's memory,
so the "read first" list matters even more. It works in the same way as every other agent: on the
branch, through the pull request, with its report to the planner. Give it "report only, no edits"
when you want a second opinion and not a change.

## The other briefs

- The reviewer brief is in [reviewers.md](reviewers.md).
- The observer brief is in [observer.md](observer.md).
