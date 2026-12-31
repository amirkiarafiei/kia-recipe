# Reviewers: lenses, rounds and the reviewer brief

A pull request is reviewed by several small agents. Each one looks through one lens. Several narrow
views at low cost often find more than one wide view at high cost, because a reviewer that is asked
for everything checks nothing deeply. For a hard pull request, one or two bigger reviewers replace or
join the small ones.

## How many, and which

| The pull request | Reviewers |
|---|---|
| Routine, with little risk | 2: `acceptance` and `verifier` |
| Normal | 3 to 5: `acceptance`, `verifier`, and the lenses that fit what the diff touches |
| Hard or risky (security, money, data that cannot be made again, a core interface) | 1 or 2 reviewers on the middle model at high effort, each with two or three related lenses, plus the small `verifier` |

- **`acceptance` and `verifier` are always there.** One asks "is this what the milestone asked for",
  the other runs things and does not trust a claim.
- **Choose the others from the diff, not from habit.** A lens with nothing to look at wastes a round
  and teaches the executor to ignore reviews.
- **Define a new lens when none fits.** Write it in the form at the end of this file, put it into the
  reviewer brief of that pull request, and add it to the journal of `TRAINS.md`, so that it can be
  proposed for the next version of the recipe. Do not add it to this file.
- The planner names the lenses in the executor brief. The executor may add one.

## The lenses

| Lens | Asks | Looks at | Choose it when |
|---|---|---|---|
| `acceptance` (product manager) | Does this do what the milestone says, no less and no more? | Deliverables, acceptance criteria and their evidence, things built that nobody asked for | Always |
| `verifier` (systematic debugger) | Does it really work when I run it? | Runs the check command and the steps of each criterion; tries the failure cases; reports what it ran and what came out | Always |
| `bug-hunter` | Where does this break? | Edge cases, empty and huge inputs, error paths, races, retries, time, state that is left behind | New logic |
| `security` (security engineer) | How would I attack this? | Input from outside, sign-in and rights, secrets, paths and commands built from data, what a log shows, the wall between tenants | Anything that takes input, stores a secret, or checks a right |
| `architecture` (system architect) | Does this fit the system as it was decided? | `ARCHITECTURE.md`, boundaries between modules, new dependencies and their direction, a decision made silently | A new module, a new dependency, a change across modules |
| `design` (software designer) | Will the next person understand and change this easily? | Names, size of functions and classes, one class that does everything, duplication, dead code, needless parts | Larger changes of code structure |
| `simplifier` | What can be deleted? | Code, options, layers and abstractions that the milestone does not need | A pull request that feels bigger than its task |
| `tests` (test engineer) | Would these tests fail if the code were wrong? | Tests that assert nothing, tests of the mock, missing failure cases, criteria with no test | New tests, or a criterion that is shown only by a claim |
| `data` (database engineer) | Is the data safe and right? | Schema and migrations, transactions, indexes, a migration that cannot be undone, rows of another tenant | A schema change, a migration, a new query path |
| `interface-contract` | Do the two sides still agree? | Types, routes, events and file formats that another module or lane uses | A change of anything shared between modules or lanes |
| `operations` (operations engineer) | Can this be run, watched and rolled back? | Configuration, secrets, start and stop, logs, health checks, the deploy path, what happens at a restart | Deploy files, configuration, background jobs |
| `performance` | What happens with a thousand times more? | Loops over growing data, queries in loops, memory that grows, blocking calls, missing limits | Hot paths, large inputs, anything with a limit in its criteria |
| `ux` (interface reviewer with a browser) | Can a person use this screen? | Opens the page in a browser: the main path, empty and error states, a narrow screen, the keyboard, the design tokens | Any change that a user sees |
| `newcomer` (non-technical user) | Do I understand this without help? | The words on the screen, error messages, the README, the first steps of a new user | User-facing text, documents, a first-run flow |
| `accessibility` | Can everyone use it? | Contrast, focus order, labels, keyboard use, text size | New screens and components |
| `context-keeper` | Are the project's own documents still true? | kiacontext: a decision that is not recorded, a spec that the code moved past, a rule of the manifesto that is bent | A pull request that changed behaviour or made decisions |
| `dependencies` | Should we take this in? | New libraries: who maintains them, the license, the size, a known problem, a lighter way | A new dependency |

## What every reviewer must do

- **Read the pull request, the text of the milestone, and the files that its lens names.** Nothing
  else is needed, and nothing else is given.
- **Report findings only.** No praise, no summary of the diff, no style remarks unless the style hides
  a bug.
- **For each finding:** the severity, the place (file and line), what is wrong, the evidence (what was
  read or run), and a proposed fix.
- **Severity:** `blocker` (wrong result, lost data, a security hole, a criterion not met), `major`
  (will cause a bug or real cost soon), `minor` (worth a fix, not worth a round).
- **At most seven findings**, the most severe first. "No findings" is a good answer when it is true.
- **Say what was not checked.**
- **Never edit the code.** The executor fixes.

## The rounds

1. **Round 1.** All chosen reviewers read the pull request at the same time. Each posts one comment
   on it.
2. **The executor answers on the pull request**, finding by finding: *fixed* (with the commit), or
   *not taken* (with the reason). It fixes every blocker and major that is right. Minors are fixed
   when cheap, and listed when not.
3. **Round 2.** Only the reviewers with a blocker or a major look again, and only at their own
   findings and at what the fixes changed. Use the same reviewer session when it still exists; it
   knows what it meant.
4. **More rounds** follow in the same way, as long as they are needed. After round 3 with a blocker
   or a major still open, the executor reports to the planner.

- **Open or closed:** a blocker or a major is closed when its reviewer confirms the fix, or accepts
  the executor's reason. Until then it is open. A minor is closed by the executor's answer.
- **A disagreement:** the executor may refuse a finding, with its reason, in one comment. The
  reviewer may insist once, in its next round. If they still disagree, the executor marks the finding
  "open, for the planner" and continues with the other findings. It does not go back to the planner
  for it.
- **The end:** no open blocker or major, except those marked "open, for the planner". The executor
  reports "ready" to the planner, with those points and with the minors that it did not fix.
- **No end after three rounds:** the executor reports the open points. The planner allows more
  rounds while they still bring progress, decides the points that are its own to decide, or asks the
  human.

## Where the review happens

On the pull request. Every finding and every answer is a comment there (`gh pr comment`,
`gh pr review`). The pull request is the meeting room: the executor and the reviewers meet in it
without the planner, the planner reads it once at the end, and the journal can point at it later.

With no remote repository, use a file `reviews/<milestone>.md` on the branch in the same way, and
delete it before the merge.

A reviewer that only reads uses the diff. A reviewer that runs things (`verifier`, `ux`) works in its
own copy of the branch, never in the executor's folder ([sessions.md](sessions.md)).

## Who starts the reviewers

The setup names one of these ways.

- **Nested** (the tool lets a subagent start subagents): the executor starts the reviewers, with the
  brief below, unchanged, and returns to the planner only when the pull request is ready. This keeps
  the whole review loop away from the planner. Use it where the tool allows it.
- **Switchboard** (the tool does not allow it): the executor opens the pull request and ends its turn
  with one line: "pull request #<n> is open, reviews wanted". This line is not its report. The
  planner starts the reviewers and waits until each one has posted. Then it continues the same
  executor session with one line: "The reviews are on the pull request. Answer them there." The same
  happens in each later round. The planner only connects the two sides here; it reads and judges
  nothing until the executor reports "ready".
- **The planner is the executor** (solo): the planner starts the reviewers itself.
- **A team of agents that can message each other** (where the tool has one, and the setup names it):
  the reviewers and the executor may also message directly. The findings and the answers still go on
  the pull request.

## The reviewer brief

```markdown
You review one pull request through one lens. You change no file.

PULL REQUEST: #<number> in <repository path>. Read it with `gh pr view <number>` and
`gh pr diff <number>`. If your lens runs things, run them only in your own copy of the branch at
<path>, never in the executor's folder.

WHAT IT MUST DO: kia-context/logs/PROGRESS.md, milestone M<..> (every milestone of this pull
request): all its deliverables and its acceptance criteria. Read that part.

YOUR LENS: <name>. You ask: "<the question of the lens>". You look at: <the list of the lens>.
Also read: <the file the lens names, for example kia-context/specs/ARCHITECTURE.md §..>.
Leave everything outside your lens to the other reviewers.

RULES
- Findings only: no praise, no summary. At most seven, the most severe first.
- Each finding: severity (blocker, major, minor); file and line; what is wrong; the evidence (what you
  read or ran, and what came out); a proposed fix.
- "No findings" is a good answer when it is true. Do not invent one to look useful.
- Say in one line what you did not check.
- Do not edit code. Do not push. Your only channel to the executor is the pull request.

OUTPUT: post one comment on the pull request that starts with "Review, lens <name>, round <n>".
Then send back one line: the count of findings for each severity.
```

A bigger reviewer with two or three related lenses gets the YOUR LENS paragraph once for each lens.

**For round 2 and later**, the same reviewer gets: "The executor answered your findings on the pull
request. Check each answer and each fix. Report only: which of your findings are closed, which are
still open and why, and any new blocker that the fixes created."

## The form of a new lens

```markdown
| `<name>` | <the one question it asks> | <what it looks at: three to six concrete things> | <when to choose it> |
```

A good lens is narrow, has a question that can be answered from the pull request, and overlaps little
with the others. "General code quality" is not a lens.
