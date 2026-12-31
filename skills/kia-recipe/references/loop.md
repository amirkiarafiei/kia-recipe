# Keeping the loop alive

A train runs longer than one session. Sessions end, contexts are summarized, a machine sleeps. The
loop survives when two things are true: the state is outside the session, and something starts the
planner again.

## The state is in three places

| Place | What it says |
|---|---|
| `kia-context/logs/PROGRESS.md` | Which deliverables are done (the ticked boxes) and what each report said |
| `kia-context/logs/TRAINS.md` | The approved setup; the table of milestones with their state, their executor and their pull request; the sessions in use; the journal; what waits for the human |
| The repository and its pull requests | The code, the branches, the reviews and the answers |

**Write the state before you act on it, and again right after.** Mark a milestone "in work, held by
<session>" before you start its executor. Write the pull request number when it exists. A planner
that wakes up and finds a milestone "in work" checks on its holder first; it never starts a second
executor for the same milestone.

## The wake-up prompt

One fixed prompt wakes the planner. Fill in the three places in angle brackets (the train, the
repository, the folder of the installed skill) when the setup is approved, and do not change the
prompt during the train.

```text
You are the planner of train <T1> in the repository <path>. This is a wake-up of the kia-recipe loop.

1. Load the skill kia-recipe: invoke it, or read SKILL.md in <skill folder>. Read one of its
   reference files when a step names it.
2. Read kia-context/INDEX.md, then the loop and the circuit breakers in kia-context/logs/PROGRESS.md,
   then kia-context/logs/TRAINS.md: the approved setup, the milestone table, the journal, and
   "Waiting for the human".
3. Find out where the train stands. For each milestone "in work": is its executor still working, did
   it report, is its pull request open, reviewed, ready? Check the repository and the pull requests;
   do not trust the table alone.
4. Do the next step of the loop of the kia-recipe skill. Finish what is open before you start
   something new: a ready pull request is checked and merged before the next milestone starts.
5. Keep to the approved setup. A change of the setup needs the human's yes. Never change the
   kia-recipe skill itself.
6. If the next step needs the human, write it under "Waiting for the human", and continue with a
   milestone that does not depend on it.
7. If nothing can be done without the human, or the train is done: write the report, stop this
   schedule, write down how the human starts it again, and stop.
8. If nothing changed since the last wake-up and an agent is still working inside its time limit:
   do nothing, and do not prompt it. Write no journal line for an empty wake-up.
```

## Ways to schedule it

Use what the tool of the planner offers. The human approves the choice with the setup. The limits
below were read in the tools' documentation at the end of 2026; check them in your version.

| Tool | Mechanism | Know this |
|---|---|---|
| Claude Code | `/loop` with the wake-up prompt, at a fixed interval or self-paced | It fires only while the session runs and is idle. A missed wake-up is not repeated. The loop expires 30 days after its start; resuming the session restores a loop that has not expired. |
| Claude Code | `/goal` with the condition "every milestone of train T<n> is merged, or the train waits for the human" | A model checks the condition after each turn and lets the session continue until it holds. |
| Any tool that can run without a screen (a headless mode) | A timed command of the operating system (a cron job) that runs the tool with the wake-up prompt and continues the planner session whose id is in `TRAINS.md` | A new process each time: everything it needs must be in the three places above. Two wake-ups must never run at the same time. Wrap the command in a lock of the operating system, which is freed when the process ends, also after a crash. On Linux: `flock -n .git/kia-recipe.lock <command>`. |
| A session that the human keeps open | No schedule; the planner continues from milestone to milestone and the human looks in | Fine for a short train. |

A scheduled task that runs in the vendor's cloud on a fresh copy of the repository cannot see local
agents and local files that are not pushed. Use it only when the whole state is pushed.

Write into the setup how the schedule is stopped, how the human starts it again, and when it expires.

**The interval** follows the work, not the clock. While an executor builds, a wake-up every 20 to 30
minutes is enough; many tools wake the planner by themselves when a subagent that it started is done
(check yours). A short interval only costs tokens for "nothing changed".

## When the planner itself gets tired

A planner that has run for many milestones carries a long history. Signs: it forgets a rule of the
setup, repeats a question, or reads the same file again and again.

- After each merged milestone the journal line is written. So a summarized or a new planner loses
  nothing that matters.
- Between two milestones is a good place to start a new planner session with the wake-up prompt. It
  reads the three places and continues.
- Before a planner session is retired, it writes into the journal what is in its head and not yet in
  a file: an idea it was testing, a suspicion about a flaky check.

## An executor that is silent

The setup gives a limit. A starting value: two hours with no commit, no comment and no report. When a
milestone is "in work" for longer than that with no sign:

1. Look at the branch and the pull request. A new commit or comment is a sign: do nothing.
2. If the session still exists, ask it once: "Report your state in three lines." Wait until the next
   wake-up.
3. If the session is gone, or it does not answer, stop it where the tool allows that. Then start one
   new executor on the same branch. Its brief says what is already on the branch and in the pull
   request. Write a journal line.
4. If the same milestone loses its executor a second time, mark it blocked and write it under "Waiting
   for the human".

## A wake-up with nothing to do

Most wake-ups in a healthy train find an executor at work. The right action is no action. Do not
"check in" on a working agent with a message: it costs the agent a turn and adds your guess to its
context. Look at the repository and the pull request if you want to know how far it is.
