# Changelog

Each version of the recipe is approved by the owner before it is made
(`skills/kia-recipe/references/improving.md`).

## Unreleased

- **The observer helps the work to get better** (ordered by the owner on 2027-01-02, during train T1 of
  the first project). Until now it looked for faults like an inspector. Now its first question is the
  flow: where the time goes, what slows it down, which mistake came back, and whether the earlier
  lessons helped. It looks a bit more often: after each milestone, and once inside a long one. It still
  changes no file and reports only to the planner.
- **A watcher for each agent.** In T1 two finished reports did not arrive and one executor hung in a
  tool call. The planner saw it only at the next wake-up, and about one hour was lost.
- **The setup adapts to the project** (the owner's idea, 2027-01-02). The recipe gives principles and
  starting values. What a project learns about its own way of working goes into the setup of the
  train, under "How we work here", and the next train starts from it. The skill stays as it is. The
  README shows the setup in a picture.
- **An executor cleans up only what it started, by name.** In T1 one executor left containers running,
  and another one ran a cleanup command for the whole machine.
- **The slow checks run twice:** before the first review round and on the final commit. In T1 five
  reviewers read code on which the slow tests could not start, and about one hour was lost.
- **An early look at a hard part.** The brief can end the executor's turn after the design or after the
  first part. In T1 this found five blockers on paper, and one in the code that all tests had passed.
- **The planner merges exactly the commit that it checked.** In T1 a later commit was merged once without
  a check.
- **How to tell a hang from a long wait.** A command that is open and has no running process hangs. In T1
  three such commands cost about 90 minutes, and a watcher that looked only at the silence was wrong twice.

## 0.3.0 — 2027-01-01

The first release. The recipe is still a prototype: it has not been used on a train yet.

- The personas give a goal and a reason, not a list of checks. The list of about ten things to look
  at, added earlier on the same day, is replaced by two or three sentences on what matters and why,
  and by a few examples that are marked "examples, not a limit". The reason: the current guidance of
  the model's maker says that a list of checks for work that needs judgment makes the result worse,
  and the best review prompts of other projects say what a finding is and little about where to
  look.
- A persona is the main direction of a reviewer, and no longer the only one. A reviewer reports a
  serious problem outside its direction in one line.
- The reviewer brief says what a finding is: something that the author would fix if they knew it,
  and that this work caused. Each finding has a confidence. The limit
  of seven findings is removed: a reviewer reports every finding, and the executor and the planner
  filter after it.
- Not tested yet: the owner decided that the three forms of a persona (the role and the question
  only, the list of checks, the goal with examples) are compared on a pull request with planted
  problems when the first project is built with the recipe.
- After a review of the whole recipe by an agent of another vendor:
  - the reviewer brief now says what each severity and each confidence means, because a reviewer
    sees only its brief;
  - a thing that a reviewer suspects and could not prove is a finding with the confidence `low`;
  - notes (a serious problem outside the direction, a problem that was there before) have their own
    place after the findings, and the executor names the serious ones to the planner;
  - the slow checks run once, after the last review round, on the final code;
  - round 2 also reports a new major, and a reviewer may insist on a refused finding once;
  - every reviewer whose persona has a "Run" part gets its own copy of the branch;
  - the executor passes to its reviewers the paths and commands that they need;
  - the review without a remote repository says who writes the review file;
  - the observer never copies a secret into its report;
  - small points: the label of the index issue, the limits in the wake-up prompt, the place of the
    transcripts in the setup, one spelling of "Kia Context".
- `REFERENCES.md` lists the sources, and the README links to it.
- A release is a branch `release/v<version>`, a tag `v<version>` and a release on GitHub.

## 0.2.0 — 2027-01-01

Not released. The state of the repository at commit `7c17e7d`, after the owner's decisions of that
day. The list of 0.1.0 describes the first draft; these points replace parts of it.

- The free agent is named **observer**. It is the only third party, and it changes no file.
- A reviewer is an ordinary subagent with a **persona**: a short system prompt in its own file. There
  are 12 persona files to start with, and the set grows over time through proposals. They replace the
  17 lenses.
- **The planner chooses the reviewers of each pull request.** No persona is fixed.
- Each train has one **index issue** on GitHub: the map, the rules and the channel between the agents
  of several developers. The state of a train lives there. The state file
  `kia-context/logs/TRAINS.md` of the first draft, which the owner had not approved, is removed.
- One quick milestone is not a train: no setup document and no index issue.
- A second picture shows the hierarchy of a train, and the picture of the loop has less text.
- The planner also decides the number of reviewers: normally 1 to 5, and more than 5 only when the
  human asks or when it is absolutely necessary. Many reviews make the work slow.
- The README lists the personas in a table with a link to each prompt.
- The words: the three ways to build (solo, one lane, several lanes) are **strategies**. Work with
  one developer or with several is a **mode**: single-developer or multi-developer. "Setup" means
  only the approved plan of a train.
- One milestone has one pull request. Two milestones share one only when both are small and cannot
  be tested apart. A whole lane never goes into one pull request.
- Slow checks, such as end-to-end tests, run once for each pull request, before the merge, and not
  on every push.
- Kia Context stays required. The README ends with a section on it.
- The executor and the reviewers may be agents of another vendor when the human asks for it, started
  from the command line with the same brief.
- The persona files are generic: they speak of "the work", not of a pull request, so they can be
  used for other reviews too. The UI/UX reviewer no longer checks the work against
  `kia-context/specs/DESIGN.md`, so that a new design can be tried.
- Every agent may use any skill that the developer has installed and that fits its task. The recipe
  names no skill and needs none.
- The personas have more detail: about ten concrete things to look at in each, where there were four
  or five. Each says more exactly what it leaves to which other persona. A review by a second agent
  found all of them too thin for a small model.
- Two new personas: performance engineer and API designer. There are 14 now.
- The personas name no file of the project and no file of Kia Context. The planner puts the paths
  into the reviewer brief. So a change of the layout of Kia Context does not break a persona.
- `improving.md` says that the recipe and Kia Context are checked against each other from time to
  time.
- README: Install and Use come first, and a new Support section lists the tools. Claude Code is
  supported; Codex and Antigravity are not checked yet.
- New pictures: the two modes, and the human and the agent between Kia Context and kia-recipe. The
  hierarchy picture shows one pull request for each milestone.

## 0.1.0 — 2026-12-31

Not released.

The first prototype, written from the owner's way of working and from the sources in
`skills/kia-recipe/references/evidence.md`. Not yet used on a train.

- The words: train, milestone, lane, setup, round.
- Five roles: human, planner, executor, reviewers, principal.
- Three setups: solo (the default), one lane, several lanes.
- The setup is approved by the human before a train starts.
- The loop, the planner's check before a merge, and the stops.
- 17 reviewer lenses, and the form of a new lens.
- The wake-up prompt and the state file `kia-context/logs/TRAINS.md`.
- Sessions: reuse, start fresh, fork, retire.
- The planner proposes improvements and never edits the recipe.

**Corrected on 2026-12-31, on the owner's instruction, before any approval.** The first draft cut a
milestone into smaller units of work, each with its own pull request. That was wrong, and it is
removed. The unit is the milestone: it is built as a whole, with one pull request, one review and
one report, and it is never split. More than one whole milestone may share a pull request. A milestone
that is too large for one pull request is planned again with the human.

**Decided by the owner late on 2026-12-31.**

- The license is MIT.
- There are three parties and no more: the planner, the executor, and one observer (named
  "principal" in this draft). The observer changes no file. The planner decides what is done about
  each of its points: it tells the executor of that lane, or it does the fix itself.
- Work of several developers on one repository, with an index, belongs to this recipe and not to
  Kia Context, which holds context only. That part was written on 2027-01-01 (below).
