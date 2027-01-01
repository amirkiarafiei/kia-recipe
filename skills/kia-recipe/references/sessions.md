# Sessions: reuse, fork, start fresh, retire

Every agent that the planner starts is a session with a context. A fresh session is empty and must
read before it can work. An old session knows much, and may carry mistakes, old assumptions and a
full context. The planner chooses on purpose, each time.

## The four choices

| Choice | What it is | Costs | Gives |
|---|---|---|---|
| **Reuse** | Continue a session that already worked on this part | Its context grows; its mistakes stay | No reading again; it remembers why things are as they are |
| **Start fresh** | A new session with a brief | It must read; the brief can lose detail | An independent view; a clean, small context |
| **Fork** | A copy of your own session, with everything you know | It shares your assumptions and your blind spots; a full context from the start | No brief needed; nothing is lost in a handoff |
| **Retire** | Stop using a session | What it knew and did not write down is lost | No more old context in new work |

## When to reuse

- **The next milestone of the same lane.** The executor knows the code it wrote. Tell it what was
  merged since, and give it the next brief.
- **The fix after a review, and a pull request that came back from the planner's check.** Always the
  session that wrote the code.
- **The second look of a reviewer** at its own findings.
- **A reviewer for a new pull request in an area that it reviewed before.** It knows the code, and it
  did not build it.
- **A session of another tool that the human keeps for this project** and that was briefed on it: a
  good second opinion with a different model, at the cost of one message.

Check before you reuse: is its context still mostly about this work? Was it right the last times? Is
there room left in it? Reuse it when all three answers are yes.

## When to start fresh

- **A first review.** A reviewer must not know the executor's reasons; it must find them in the code
  or miss them.
- **The observer.** Each look is a new one.
- **A lane that changes its subject.** The old context is weight, not help.
- **A session that was wrong twice in the same way**, that argues with its own earlier work, or that
  lost the thread after its context was summarized.
- **After a stop that was solved by a decision.** Give the new session the decision as a fact, not
  the long way that led to it.

## When to fork

- A short side task that needs what is in your head and in no file yet: "try whether this approach
  works at all", "find where this is used, given all we decided".
- You will read and check the result yourself.
- **Never fork for a review, and never to build a milestone.** A fork thinks what you think. And a
  forked builder starts with your whole long context and has little room for its own work.

## When to retire

- Its lane is merged and no fix is expected.
- Most of its context is about code that has changed since.
- It keeps making the same mistake.
- It is close to its limit, and a summary would lose more than a clean start.

**Before you retire a session that built something, ask it for a handoff note**: what it built and
where, the decisions it made and why, what it tried that did not work, what it would do next, what
it is not sure about. Put the note where the next session will read it: the pull request, or a
status comment on the index issue. Then stop using the session. Remove a worktree or a branch only
when its work is merged or given up on purpose.

## The list of sessions

Keep one small table in your own notes, in a local file that is not committed: the name of the
session, its role, what it holds, and its state (active, idle, retired). It does not go into the
index issue, because it means nothing on another machine. After a restart, names of subagents may be
lost and only ids remain; the table is how the next planner finds the executor of an open pull
request.

## What the tools give

Tools differ in what they allow: to continue a subagent with its context, to let subagents message
each other, to let a subagent start subagents, to fork a session, to give an agent its own working
copy (a git worktree). Check the documentation of the tool in use at the start of a train, and write
into the setup which mechanism the train uses. Do not build a train on a mechanism that the tool
marks as experimental without saying so in the setup.

- **Several lanes need separate working copies.** Two executors in one folder overwrite each other.
  Give each lane its own worktree.
- **Reviewers that only read** use the diff of the pull request and need no copy.
- **Reviewers that run things** (the systematic debugger, the UI/UX reviewer) get their own copy of
  the pushed branch, for example with `git worktree add --detach <folder> origin/<branch>`. The one
  who starts them makes the copy and removes it after the round. No reviewer runs things in the
  executor's folder.
