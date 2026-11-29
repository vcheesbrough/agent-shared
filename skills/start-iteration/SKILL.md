---
name: start-iteration
description: Start a bored card as its own iteration - move the card to In Progress, work out the iteration number (MAJOR.MINOR, the highest existing minor + 1), claim it on the card heading, create the iteration's feature branch locally, and set the manifest to X.Y.0
---

# start-iteration

Use this when the user says to **start / pick up / implement** a bored card
(e.g. "start #142", "implement this card"). It takes a card from TODO to work in
progress. Do **not** run it for a card that should stay in TODO — while a card
is TODO it is spec only; refining it is `update_card`, not this skill.

**An iteration number is the `MAJOR.MINOR` it produces** (baseline §2).
*Iteration 3.1* ships as `3.1.x`. **A card is its own iteration** unless the
user has explicitly told you to combine cards; each iteration has **one
branch** and one PR, and none is stacked on another. Production does not
decide the number.

## Steps

1. **Resolve the card.** Use bored MCP: `get_card_by_number` for `#N`, or
   `list_cards` on the repo's board. Confirm it is the card to start.

2. **Move it to In Progress.** `list_columns` for the board → `move_card` into
   the In Progress column.

3. **Work out the iteration.** Never from a card number or a count of cards:
   1. **Existing** — `git fetch`, then the highest of: the manifest on
      `origin/<trunk>`; any remote `feat/X.Y-*` branch
      (`git ls-remote --heads origin 'feat/*'`); and the `Iteration X.Y`
      heading of any card not in Done (`list_cards`). A product with none has
      no existing iteration: its first is `0.1`.
   2. **This iteration** is existing `MAJOR.(MINOR + 1)`, merged or released
      or not.
   3. **A new major** (`X.0`) only when the user has decided on one — the MVP
      (`1.0`), or a breaking change. The minor resets to `0`.
   4. **Combined cards.** Only when the user has said to combine cards: the
      first card started works out the number; the others take that same
      number and branch.

4. **Claim it on the card.** `update_card` at once, so the card records:
   - the first `#` heading as `# Iteration X.Y — <description>` (one prefix;
     keep the descriptive title after the em dash);
   - **Branch:** `feat/X.Y-<card>-<short-slug>`;
   - **Version:** `X.Y`, once a version file exists.

5. **Reconcile the card with the source tree.** Compare the card body to the
   current repo; replan if scope or facts drifted.

6. **Create the branch** `feat/X.Y-<card>-<short-slug>` from the repo's
   **trunk** (`main` or `master` — detect it, don't assume), locally. Never
   branch from another feature branch. **Do not push it yet**: an empty branch
   only triggers a pointless build. It is first pushed with its first real
   commit.

7. **Set the workspace version** (when a version file exists): set the
   manifest to `X.Y.0` on the branch. A combined iteration sets it once.
   Patch stays `0`; in repos on the release plugin builds claim the patch and
   the first deploy writes the tag, so never bump it or tag by hand
   (`release-flow` skill). Numbers are never reused.

## While it waits, and when it ends

- **A lower iteration is still open:** your PR waits, green. When it merges,
  merge trunk into your branch (never rebase); the version line conflicts, so
  keep your own `X.Y.0`, regenerate the lockfile and re-run CI (baseline §2).
- **Cancelling** happens only when the user says so: delete the branch, close
  the PR, and make a commit to trunk setting the manifest to `X.Y.0` with a
  message saying the iteration was cancelled and why, in its place in the
  merge order. Move the card to Done, keeping its heading. The number is
  consumed.

Now implement against the card's acceptance criteria, scoped to this card.

## After this skill: you are unattended

Moving the card to In Progress (step 2) is the consent boundary. From here to a
finished PR you **do not stop to ask**: implement, commit, push, `gh pr create`
(title `Iteration X.Y — <description> (#<card>)`), watch CI (`ci-watch`), fix
and re-push until green — all without further approval, per baseline §3.

Two things still belong to the user, and only two:

- **Every review comment.** Once the PR is open, `pr-review-loop` Part B
  presents each unresolved thread one at a time and the user decides it. Do not
  self-triage.
- **The merge.** Never merge, squash-merge or enable auto-merge. Finish by
  reporting *"PR #N is green and ready to merge"*, or, when a lower iteration
  is still open, *"PR #N is green; merge after PR #M"*; the user merges, and
  only then does the card move to Done.

When the user has explicitly asked for an autonomous run, the
`autonomous-run` skill lifts both for the cards in that run; it calls this
skill's steps 1–5 itself.

If the card's scope turns out to be wrong mid-iteration, that is still worth
raising — unattended means "don't ask permission for the mechanics", not "don't
speak up".

## Repo overrides

Some repos override this convention — e.g. an **operations repo** may name
branches after the card (`feat/<slug>`) with **no** iteration or version.
Check the repo's `AGENTS.md`: if it overrides baseline §2, follow the repo, not
this skill.

## Repo-specific bits

The board slug/URL comes from the repo's own `AGENTS.md`. Find the version file
by looking at the repo (`Cargo.toml`, `pyproject.toml`, a Go `Version`
constant); a repo does not need to say where it is.
