# Configuration (`swe/av-swe.config.json`)

Seen by all ops. All fields optional.

```jsonc
{
  "planRoot": "swe",                  // plan root relative to project root (default "swe")
  "sprintsDir": "sprints",           // sprint folder directory under plan root (default "sprints")
  "grillsDir": "grills",             // grill brief directory under plan root (default "grills")
  "build": "npm run build",           // shell command run as the build gate
  "typecheck": "npm run typecheck",   // optional typecheck gate
  "lint": "npm run lint",             // optional lint gate
  "test": "npm test",                 // test command run as the test gate
  "skipGates": [],                    // e.g. ["lint"] if a stack has no linter
  "parallelSprints": true,            // run independent tasks concurrently via subagents (see implement); false = one task at a time
  "isolation": "shared",              // "shared": parallel subagents work in the one working tree; "worktree": one git worktree + branch per parallel task, and implement commits (see ops/implement-worktree.md)
  "worktreesDir": "../<project-dir>.worktrees",  // "worktree" isolation only: where worktrees are created, relative to project root (default: this sibling of it, <project-dir> being the project root's folder name)
  "worktreeSetup": "npm ci",          // "worktree" isolation only, optional: run in each new worktree before work starts
  "notesDir": "notes"                 // optional; name of the notes/ folder
}
```

If a config file does not exist, ops use the defaults above and do **not** invent gates — they run
whatever build/test commands are standard for the project (e.g. `package.json` scripts) and record
what they ran in the summary. A task's own "Test / verification plan" always wins over config.

## Worktree isolation

`isolation: "worktree"` trades setup time for reliable per-task gates; it pays off when tasks are
slow to build or when one unfinished file breaks the build for everyone (most compiled or
typechecked stacks). `implement` recommends it in its report when a shared-mode run would have
qualified; it never turns it on by itself. Four things to know before turning it on:

- **`implement` commits.** Claims, one commit per task, and completions land on the branch that is
  checked out; nothing is pushed. With `"shared"`, `implement` never commits.
- **The plan must be committed first.** Worktrees are cut from `HEAD`, so `implement` stops before
  doing anything if the plan root has untracked, modified, or gitignored files, or if tracked files
  elsewhere have uncommitted changes. Commit the output of `plan` before running `implement`.
- **A new worktree holds tracked files only.** Installed dependencies, build caches, and untracked
  local files (`.env`) are absent, so `worktreeSetup` is where to restore them, e.g.
  `"npm ci && cp ../../<project-dir>/.env ."`. It runs with the worktree as working directory.
- **Keep `worktreesDir` outside the project root.** A worktree inside it is a second copy of the
  source that the main tree's own build, lint, and test runs may pick up.

## Project-specific escape hatches

Projects that predate `av-swe`, or whose plan root doesn't match the layout in
[layout.md](layout.md), may add extra top-level blocks beyond the core schema above. These are not
part of the schema every project needs, but are an established, non-invented pattern — read the
project's own `av-swe.config.json` for its actual meaning rather than guessing:

- `layout` — overrides for a non-default plan root shape, e.g. `specsDirs` (if specs are split
  across multiple existing directories instead of one `specs/`), `specsIndex` (an existing index
  file standing in for `specs/overview.md`), plus a free-form `comment` recording *why* the project
  deviates and which deviations are still open vs. already closed.
- `gateNotes` — preferred scoped/focused commands to run **inside** a task (e.g. a single package's
  build, a focused test run) vs. the full `build`/`test` gates, which still run once at sprint end
  (see [../ops/implement.md](../ops/implement.md)).
