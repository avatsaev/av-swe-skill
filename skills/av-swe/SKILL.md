---
name: av-swe
description: "Plan and run a large software project as a dependency-aware sprint/task plan under swe/, with PLAN.md as the single source of truth and tasks moving backlog -> in_progress -> done. Ops: grill (turn a rough feature idea into a decided brief), scope (write specs), plan (derive sprints + tasks), tension-release (cut over-engineered choices from a brief, specs or plan before they are built), implement (run sprints, independent tasks in parallel, gated on build+test), status, validate, block/unblock, configure. Use to flesh out a feature idea, plan or break down a big project, simplify an over-engineered design or plan, run sprints, or check plan progress."
---

# AV-SWE — plan-driven software engineering at scale

Turns a large effort into a small, ordered, dependency-aware, verifiable task plan under a **plan
root** (default `<project-root>/swe/`) and executes it sprint by sprint. The real source is present;
tasks reference it.

**Read only the op file for the op you run.** Each op links the conventions and templates it needs
at the step that needs them; open those only when you reach that step.

| Op | Effect | Procedure |
|----|--------|-----------|
| `grill` | Interrogate a rough feature idea into a decided brief → `swe/grills/<name>.md` | [ops/grill.md](ops/grill.md) |
| `scope` | Capture requirements and current architecture → `swe/specs/*.md` | [ops/scope.md](ops/scope.md) |
| `plan` | Derive ordered sprints + tasks → `swe/PLAN.md`, `swe/sprints/sprint-NNN-*/` | [ops/plan.md](ops/plan.md) |
| `tension-release` | Optional, any time before `implement`: cut choices that cost more than they give from the brief, specs, and backlog tasks | [ops/tension-release.md](ops/tension-release.md) |
| `implement` | Run one or more sprints, gated on build+test; the only op that writes source | [ops/implement.md](ops/implement.md) |
| `status` | Read-only plan health report | [ops/status.md](ops/status.md) |
| `validate` | Read-only integrity check (ordering, deps, coverage, ids) | [ops/validate.md](ops/validate.md) |
| `block` / `unblock` | Move a task to/from `blocked/` | [ops/block-unblock.md](ops/block-unblock.md) |
| `configure` | Inspect or set `swe/av-swe.config.json` | [ops/configure.md](ops/configure.md) |

Layout, naming, and the task state machine: [conventions/layout.md](conventions/layout.md). Config
schema and defaults (a missing file means the project's standard build/test commands, never an
invented gate): [conventions/config.md](conventions/config.md).

Typical first use: `configure` (optional) → `grill` (rough idea) → `scope` → `plan` → `implement` →
`status` any time. `tension-release` (optional) fits after `grill`, `scope`, or `plan`.

## Invariants (all ops)

1. A task's folder (`backlog/`, `in_progress/`, `blocked/`, `done/`) is its state; move the file,
   and keep `Status:` matching.
2. Every sprint's four state folders always exist, each with a `.gitkeep` that is never deleted.
3. Numeric order is planned order and the tie-break; only `Depends on` decides what may run
   concurrently. Never renumber `done/` tasks.
4. A task starts only when everything in its `Depends on` is in `done/`.
5. Task files say what to build and how to verify it, never full implementations.
6. Never mark a task done with a failing build or failing tests.
7. Keep `PLAN.md` in sync whenever sprints or tasks change.
