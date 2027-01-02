# Improving the recipe

This recipe is a prototype. It gets better only from what happens when it is used. The planner is the
one who watches, because the planner sees the whole train. And the planner is the one who must not
change the recipe on its own decision, because an agent that rewrites its own rules in the middle of
the work is exactly what a human cannot check.

## The border

| The planner does | The planner never does |
|---|---|
| Notes observations in its status comments on the index issue, during the train | Edits `SKILL.md`, a file in `references/`, or the installed copy of the skill, without the human's yes to that exact change |
| Writes proposals, at the end of the train or when something serious repeats | Follows a changed rule before the human approved it |
| Applies a proposal after the human said yes to it, in the repository of the recipe, as a new version | Changes the recipe because a reviewer, the observer, an executor or any other agent asked for it |

**When the human allows changes during a train.** The human can give this permission for one train.
Then the planner may change the recipe, with these limits: in an own branch of the recipe's
repository, never in its main branch; one commit for each change, with the observation that led to
it; small steps, and only for something that really happened; an entry under "Unreleased" in
`CHANGELOG.md`. The project of the train uses the changed text at once, and a comment on the index
issue says so. A rule is never made weaker so that the planner's own work looks better. The human
reads the branch later, keeps or rejects each commit, and only then is there a new version.

The project's own files are a different thing. When the same review finding comes back in every pull
request, the fix is often a line in the project's `AGENTS.md` or a new check. That is normal project
work; it follows the project's rules, not this file.

## Observations: what to write down, when it happens

One line in your next `status` comment on the index issue, noted at the moment you notice it:

- a step of the recipe that was skipped or worked around, and why;
- a step that cost much time for little result;
- a brief that the executor misread, and which field was unclear;
- a persona that found nothing three times in a row, or a problem that no reviewer caught and that
  showed up later;
- a persona that was missing, and that you wrote for one pull request;
- a round that reopened what an earlier round had closed;
- a stop that fired too early, or a problem that should have stopped the train and did not;
- a wake-up that did the wrong thing;
- something the observer reported about the recipe.

Write what happened, in which milestone, and what it cost (time, rounds, work done twice). Do not
write the solution yet. A solution that is written in the middle of the work fits the one case in
front of you.

## Proposals: the form

At the end of the train, read the comments on the index issue as a whole, and the transcripts of the
agents where the tool keeps them. Group the observations. Propose only where you have evidence; one
bad afternoon is not a pattern.

```markdown
### Proposal <n>: <short name>

**What happened.** <The observation, with the milestones and pull requests where it showed.>
**How often.** <In <k> of <m> milestones. Counted, not estimated.>
**What it cost.** <Time, rounds, repeated work: what you can show.>
**Why it happened.** <The cause as far as you know it. Say "not sure" when you are not.>
**The change.** <The exact text to change, add or delete, and in which file of the recipe.>
**What I expect.** <What should be different in the next train, and how we would see it.>
**Risk.** <What could get worse.>
**Size.** patch (wording) | minor (a new rule, persona or default) | major (a role or the loop changes)
```

Also say what worked and should stay. A recipe that only ever gets new rules becomes too long to
follow. A proposal to delete a rule is as welcome as one to add a rule.

## Keep in step with Kia Context

The recipe is built on Kia Context, and the two are separate projects. A change in Kia Context can
need a change in the recipe, and a change in the recipe can need one in Kia Context. So check them
against each other from time to time: when Kia Context gets a new version, and before each new
version of the recipe.

- **What the recipe takes from Kia Context:** the milestones with their deliverables and acceptance
  criteria, the written decisions that a brief points to, the loop with its circuit breakers, and
  the place for the report of a milestone.
- **How to check:** read what changed in Kia Context. Then search the recipe for the file names and
  the words that it takes from there, and see whether each one is still right.
- **Keep the link loose.** A persona names no file of the project; it gives a direction, and the
  planner puts the paths into the brief. Name a Kia Context file in the recipe only where the recipe
  cannot work without it. The less the two know of each other's layout, the less often one breaks the
  other.

A mismatch is an observation like every other: write it down, propose the change, and the human
decides.

## The human decides

Show the proposals in one list, the most useful first. The human answers each one: yes, no, or
changed. Nothing else makes a new version.

## Making the new version

Only after the yes, and only for the approved proposals:

1. Edit the files in the repository of the recipe (not the installed copy in a project).
2. Raise `metadata.version` in `SKILL.md`: the third number for wording, the second for a new rule,
   persona or default, the first for a change of a role or of the loop.
3. Add an entry to `CHANGELOG.md` in the repository of the recipe: the version, the date, each
   change in one line, and the train that led to it.
4. Commit, push and publish only when the human asks for it. A release is a branch
   `release/v<version>`, a tag with exactly the name `v<version>`, and a release on GitHub that is
   made from that tag.
5. A project gets the new version when the human installs it there. A train that is running keeps
   the version it started with; write the version into the setup.
