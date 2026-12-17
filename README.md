# av-swe

An [Agent Skill](https://agentskills.io) for managing a large-scale software engineering project
as a versioned, ordered, dependency-aware task plan — executed one sprint at a time through a
`backlog -> in_progress -> blocked -> done` state machine, with an auditable trail and `PLAN.md`
as the single source of truth.

The real source code is always present and in scope: specs and tasks reference it directly, and
every task is gated on your project's actual build/typecheck/lint/test commands — never a guess.

![AV-SWE end-to-end process: grilling, scoping, planning, the implementation task state machine, recovery, sprint verification, and final delivery.](docs/av-swe-process.png)

## Install

```bash
npx skills add avatsaev/av-swe-skill
```

This uses the official [`skills`](https://www.npmjs.com/package/skills) CLI (the native agent-skills
package manager, maintained by Vercel), which auto-detects your coding agent (Claude Code, Cursor,
Codex, Gemini CLI, and 70+ others) and installs the skill into its skills directory.

```bash
# Install globally, available across all projects
npx skills add avatsaev/av-swe-skill -g

# Install to a specific agent
npx skills add avatsaev/av-swe-skill -a claude-code
```

The skill is also published to the npm registry as [`av-swe`](https://www.npmjs.com/package/av-swe)
for registry-based tooling such as [`skillpm`](https://skillpm.dev):

```bash
npx skillpm install av-swe
```

## What it does

Nine operations, driven from a plan root (default `<project-root>/swe/`):

| Op | Effect |
|----|--------|
| `grill` | Interrogate a rough feature idea back-and-forth into a decided brief before scoping |
| `scope` | Capture requirements and current architecture into spec docs |
| `plan` | Derive an ordered sprint + task plan from specs/source |
| `tension-release` | Optional, any time before `implement`: cut choices that cost more than they give from the brief, specs and backlog tasks |
| `implement` | Execute one or more sprints through the state machine — independent tasks in parallel, dependent tasks in order — gated on build + test |
| `status` | Report plan health: open/in_progress/blocked/done, next sprint, gaps |
| `validate` | Check plan integrity (ordering, deps, coverage, ids) |
| `block` / `unblock` | Move a task to/from the blocked state |
| `configure` | Inspect or set project conventions |

Only `implement` writes source code — the rest produce or mutate planning artifacts.

```mermaid
stateDiagram-v2
    [*] --> backlog
    backlog --> in_progress: pick up next task
    in_progress --> done: build + tests pass
    in_progress --> blocked: av-swe block
    blocked --> backlog: av-swe unblock
    blocked --> in_progress: av-swe unblock (resumable)
    done --> [*]
```

## See it work


### `grill` — turn a rough idea into a defined feature

Interrogates a rough feature idea, back and forth with the engineer, into a decided brief that `scope` can turn into a spec without guessing. It asks and records; it never writes specs, plans or source.

1. **Recon first**: reads the parts of the codebase the idea touches before the first question, so questions are grounded in what exists.
2. **Rounds**: one theme per round (problem and outcome, scope boundary, happy path, data and state, integration points, edge cases and failure modes, non-functional constraints, acceptance), 3–5 questions each. Each question carries the agent's recommendation and the tradeoff, and the agent proposes concrete edge cases rather than asking for them.
3. **Records every answer in the brief in the same round**, so a grill survives a session boundary and another agent can resume it. An unknown becomes a `TODO(verify)` with an owner, never a made-up default, and a skipped question is logged as deferred.
4. **Challenges contradictions** with earlier decisions or the codebase instead of accepting them.
5. **Converges** when the exit criteria hold: required sections filled, every edge-case area covered, no blocking question open, and the engineer has confirmed. Only then is the brief marked `Status: grilled`.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/anatomy/svg/grill-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/anatomy/svg/grill-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/anatomy/svg/grill-dark.svg">
  <img alt="Animation of grill: the codebase is read, then eight rounds of questions are answered and recorded in the brief, a contradiction is resolved, four exit checks pass and the brief is marked grilled." src="docs/anatomy/svg/grill-light.svg">
</picture>

### `scope` — capture what to build

Writes the requirements and architecture down as spec documents under `swe/specs/`, before planning. It works on an existing codebase, a greenfield idea, or a grilled feature brief (whose decisions are used as the requirements, not re-asked).

1. **Recon**: reads manifests, entry points, directory map, dependencies and data model, plus any `Status: grilled` brief. An unfinished brief is not specced from.
2. **Writes `overview.md`**: purpose, stack, architecture, module map, data model, integrations, how to build, run and test, and an index of every sub-spec.
3. **Writes sub-specs** (`features/<name>.md`, `architecture/<concern>.md`): purpose, public contract, behavior in pseudocode, error handling, edge cases, dependencies and acceptance criteria that later tasks can test against.
4. **Cross-links and verifies**: the index lists every file created, and any verbatim source is stripped.

Specs describe behavior and contracts, not pasted source. Anything unclear is marked `TODO(verify)` and collected in `overview.md` instead of guessed.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/anatomy/svg/scope-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/anatomy/svg/scope-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/anatomy/svg/scope-dark.svg">
  <img alt="Animation of scope: three code modules and a grilled brief are read in turn and each becomes a spec, one index line is added to the overview after each, and one unclear edge is flagged TODO(verify)." src="docs/anatomy/svg/scope-light.svg">
</picture>

### `plan` — derive the sprint and task plan

Turns the specs (and the existing source) into an ordered plan: `swe/PLAN.md` plus one task file per task under `swe/sprints/`. It only plans and never implements.

1. **Reads** `specs/overview.md`, every feature and architecture spec, and enough source to write accurate references, noting each spec's dependencies and acceptance criteria.
2. **Orders the work bottom-up**: foundation, then cross-cutting architecture, then features in dependency order, then integration and hardening. A task never depends on something not yet built.
3. **Groups tasks into sprints** of typically 3–8, each leaving the system buildable and testable. Sprint 001 establishes the runnable skeleton, so every later task can be validated.
4. **Writes the tasks**: each one small and atomic, testable, linked to the exact spec sections and source files it touches, self-contained, and listing every prerequisite by task id, since `implement` runs tasks with no dependency between them in parallel.
5. **Writes `PLAN.md` and verifies it**: every spec is covered by at least one task, no task depends on a later one, every sprint has its four state folders (each with a `.gitkeep`), and ids are unique and ordered.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/anatomy/svg/plan-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/anatomy/svg/plan-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/anatomy/svg/plan-dark.svg">
  <img alt="Animation of plan: nine tasks are cut from five specs and placed into three sprints in dependency order, each adding a row to PLAN.md, then the plan is verified." src="docs/anatomy/svg/plan-light.svg">
</picture>

### `tension-release` — cut what costs more than it gives

An optional pass that removes choices which complicate the design for little benefit, before they are built. It runs after `grill`, after `scope` or after `plan`, and rewrites whichever of the brief, the specs and the backlog tasks exist. It never touches source, and it leaves alone anything already in `in_progress/`, `blocked/` or `done/`.

1. **Reads** the brief's decisions, the specs, the plan and enough source to know what already exists.
2. **Lists candidates**: conveniences with a short workaround, second ways to do the same thing, guards for rare situations, needs nobody has yet, options and settings, choices that pull in another component or an unproven assumption, and new machinery where an existing mechanism would serve. Each comes with its cost counted in the artifacts (tasks, components touched, new contracts, open `TODO(verify)`), what replaces it, what is given up, and a recommendation to cut or keep.
3. **Asks**: one question per candidate, in one round. The engineer decides every cut. Correctness, data safety, security and the build and test gates are never candidates.
4. **Applies the cuts upstream first**: the brief gets a new decision per cut (the old rows stay, marked superseded) and lists the cut as deferred; the specs are rewritten to describe the feature after the cuts; backlog tasks are deleted, merged or rewritten, and `PLAN.md` is updated and its version bumped.
5. **Follows the knock-ons**: machinery that only served a cut goes with it and is reported; anything that would change behavior beyond a decided cut goes back to the engineer.
6. **Verifies and reports**: no spec or task still asks for something that was cut, the plan passes the `validate` checks, and the report shows each cut with its replacement and what is given up, plus before and after counts.

A cut is deferred, not erased: it is recorded with what replaces it, so it can come back later without a redesign.

### `implement` — run sprints

Executes one sprint, or several (`implement 001-008`), and runs as much of the work in parallel as the plan allows. It reads every task's `Depends on` and schedules the work in waves:

- Tasks that don't depend on each other and don't write the same files run at the same time, one subagent each.
- Tasks linked by a dependency run in order: a task starts only when everything it depends on is in `done/`.
- In a multi-sprint run, a later sprint's task starts as soon as its dependencies are done, without waiting for the earlier sprints to finish.
- Without subagents, or with `parallelSprints: false`, the same schedule runs one task at a time.
- With `isolation: "worktree"`, each parallel task is built in its own git worktree and branch, then squash-merged back as one commit per task. A subagent never builds against a sibling's half-written change, and a blocked task's unfinished work stays on its branch. In this mode `implement` commits (it never pushes) and needs the plan and working tree committed before it starts; by default subagents share the working tree and nothing is committed. A shared-mode run that would have qualified says so in its report.

Every task goes through the same five steps:

1. **Claim**: every task it depends on is confirmed to be in `done/`, then it moves from `backlog/` to `in_progress/`.
2. **Read**: the task, the spec sections it references and the source files it touches.
3. **Implement**: in the real source, scoped to that task only.
4. **Build and test**: the task is done only when the build, the configured typecheck/lint gates, the tests and every acceptance criterion pass. The agent runs the actual commands and records the results.
5. **Complete**: a summary is written (what was built, files changed, commands and results) and the task moves to `done/`.

In a parallel wave the orchestrating agent claims the tasks and is the only one to touch the plan folder, each subagent implements one task, and a full build and test run on the combined tree gates the whole wave before anything moves to `done/`.

If a task can't go green after reasonable effort it stays in `in_progress/` with a `## Blocker` note and the run stops, because a half-finished task is not a base to build on. Every sprint finishes on a full green build and test run.

The animation follows the sequential path.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/anatomy/svg/implement-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/anatomy/svg/implement-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/anatomy/svg/implement-dark.svg">
  <img alt="Animation of implement: three tasks go through claim, understand, implement and test in turn. One fails its tests and is fixed before all four checks pass and it moves to done with a summary." src="docs/anatomy/svg/implement-light.svg">
</picture>

<details>
<summary>How the animations are made</summary>

Each op has a script in [`docs/anatomy/`](docs/anatomy) that builds an interactive page with the `anatomy`
agent skill's isometric kit (hover to scrub, arrow keys to step, space to pause; open the `.html` locally).
`export-svg.mjs` then steps each page's own timeline in headless Chrome and writes the animated SVGs, so
the drawing, the counts and the readouts all come from one model.

```bash
node docs/anatomy/grill.mjs            # also scope.mjs, plan.mjs, implement.mjs -> <op>.html, <op>-light.html
node docs/anatomy/export-svg.mjs       # -> docs/anatomy/svg/<op>-<dark|light>[-still].svg
```

It needs a Node with a global `WebSocket` (22+; tested on 24), a Chrome or Chromium (`CHROME_PATH`) and the
`anatomy` skill (`~/.agents/skills/anatomy`, or set `ANATOMY_DIR`).

</details>

## The plan is documentation — built for agent handoff

Every artifact av-swe produces is durable, self-describing markdown on disk. That makes the plan
root a **shared memory** for agents: a fresh agent — different session, different model, zero
conversation history — can open `swe/` and reconstruct the full state of the project: what's being
built and why (`specs/`), in what order and how far along (`PLAN.md` + folder positions), and
exactly what happened on every finished task (`sprints/*/done/*-summary.md`).

```mermaid
flowchart LR
    G["swe/grills/*.md<br/><i>decisions, edge cases,<br/>integration points</i>"] --> S["swe/specs/*.md<br/><i>what & why</i>"]
    S --> P["PLAN.md<br/><i>order, deps, coverage,<br/>Version + Updated</i>"]
    P --> T["sprints/sprint-NNN/backlog/task-NNN-*.md<br/><i>scope, depends-on,<br/>verification plan</i>"]
    T --> SRC["source + tests<br/><i>the actual change</i>"]
    SRC --> SUM["sprints/*/done/task-NNN-summary.md<br/><i>files changed, spec mapping,<br/>real build/test output, timestamp</i>"]
    SUM -.->|"traces back to"| S
```

Concretely, the traceability chain works in both directions:

- **Forward** — every spec section maps to at least one task (`PLAN.md` has an explicit coverage
  table), every task names what it covers and depends on, and every completed task leaves a summary
  mapping the implementation back to those spec sections.
- **Backward** — given any source change, its task summary tells a future agent *why* it exists,
  which spec drove it, and the actual commands + outputs that proved it worked.

The **timeline** is equally legible without any external tracker:

- A task's physical folder (`backlog/` → `in_progress/` → `blocked/` → `done/`) *is* its state — no
  stale status fields to trust.
- Each summary carries a completion timestamp; `PLAN.md` carries a version and last-updated date.
- Blocked tasks record *why* they're blocked, so the next agent doesn't rediscover the blocker.
- Everything is plain files, so `git log` over `swe/` gives the full development history for free.

In practice this means agents can hand off mid-project with no briefing: `av-swe status` answers
"where are we", the next backlog task answers "what do I do", and the summaries answer "what did the
agents before me do, and did it actually work".

## Usage

Once installed, the skill activates automatically when your prompt matches its description (planning
a large project, breaking work into sprints, running a sprint, checking status). You can also invoke
an op directly by name — `av-swe <op> [args]`.

### Grill a rough idea

```
> av-swe grill "let users export their order history as CSV"
```

Runs a themed back-and-forth — problem & outcome, scope boundary, happy path, data & state,
integration points, edge cases & failure modes, non-functional constraints, acceptance — one theme
per round, 3–5 questions per round, each with the agent's recommendation and concrete options. The
agent reads the real codebase first so questions and edge cases are grounded in what exists
("orders are soft-deleted via `deleted_at` — include them in the export?"), and every answer lands
in the brief the same round, so a grill can be resumed in a later session with
`av-swe grill <name>`:

```
swe/grills/
  export-order-history-csv.md     # Status: grilling → grilled
```

A `grilled` brief is primary input to `scope`; unknowns become `TODO(verify)` with an owner, never
silent defaults.

### Bootstrap a new plan

```
> av-swe scope
```

Reads the existing codebase, any grilled briefs, and your stated requirements, and writes spec docs:

```
swe/specs/
  overview.md
  features/checkout.md
  architecture/persistence.md
```

```
> av-swe plan
```

Derives an ordered sprint/task breakdown from the specs (or straight from source if `scope` was
skipped):

```
swe/
  PLAN.md
  sprints/
    sprint-001-foundation/
      backlog/task-001-scaffold-schema.md
      backlog/task-002-wire-migrations.md
      in_progress/.gitkeep
      blocked/.gitkeep
      done/.gitkeep
```

### Release the tension (optional)

```
> av-swe tension-release export-order-history-csv
```

Run it once something is decided and before it is built: after `grill`, `scope` or `plan`. The agent
proposes cuts with a recommendation each, you choose, and it rewrites every planning artifact that
exists so far to match. Without an argument it covers everything not yet implemented.

```
Cut                  Replaced by                               Given up
XLSX output          CSV only                                  native spreadsheet formatting
Scheduled exports    the caller's own cron calls the endpoint  a schedule kept by the app
Column picker        a fixed column set                        per-user column choice

Went with them: the `export_schedules` table, the XLSX library, one TODO(verify)
Tasks 12 → 8 · components touched 4 → 2 · open TODO(verify) 2 → 1
```

The cuts are listed as deferred in the brief, with what replaces each, so they can come back later.

### Run a sprint

```
> av-swe implement sprints/sprint-001-foundation
> av-swe implement 001-008
```

Takes each task through `backlog -> in_progress -> done`, gated on the project's real
build/typecheck/lint/test commands. Tasks that don't depend on each other run in parallel, one
subagent each, when the agent harness has subagents; tasks linked by `Depends on` run in order. A
range schedules all of its sprints together, so independent tasks from different sprints run side
by side. Never marks a task done with a failing build; a stuck task stays in `in_progress/` with a
`## Blocker` section instead of being skipped. Writes a
`sprints/<sprint>/done/task-NNN-*-summary.md` audit trail per completed task. Omit the sprint
argument to auto-pick the lowest-numbered sprint that still has backlog tasks.

### Check progress

```
> av-swe status
```

```
sprints/sprint-001-foundation: goal "stand up persistence layer"
  backlog: 3   in_progress: 1   blocked: 0   done: 4
Next sprint to run: sprints/sprint-001-foundation
in_progress: task-005-add-index-migration
```

```
> av-swe validate
```

Checks sprint/task ordering, dependency direction, id uniqueness, and spec coverage; run before
`implement` to catch a mis-planned dependency early.

### Handle a blocker

```
> av-swe block sprints/sprint-001-foundation/task-005-add-index-migration "waiting on staging DB credentials"
> av-swe unblock sprints/sprint-001-foundation/task-005-add-index-migration
```

`block` moves the task to `blocked/` and records why; `unblock` moves it back to `backlog/` (or
`in_progress/` if it can resume immediately).

### Adjust conventions

```
> av-swe configure
```

Inspects or edits `swe/av-swe.config.json` — plan root, sprints directory,
build/typecheck/lint/test commands, skipped gates, parallel-sprint execution, worktree isolation.
Every field defaults sanely; a missing file means "use the project's standard commands."

## When to use it

Use this skill when you want to turn a rough feature idea into a decided definition before specing
it; plan a large project, feature set, migration, or refactor; break a
large body of work into sprints and small atomic tasks; strip an over-engineered design or plan
down before it is built; execute a planned chunk of work with
confidence it actually builds and verifies; or ask "where are we", "what's next", "is the plan
consistent".

See [`skills/av-swe/SKILL.md`](skills/av-swe/SKILL.md) for the full operation index, and
`skills/av-swe/ops/*.md` / `skills/av-swe/conventions/*.md` for the full procedures.

## License

MIT
