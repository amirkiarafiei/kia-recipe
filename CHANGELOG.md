# Changelog

Each version of the recipe is approved by the owner before it is made
(`skills/kia-recipe/references/improving.md`).

## 0.1.0 — 2026-12-31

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

**Open, not approved.** The state file `kia-context/logs/TRAINS.md` that this draft uses was added
without the owner's approval. Where the state of a train lives (an index issue on GitHub, a temporary
file, or `PROGRESS.md`) is the owner's decision. Do not use this draft on a project before that.
