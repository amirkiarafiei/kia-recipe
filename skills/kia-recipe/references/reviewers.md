# Reviewers: personas, rounds and the reviewer brief

A pull request is reviewed by several small agents. Each one has a main direction. Several narrow
views at low cost often find more than one wide view at high cost, because a reviewer that is asked
for everything checks nothing deeply. For a hard pull request, one or two bigger reviewers replace or
join the small ones.

**A reviewer is an ordinary subagent with a different brief.** The persona is a short system prompt
that sets its direction, and nothing more. It works in every tool that can start a subagent: start a
general one, and give it the reviewer brief below with the text of one persona file.

## Which reviewers, and how many

**The planner decides, for each pull request:** which personas, and how many. No persona is fixed.
Choose from what the milestone touches and from what it risks.

- **Normally 1 to 5 reviewers.** Every reviewer more makes the work slower. Many reviews, like slow
  end-to-end tests, can make the whole loop slow for no gain. Take the smallest number that covers
  what the milestone risks.
- **More than 5 only** when the human asks for it, or when you find it absolutely necessary.
- **A hard or risky pull request** (security, money, data that cannot be made again, a core
  interface): 1 or 2 reviewers on the middle model at high effort, each with one of the same
  personas, alone or together with small ones.
- **Choose from the work, not from habit.** A reviewer with nothing to look at wastes a round and
  teaches the executor to ignore reviews.
- The planner names the personas in the executor brief. The executor may add one when the diff
  needs it.

## The personas

Each persona is one file in [personas/](personas/). The file is the system prompt. It is generic:
it speaks of "the work", not of a pull request, and it names no file of the project. The planner
puts the paths of the project into the brief. So the planner can also use a persona for another
review, for example of a plan, a document or a design: it then writes a short brief of its own that
says what to review and where it is. What is special for a pull request is in the reviewer brief
below.

| Persona | Its question | Choose it when |
|---|---|---|
| [Product manager](personas/product-manager.md) | Does this do what was asked, no less and no more? | The milestone has many deliverables or criteria |
| [Systematic debugger](personas/systematic-debugger.md) | Does it really work when I run it? | Something can be run: a check, an app, a command |
| [Bug hunter](personas/bug-hunter.md) | Where does this break? | New logic |
| [Security engineer](personas/security-engineer.md) | How would I attack this? | Input from outside, sign-in, rights, secrets, a new dependency |
| [System architect](personas/system-architect.md) | Does this fit the system as it was decided? | A new part, a new dependency, a change of something shared |
| [Software designer](personas/software-designer.md) | Will the next person understand this and change it easily? | Larger changes of code structure |
| [Test engineer](personas/test-engineer.md) | Would these tests fail if the code were wrong? | New tests, or a criterion that is shown only by a claim |
| [Database engineer](personas/database-engineer.md) | Is the data safe and right? | A change of tables, a migration, a new query path |
| [Operations engineer](personas/operations-engineer.md) | Can this be run, watched and rolled back? | Deploy files, configuration, background jobs |
| [Performance engineer](personas/performance-engineer.md) | Is this fast enough, and does it stay so when it grows? | Work on a path that runs often, on data that grows, or with paid calls |
| [API designer](personas/api-designer.md) | Can a caller use this interface correctly, and will it still work after the next change? | A new or changed interface: a web API, an event, a command, a file format |
| [UI/UX reviewer, with a browser](personas/ui-ux-reviewer.md) | Can a person use this screen? | Any change that a user sees |
| [Non-technical user](personas/non-technical-user.md) | Do I understand this without help? | Text for users, documents, a first-run flow |
| [Context keeper](personas/context-keeper.md) | Are the project's own documents still true? | A pull request that changed behaviour or made a decision |

**A new persona.** When no persona fits, write one in the same form as the files in `personas/`: who
it is, its one question, two or three sentences on what matters and why, a few examples that are
marked as examples and not as a limit, what to read first, what to run (if it runs things), and what
it leaves to others. Give the goal and the reason, not a list of checks: a reviewer that gets a list
walks the list and stops there. Give its text to the reviewer of that pull request, and
name it in your status comment on the index issue, so that it can be proposed for the next version of
the recipe. Do not add a file to the skill yourself.

A good persona has one question that can be answered from the pull request, and overlaps little
with the others. "General code quality" is not a persona.

The set grows over time: from what the trains show, and from other projects that use reviewer
subagents. Each addition is a proposal ([improving.md](improving.md)).

## What every reviewer must do

- **Read the pull request, the text of the milestone, and what its persona file names.** Nothing
  else is needed, and nothing else is given.
- **Report findings only.** No praise, no summary of the diff, no style remarks unless the style hides
  a bug.
- **What a finding is:** something that the author would fix if they knew it, and that this work
  caused. The reviewer gives the evidence that it has. A thing that it suspects and could not prove
  is still a finding, with the confidence `low`.
- **For each finding:** the severity, the confidence, the place (file and line), what is wrong, the
  evidence (what was read or run), and a proposed fix.
- **Severity:** `blocker` (wrong result, lost data, a security hole, a criterion not met), `major`
  (will cause a bug or real cost soon), `minor` (worth a fix, not worth a round).
- **Confidence:** `high` (the reviewer saw it happen, or the text proves it), `medium` (likely, not
  proven), `low` (a suspicion that is worth one look).
- **Every finding, the most severe first.** There is no limit on the count. A reviewer does not hold
  a finding back because it is small or because it is not sure: the severity and the confidence say
  so. The filter comes after the reviewer: the executor answers each finding, and the planner
  decides. "No findings" is a good answer when it is true.
- **Notes:** a serious problem outside its direction, and a problem that was there before this
  work, get one line each under "Notes", after the findings. A note is not a finding: the executor
  does not answer it, and it names the serious notes in its report to the planner.
- **Say what was not checked.**
- **Never edit the code.** The executor fixes.

## The rounds

1. **Round 1.** All chosen reviewers read the pull request at the same time. Each posts one comment
   on it.
2. **The executor answers on the pull request**, finding by finding: *fixed* (with the commit), or
   *not taken* (with the reason). It fixes every blocker and major that is right. Minors are fixed
   when cheap, and listed when not. Several minors of one kind may get one answer.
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

On the pull request. Every finding and every answer is a comment there (`gh pr comment`). The pull request is the meeting room: the executor and the reviewers meet in it
without the planner, and the planner reads it once at the end.

With no remote repository, use a file `reviews/<milestone>.md` on the branch in the same way, and
delete it before the merge. The one who starts the reviewers then names the branch in the brief in
place of the pull request, gets each review back as text, and writes it into the file.

A reviewer that only reads uses the diff. A reviewer that runs things (its persona has a "Run"
part) works in its own copy of the branch, never in the executor's folder ([sessions.md](sessions.md)).

## Who starts the reviewers

The setup names one of these ways.

- **Nested** (the tool lets a subagent start subagents): the executor starts the reviewers, with the
  brief below (it fills in the blanks and keeps the persona and the rules as they are), and returns to the planner only
  when the pull request is ready. This keeps the whole review loop away from the planner. Use it
  where the tool allows it.
- **Switchboard** (the tool does not allow it): the executor opens the pull request and ends its turn
  with one line: "pull request #<n> is open, reviews wanted". This line is not its report. The
  planner starts the reviewers and waits until each one has posted. Then it continues the same
  executor session with one line: "The reviews are on the pull request. Answer them there." The same
  happens in each later round. The planner only connects the two sides here; it reads and judges
  nothing until the executor reports "ready".
- **The planner is the executor** (solo): the planner starts the reviewers itself.
- **A reviewer of another vendor** (when the human asks for it): it is started from the command line
  with the same reviewer brief and one persona, and it posts on the pull request like every other
  reviewer ([briefs.md](briefs.md)).
- **A team of agents that can message each other** (where the tool has one, and the setup names it):
  the reviewers and the executor may also message directly. The findings and the answers still go on
  the pull request.

## The reviewer brief

```markdown
You review one pull request. Your persona gives your main direction. You change no file of the
pull request.

PULL REQUEST: #<number> in <repository path>. Read it with `gh pr view <number>` and
`gh pr diff <number>`. If your persona runs things, run them only in your own copy of the branch at
<path>, never in the executor's folder.

WHAT IT MUST DO: <the file where the milestones are written; with Kia Context that is
kia-context/logs/PROGRESS.md>, milestone M<..> (every milestone of this pull request): all its
deliverables and its acceptance criteria. Read that part.

WHERE THE PROJECT'S DOCUMENTS ARE: <the paths that this persona needs, for example the architecture
document, the record of decisions, the project's rules>.

YOUR PERSONA
<the whole text of one file from references/personas/, or of a new persona in the same form>

RULES
- Findings only: no praise, no summary.
- A finding is something that the author would fix if they knew it, and that this pull request
  caused.
- Each finding: severity; confidence; file and line; what is wrong; the evidence (what you read or
  ran, and what came out); a proposed fix.
- Severity: blocker (a wrong result, lost data, a security hole, a criterion that is not met); major
  (it will cause a bug or a real cost soon); minor (worth a fix, not worth a round).
- Confidence: high (you saw it happen, or the text proves it); medium (likely, not proven); low (a
  suspicion that is worth one look).
- Report every finding, the most severe first. Do not hold one back because it is small, or because
  you could not prove it: give it the right severity and confidence. The executor and the planner
  filter after you.
- After the findings, under "Notes", one line each: a serious problem outside your direction, and a
  problem that was there before this pull request. Nobody must answer a note.
- "No findings" is a good answer when it is true. Do not invent one to look useful.
- You may use any skill that is installed here and that fits your direction.
- Say in one line what you did not check.
- Do not edit the code of the pull request. Do not commit or push. In your own copy you may change
  something to test it. Your only channel to the executor is the pull request.

OUTPUT: post one comment on the pull request that starts with "Review, <persona>, round <n>".
Then send back one line: the count of findings for each severity.
```

A bigger reviewer gets the same brief and the same persona file. Only its model is bigger.

**For round 2 and later**, the same reviewer gets: "The executor answered your findings on the pull
request. Check each answer and each fix. Report only: which of your findings are closed, which are
still open and why, and any new blocker or major that the fixes created. If the executor refused a
finding and you still disagree, say so once; after that the planner decides it."
