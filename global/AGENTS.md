# AGENTS.md — Canonical Cross-Repo Baseline

> This file is the **canonical, cross-repo baseline** for AI agents on this
> machine. It is the single source of truth for working rules that apply to
> **every** repo, imported by both **Codex** (`~/.codex/AGENTS.md`) and
> **Claude Code** (`~/.claude/CLAUDE.md`) via symlinks into this repo. Edit it
> here; every tool picks up the change.
>
> **Precedence:** a repository's own `AGENTS.md` is the source of truth for that
> repo and **overrides or extends** this baseline. Where a repo is silent, this
> baseline applies. In a repo, a `CLAUDE.md` should be a one-line pointer to
> that repo's `AGENTS.md`, not a parallel copy of rules. Repo overrides are the
> exception, not the habit: see §11 for where a new or changed rule goes.
>
> These rules are distilled from the working-rules layer shared by the
> `bored`, `sovereign-config`, and `v-note` repos (and, where applicable, the
> `mini-config` homelab repo). Repo-specific mechanics — iteration
> overrides, board slugs, launcher scripts, deploy/smoke-test commands — stay
> in the individual repos, not here.

---

## 1. Kanban task queue (bored)

When a repo uses **bored** Kanban cards as its task queue:

- **One card at a time** unless the user explicitly says otherwise. No parallel
  cards, no stacking work.
- **Use bored MCP for all board/column/card reads and writes** (`list_boards`,
  `list_columns`, `list_cards`, `get_card_by_number`, `create_card`,
  `update_card`, `move_card`,  `link_cards`, `unlink_cards`, …). **Do not** hit the bored HTTP API with `curl`
  or ad-hoc clients unless MCP is broken — then say so once, fall back
  minimally, and still obey these rules.
- **Default endpoint** `https://bored.desync.link`, scope `bored:prod:access`,
  unless the user instructs otherwise.
- **Move to In Progress** when you pick a card up; **move to Done** only after
  its PR is merged.
- **Keep the card aligned with reality:** compare the card body to the current
  source tree, replan if scope drifted, and `update_card` so acceptance, files,
  and out-of-scope notes stay accurate.
- **Cards have no separate title field** — the board shows the first markdown
  `#` heading in the body. The `Iteration X.Y` heading convention (§2) applies
  to that first heading.
- **Cards have after and before links** these define ordering / dependencies, 
  they must be used to link cards together, where such dependencies exist.
- **Cards have zero or more tags** these are used to categorize cards and filter
  the board view, add or remove them from cards as needed, agents should not invent
  new tags on a board, only use those already present.

> Repo-specific: the board slug/URL lives in each repo's own `AGENTS.md`. The
> default iteration, branch and version convention is §2 below.

## 2. Iterations, branches & versioning (default)

This is the **default** convention for repos that ship versioned product code
(e.g. the Rust-app repos). A repo may **override** it — for example,
`mini-config` names branches after the card (`feat/<slug>`) with no iteration
heading or version.

> The kickoff sequence is packaged as the **`start-iteration`** skill (in
> `agent-shared/skills/`). Invoke that skill to start a card; the rules below
> are its canonical description.

- **An iteration number is the `MAJOR.MINOR` it produces.** *Iteration 3.1*
  ships as `3.1.x`. **Each card is its own iteration**, and which number it
  gets is not known until the card starts. Cards are combined only when the
  user explicitly says so; they then share one iteration, one branch and one
  PR. Every iteration has exactly one feature branch, and none is stacked on
  another.
- **The next number is the highest existing minor + 1**, on the same major.
  *Existing* means the highest of: trunk's manifest, any remote `feat/X.Y-*`
  branch, and any card not yet in Done that carries an `Iteration X.Y`
  heading — merged or not, released or not. A new major (`X.0`) happens only
  when the user says so (the MVP, or a breaking change); the minor resets to
  `0`. A product's first iteration is `0.1`, and the MVP is `1.0`. A number is
  never derived from a card number or a count of cards.
- **The number is claimed on the card**, the moment it is decided: the first
  heading becomes `# Iteration X.Y — <description>`. The branch is created
  locally and first pushed with its first real commit. **Never push an empty
  branch**: it only triggers a pointless build.
- **Iterations merge in number order.** If a lower iteration is still open,
  your PR waits, green. When the lower one merges, merge trunk into your
  branch (never rebase); the version line will conflict, so keep your own
  `X.Y.0`, regenerate the lockfile, and re-run CI.
- **Releasing to production is separate and optional.** It never changes the
  numbers. Only a merged iteration can be released, and a release ships trunk
  as it stands. Read what production runs from the product itself (its
  version endpoint); a git tag proves only that some deploy happened.
- **A cancelled number is never reused.** The user directs a cancellation: the
  branch is deleted, its PR closed, and a commit to trunk (in its place in the
  merge order) sets the manifest to that `X.Y.0` with a message saying the
  iteration was cancelled and why. The card keeps its heading and moves to
  Done. A cancellation commit never counts as reaching a milestone.
- **On In Progress**, `update_card` so:
  1. the first `#` heading becomes `# Iteration X.Y — <description>` (one
     prefix, keep the descriptive title after the em dash);
  2. the body records **Branch:** `feat/X.Y-<card>-<short-slug>` (from trunk);
  3. the body records the **Version** `X.Y` once a version file exists.
- **Branch** `feat/X.Y-<card>-<short-slug>` from trunk. **PR title**
  `Iteration X.Y — <description> (#<card>)` (a combined iteration lists every
  card). Never branch from another feature branch.
- **Versioning — major signals the MVP milestone:**
  - **Pre-MVP** (`0.x.x`, before the MVP lands on trunk): iterations `0.1`,
    `0.2`, … A product may run in production on a `0.x` version.
  - **MVP:** the MVP-completion card is iteration `1.0`, and the manifest says
    `1.0.0` on it. When it merges, the first deploy of that build writes its
    tag (never tag by hand). A production release of it is likely but not
    required. **Observability is part of that bar** — a product does not reach
    the MVP until it meets §1 of the `observability` skill (§10), unless the
    product's own `AGENTS.md` explicitly opts out of that gate. Pre-MVP
    iterations may leave parts of it unbuilt; the MVP-completion card may not.
  - **Post-MVP:** every iteration after `1.0`, `1.1`, `1.2`, …
  - **Patch `P`** is not set by hand. The manifest carries `MAJOR.MINOR.0`; in
    repos on the release plugin each build claims the next patch on its line,
    and the first deploy writes the git tag (`release-flow` skill, §10).
- **Todo / backlog cards carry a plain descriptive heading only** — no
  `Iteration X.Y`, no branch, no version in the body until the card starts.

## 3. Branching & git safety

- Prefer **trunk-based flow:** create a feature branch from the repo's trunk,
  open a PR, merge back. **One branch per unit of work.**
- **"Trunk" = whichever default branch the repo actually uses** — it may be
  `main` or `master`, and it differs between repos. Determine it from the repo
  (e.g. `git symbolic-ref refs/remotes/origin/HEAD`) rather than assuming one;
  "from trunk" throughout this file means that branch.
- **Never stack branches** — always branch from trunk, never from another
  feature branch.
- **Once an iteration is under way, commit, push and open the PR unattended.**
  The moment a card moves to In Progress (§2 / the `start-iteration` skill) you
  have standing consent to commit, push and `gh pr create` for that iteration —
  including the fix commits that turn CI green (§4) — without asking again. Work
  the card through to a PR that is green and ready to merge, then stop and say
  so. Do not pause for permission at each commit; do not ask whether to open the
  PR.
- **Merging is always the user's decision.** Never merge, squash-merge, rebase-
  merge or enable auto-merge, and never close a PR as a substitute for merging
  it. "Iteration done" means *"PR #N is green and ready to merge"* — the user
  merges, and only then does the card move to Done (§1). Iterations merge in
  number order (§2): when a lower iteration is still open, say *"PR #N is
  green; merge after PR #M"* instead. The only closing of a PR that is not a
  merge is a cancellation the user directs (§2).
- **Exception — an explicit autonomous run.** When the user explicitly asks for
  autonomous / unattended work, the **`autonomous-run`** skill (in
  `agent-shared/skills/`) lifts the two user gates for the cards named in that
  run only: you take your recommended option on each review thread and merge a
  PR once it meets that skill's merge bar. Never infer it; consent ends with
  the run.
- **Outside an active iteration, ask first.** Before the card is In Progress,
  and in any repo or task not running as an iteration, do not commit or push
  unless the user explicitly asks.
- **Autonomy stops at the review loop.** It covers getting the PR open and
  green, not the review threads on it: the user still decides every comment
  one at a time, and those decisions are the commit consent for that batch
  (§5).
- **Never** force-push to `main`/`master`; avoid destructive git
  (`reset --hard`, `push --force`, history rewrites) unless the user explicitly
  requests it.
- **Never** update git config, and **never** skip hooks (`--no-verify`) unless
  explicitly told to.
- Do not revert or discard unrelated user changes; keep the worktree scoped to
  the task at hand.

## 4. CI after every push

> This procedure is packaged as the **`ci-watch`** skill (in
> `agent-shared/skills/`). Invoke that skill to run it; the steps below are its
> canonical description.

When a repo has CI and a commit is pushed (or the user asks to verify CI):

- **Monitor every pipeline that commit triggers through to completion.** Do not
  stop at the first status check and **never report a pending pipeline as the
  final result.**
- **Default CI is Woodpecker.** Most repos run **Woodpecker CI** — monitor the
  Woodpecker pipeline for that commit through to completion, using the
  **Woodpecker MCP** when available (`get_pipeline_status`, `list_pipelines`,
  `get_logs`). Woodpecker also mirrors its result to the GitHub commit status,
  so `gh api repos/<owner>/<repo>/commits/$SHA/status --jq '.state'` is a valid
  read of the same outcome when the MCP is unavailable.
- **Only repos not on Woodpecker** rely on GitHub-native CI — for those, poll
  the GitHub commit status for the pushed SHA
  (`gh api repos/<owner>/<repo>/commits/$SHA/status --jq '.state'` → expect
  `success`).
- **On failure**, hand the logs to the **`ci-diagnose` subagent** (in
  `agent-shared/agents/`) rather than reading them yourself — a failing step can
  run to tens of thousands of lines, and it stays in your context for the rest
  of the iteration once read. It returns a short diagnosis: genuine failure vs
  infrastructure flake, failing step, root cause, and the local reproduce
  command. Relay that to the user, then reproduce the check locally, make a
  narrow fix, commit, push, and **re-monitor until green.** During an active
  iteration these fix commits need no further approval (§3).
- If neither the Woodpecker MCP nor `gh` is available, or the status stays
  `pending`, say so once and ask whether to wait/retry or use the Woodpecker UI.
  **Never invent a CI outcome.**

## 5. Pull requests: self-review, then triage

> This procedure is packaged as the **`pr-review-loop`** skill (in
> `agent-shared/skills/`). Invoke that skill to run it; the steps below are its
> canonical description.

**Open the PR yourself, unattended** (§3), then **self-review it from a clean
context.** Immediately after opening (or pushing to) a PR, hand the review to
the **`pr-self-review` subagent** (in `agent-shared/agents/`) rather than
reviewing your own diff. It
starts without the conversation that produced the branch, which is the whole
point: the author already believes the code is correct. Pass it **coordinates
only** — owner, repo, PR number, trunk — and never the design rationale. It
reviews for **correctness, security/OWASP, test coverage of the changed
behaviour, versioning, and scope**, plus whatever the repo's own `AGENTS.md`
adds, and posts the findings itself with `gh` — one inline comment per finding
on a real RIGHT-side diff line, plus a summary comment, and **no review
verdict**. Unresolved threads are what signal that work remains. Treat remote
review agents as **supplementary and unreliable**, not the primary path.

**The review converges; scope only shrinks.** The self-review is thorough once,
on the whole PR, when the PR opens. After each fix batch it runs a **delta
round** over only the commits since its last review, checking that the fixes
broke nothing and are tested. Round 3 onward runs only with the user's
go-ahead. Threads go only on lines the PR changed. A resolved decision is never
raised again. A fix is the narrowest change that resolves its thread, and
anything bigger is **deferred to a follow-up card** rather than absorbed into
the PR.

**Then run the comment loop** for every unresolved thread (yours, humans', and
bots' — treated equally):

1. Fetch unresolved threads via GraphQL (`reviewThreads` where
   `isResolved == false`).
2. **Present one comment at a time** — file/line, author, full body, your
   analysis, and concrete fix option(s) — narrowest first, a defer-to-card
   option when the fix outgrows the PR, and an explicit ignore/push-back.
   **Ask for the decision with the `AskUserQuestion` tool, one call per
   thread**, so every thread is decided through the same interface — including
   the binary ones, which are asked as a two-option question rather than a
   typed-out yes/no.
3. **The user decides every comment.** Never change code for a review comment
   without an explicit choice.
4. Apply approved changes locally and sanity-check, but **accumulate the batch**
   before committing.
5. **Reply on the PR thread** with the resolution, and resolve the thread only
   when the user picked a fix or an explicit won't-do (leave "discuss further"
   open).
6. **One commit per batch** — never one-per-comment, never a force-push. The
   resolution audit trail stays on the PR, not in back-channel chat.

**Then hand the PR back.** When every thread is resolved and CI is green, report
*"PR #N is green and ready to merge"* (or *"…; merge after PR #M"*, §3) and
stop. **You never merge** (§3) — the
merge, and the card's move to Done that follows it, are the user's.
(The one exception is an explicit autonomous run — §3, `autonomous-run` skill.)

## 6. Automated test coverage

- Add or update automated tests for the behavior each change adds or alters.
  Pre-existing green tests are **not** sufficient when the changed behavior
  isn't directly asserted.
- Put coverage at the **lowest responsible layer**, and add integration/e2e
  coverage when behavior crosses a process, protocol, auth, persistence,
  deployment, or user-visible boundary.
- **Deliver tests in the same PR** as the behavior. If coverage is genuinely
  impractical, record the uncovered behavior, the reason, and the narrowest
  manual check in the PR/card — never omit silently.

## 7. MCP discipline & secrets

- On an MCP failure, follow that integration's **documented canonical fix**
  before improvising config changes — no partial env merges, no guess-and-check
  JSON churn.
- Batch related config edits and give **one** explicit reload boundary (MCP
  reload *or* full client restart), not a restart loop.
- **Never paste secrets** from `~/.claude.json`, `~/.cursor/mcp.json`, env
  files, or any credential store into chat, logs, tool arguments, or source
  control.

---

## 8. Commit message conventions

<!-- Baseline default — a repo may override with its own convention. -->

- Prefer [Conventional Commits](https://www.conventionalcommits.org/):
  `type(scope): summary` (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`,
  `perf`).
- Imperative mood, subject under ~72 characters; explain the *why* in the body
  when it isn't self-evident.
- One commit per PR/iteration where the repo squash-merges.

## 9. General code style

<!-- Baseline default — a repo may override with its own convention. -->

- Match the surrounding code; consistency beats personal taste.
- Prefer clear names over comments; comment the *why*, not the *what*.
- Keep changes scoped to the task; handle errors explicitly.
- Run the project's configured formatter/linter before committing.
- **Send broad "where is X handled?" searches to the `Explore` subagent**, not
  to your own context. Exploration is the largest token sink in an iteration:
  it reads many files to answer one question, and every file it opens stays in
  context afterwards, pushing you toward compaction mid-card. `Explore` returns
  the conclusion and throws the file dumps away. Read files directly when you
  already know which one you need — that is a lookup, not a search.

## 10. Design knowledge

<!-- Baseline default — a repo may override with its own convention. -->

Cross-repo design decisions live in **topic skills** (in
`agent-shared/skills/`), not in this file: only a skill's one-line description
costs context until its topic comes up. **Load the matching skill before
designing or changing the thing it covers**, and treat it as the default that a
repo's own `AGENTS.md` may override.

- **`api-versioning`** — any remote API whose clients deploy separately from
  the server: version negotiation, how the server must behave, the
  shim-over-shared-implementation structure, and what forces a new version.
- **`observability`** — what a product must emit to be operable, why every
  signal leaves over OTLP to one collector, the telemetry-module structure, and
  the cardinality rules. Observability is part of the MVP bar (§2), so load it
  before designing telemetry, adding a metric/span/log field/dashboard/alert,
  or taking a product to `1.0.0`.
- **`release-flow`** — how a repo builds, versions, publishes and promotes
  container images: one build per push, a gap-free patch counter, promote
  never rebuild, the first deploy writes the git tag. Load before wiring or
  changing a build or deploy pipeline, deploying, or migrating a repo off its
  own release scripts.
- **`migrations`** — every change to state outside the image that a release
  needs (schema, stored data, external setup such as an identity-provider
  blueprint) runs in a one-shot `migrate` step from the same image before the
  server is replaced; the server verifies and never applies, privileged
  credentials reach only that step as secret files, and every migration stays
  compatible with the previous release. Load before adding or changing a
  migration or external setup a release depends on, or writing the compose
  file a product deploys with.

## 11. Where a rule lives

When a rule in a repo that uses agent-shared needs clarifying, correcting or
adding, **the rule almost always belongs in agent-shared, not in that repo.**
The aim is as little per-repo behaviour as possible: a repo says nothing about
a topic the baseline or a skill covers, and states only a genuine deviation.

- **The human decides where it goes, every time.** Never add a repo override,
  or a clarification inside a repo, on your own initiative. When you hit a
  rule that is unclear, wrong or missing, say so, recommend agent-shared
  unless the case really is unique to the repo, and ask with
  `AskUserQuestion` (agent-shared / this repo / chat).
- **Default to agent-shared.** If the change would help a second repo, or it
  restates something agent-shared already says, it goes there. Change it in
  agent-shared and delete the repo's copy.
- **A repo override is allowed only for a real deviation** the human has
  chosen: no iterations at all, a release cut by every merge, an opted-out
  observability gate. It names the baseline section it overrides and says
  nothing more.
- **Facts about the repo are not rules.** Its trunk, board slug, deploy
  targets and CI reproduce commands stay in the repo's `AGENTS.md`.

