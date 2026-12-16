# Op: `implement` — worktree isolation

Read this together with [implement.md](implement.md) when `isolation` is `"worktree"`.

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

A parallel wave then follows the steps of [Parallel wave](implement.md#parallel-wave), with these differences:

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

