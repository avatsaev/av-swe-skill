# Op: `implement` — execute sprints

Execute one or more sprints through the state machine. **Parallelism is the default:** tasks that
do not depend on each other run concurrently, one subagent each, wherever that is possible; tasks
linked by a dependency run sequentially.

**Input:** one sprint (number, folder name, or path under the configured `sprintsDir`, default
`sprints/`) or several (a list, a range such as `001-008`, or "all"). If none given, pick the
**lowest-numbered sprint under `sprintsDir` that still has `backlog/` tasks**; if none has backlog
tasks, the plan is complete — report that and stop.

The run's **scope** is every `backlog/` task of the requested sprints. Nothing outside it is
implemented.

## Schedule

Order comes from the dependency graph; task numbers only break ties.

1. **Graph** — read `Depends on` in every in-scope task. A bare `task-NNN` is in the same sprint;
   `sprint-NNN/task-NNN` is in an earlier one. A cycle, an id that does not resolve, or a
   dependency on a later task means the plan is mis-ordered: **stop and report**.
2. **Ready** — a task is ready when every task in its `Depends on` is in `done/`. A task therefore
   never runs alongside one it depends on, directly or transitively. In a multi-sprint run,
   readiness spans the whole scope: a later sprint's task starts as soon as its dependencies are
   done, even while earlier sprints still have unrelated tasks open.
3. **Wave** — the next wave is the largest set of ready tasks that are **independent** of each
   other:
   - they write disjoint files — compare `Scope references` and `What to build`, and count the
     shared files tasks rarely list (manifests and lockfiles, migration sequences, generated code,
     central registries such as routes, exports, or DI wiring);
   - none needs something another creates or changes. Such an undeclared dependency is a plan
     defect: add it to the task's `Depends on` and to `PLAN.md`'s task index, then schedule by it.

   When two ready tasks fail either test, the one with the lowest sprint and task number takes the
   wave and the other waits for a later one. When in doubt, serialize — a wave of one is always
   correct.

## Run the waves

Repeat — schedule a wave, run it, schedule the next — until no in-scope task is left in `backlog/`:

- **Parallel** — the wave has two or more tasks, the harness can delegate to subagents, and
  `parallelSprints` is not `false`: run it as a [parallel wave](#parallel-wave).
- **Sequential** — otherwise: run the wave's tasks one at a time, lowest sprint and task number
  first, each through steps 1–5.

If tasks remain in `backlog/` but none is ready, **stop and report** the unmet dependency holding
each one (a task sitting in `in_progress/` or `blocked/`, or one outside the scope that is not in
`done/`). Never skip ahead of a dependency.

## 1. Claim

- Confirm the task's `Depends on` tasks are in `done/` — the folder, not the `Status:` field.
- `mv` `backlog/ → in_progress/`; set `Status: in_progress`.

## 2. Understand

- Read the task fully, then every spec section and source file it references (contracts, data
  shapes, algorithm pseudocode, error modes, acceptance criteria).

## 3. Implement

- Change the real source at `<project-root>`, **scoped to this task only**. Do not implement future
  tasks. Follow the project's existing conventions and the repo's doc-sync rules.

## 4. Build & test (definition of done)

A task is **done only when**:
- [ ] The project **builds** (config `build`, or the standard build for the project).
- [ ] **Typecheck / lint** gates pass where configured and applicable.
- [ ] Automated **tests pass**, covering the acceptance criteria (add/extend tests as needed; set up
      a harness in an early task if none exists).
- [ ] Every **acceptance-criteria checkbox** is satisfied.

Run the actual commands. Record them and their results — they go in the summary. **Never mark a
task done with a failing build or failing tests.**

If it cannot go green after reasonable effort:
- Leave the task in `in_progress/`.
- Append a `## Blocker` section describing what failed and why.
- **Stop and report**; start no further task or wave — a half-finished task in the tree is not a
  base to build on.

## 5. Complete

- Write `done/task-NNN-[name]-summary.md` per
  [../references/summary-template.md](../references/summary-template.md): what was built, files changed,
  commands run + results, acceptance-criteria status, follow-ups/`TODO(verify)`.
- `mv` `in_progress/ → done/`; set `Status: done`.

## Parallel wave

You, the agent running this op, are the orchestrator: you alone move task files, write summaries,
and edit `PLAN.md`. Subagents only change source.

1. **Claim every task in the wave** (step 1) before dispatching any.
2. **Dispatch one subagent per task, all at once.** A subagent starts with none of your context, so
   its brief carries everything: the task file path; the instruction to run steps 2–4 for that task
   only; the gate commands; the files it may write (those its task names — nothing else, and never
   the plan root); and what to return — the summary filled in per
   [../references/summary-template.md](../references/summary-template.md), or the blocker.
3. **Subagents share one working tree** (the default, `isolation: "shared"`), so a subagent's build
   or test run can trip over a sibling's unfinished change. Have each run the narrowest gates that
   prove its task (`gateNotes`, or the task's own verification plan) and report a failure in files
   it does not own instead of editing them. With `isolation: "worktree"` each task gets a tree of
   its own instead — see [Worktree isolation](#worktree-isolation).
4. **Wave gate** — once every subagent has returned, run the full build, typecheck/lint, and test
   suite once on the combined tree. This run, not the subagents' own, is what satisfies the
   definition of done for the wave.
   - **Green:** complete each task (step 5), saving the subagent's summary with the wave-gate
     results added.
   - **Red:** trace the failure to the task that caused it, fix it within that task's scope, and
     re-run the gate. Nothing moves to `done/` on a red gate.
5. **Blockers** — a subagent that returns a blocker, or a wave gate that cannot go green, falls
   under the blocker rule of *Build & test* above. Let the rest of the wave finish and still run
   the wave gate: complete the tasks it proves green. If it is red — a blocked task's partial work
   included — every unproven task stays in `in_progress/` with a `## Blocker` saying so. Then stop
   and report.

Keep the fan-out to what the harness runs well; ready tasks beyond that wait for the next wave,
lowest numbers first.

## Worktree isolation

With `isolation: "worktree"`, each task of a parallel wave is implemented in its own git worktree,
on its own branch, so no subagent ever builds against a sibling's unfinished change. The schedule,
the five steps, and the wave gate are unchanged. What changes is where the work happens, and that
`implement` now **commits** — on the branch checked out when the run started (the *run branch*).
It never pushes.

**Before the run** — check all three; if one fails, stop and report what to commit, and change
nothing:

- the project is a git repository with at least one commit;
- tracked files have no uncommitted changes;
- the whole plan root is committed — `git status --porcelain --ignored -- <planRoot>` lists no
  plan file (OS or editor clutter aside). Worktrees are cut from `HEAD`: a spec, `PLAN.md`, config,
  or task file that is untracked or gitignored would be missing from every one of them.

Never commit or stash work that is not this run's: every commit stages only the files the run
itself changed. Everything the run does change — source and plan files alike, a `## Blocker` note
or a corrected `Depends on` included — ends up committed, so the tree is clean whenever a wave
starts and when the run stops.

A parallel wave then follows the steps of [Parallel wave](#parallel-wave), with these differences:

1. **Claim, then commit the claim** (`av-swe: claim sprint-NNN/task-NNN, …`). Worktrees are cut
   from `HEAD`, so the moves have to be in it.
2. **One worktree per task** —
   `git worktree add -b av-swe/sprint-NNN/task-NNN <worktreesDir>/sprint-NNN-task-NNN`. If that
   branch already exists (an earlier attempt was blocked), reuse it —
   `git worktree add <worktreesDir>/sprint-NNN-task-NNN av-swe/sprint-NNN/task-NNN` — and have the
   subagent rebase it onto the run branch before continuing. The subagent's brief adds: the
   worktree path, as the only directory it works in (its task file is there too, under
   `in_progress/`); to run `worktreeSetup` there first, if configured; and to commit all of its
   work on its branch once its gates pass — source only, never the plan root, under any subject
   (the squash replaces it). If the harness can create a subagent's worktree itself, let it; the
   rest is the same.
3. **Full gates per task.** Alone in its tree, a subagent runs the task's whole definition of done,
   not a narrowed one. Worktrees isolate files only: tasks whose tests need the same port, local
   database, or container are not independent — schedule them in separate waves.
4. **Merge, then gate.** In the main tree, take the returned branches one at a time, lowest sprint
   and task number first: `git merge --squash <branch>`, then commit as
   `sprint-NNN/task-NNN: <task title>` — one commit per task. Then run the wave gate.
   - **Conflict:** the task being merged had an undeclared dependency on one already merged. Undo
     the attempt (`git reset --merge`; a squash merge has nothing for `git merge --abort` to
     abort), add the merged task to this one's `Depends on` and to `PLAN.md`'s task index, and
     bring the branch up to date in its worktree — rebase onto the run branch, resolve within the
     task's scope, re-run its gates — then merge it.
   - **Green:** complete each task (step 5) and commit the plan changes
     (`av-swe: complete sprint-NNN/task-NNN, …`). Remove each worktree (`git worktree remove`) and
     delete its branch (`git branch -D`; a squash-merged branch never counts as merged). If the
     removal is refused, the worktree holds work that was never committed: find out what it is
     before forcing anything.
   - **Red:** fix within the causing task's scope, commit, and re-run the gate. If it cannot be
     fixed, `git revert` that task's commit, re-run the gate for the rest, and treat the task as
     blocked.
5. **Blockers** — a blocked task is never merged, so its unfinished work never reaches the run
   branch. Have its subagent commit everything it has on the task branch; remove the worktree,
   keep the branch, name it in the task's `## Blocker`, and commit that note
   (`av-swe: blocker sprint-NNN/task-NNN`). The rest of the wave merges and gates as above. Then
   stop and report.

A task run sequentially needs no worktree: it is implemented in the main tree as usual and
committed on completion — source, task move, and summary together — as
`sprint-NNN/task-NNN: <task title>`, so that the next wave's worktrees start from it.

## End of sprint

A sprint is complete when its last task reaches `done/`, and it must get there on a full green
build + test run. A wave gate is one; after a sequential task, whose own gates may have been
scoped, run the **full build + test suite once more**.

## Report

When the run ends — scope finished, or stopped on a blocker — report per sprint: tasks completed,
total tests added/passing, build status, and open `TODO(verify)`/blockers. Then how the run was
scheduled (the waves, and any tasks serialized for a reason other than `Depends on`) and which
sprint is next per `PLAN.md`.

After a run in the default shared mode, close the report with one line recommending
`isolation: "worktree"` when all of these hold: the project is a git repository, its tree was clean
when the run started, and the run had a parallel wave. Say what it would have avoided, if the run
hit it (a subagent's gates tripping on a sibling's files, a red wave gate that had to be traced to
a task), and what it needs first (plan root committed; `worktreeSetup` if a fresh checkout cannot
build). Recommend only — never switch the mode yourself.
