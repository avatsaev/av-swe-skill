# Op: `tension-release` — cut what costs more than it gives

An optional pass that removes choices which complicate the design for little benefit, **before they
are built**. Run it at any stage that has something decided: after `grill`, after `scope`, or after
`plan`. It writes planning artifacts only (briefs, specs, `PLAN.md`, `backlog/` task files), never
source.

**Invocation:** `av-swe tension-release` covers everything not yet implemented;
`av-swe tension-release <kebab-name>` covers one grilled feature: its brief, the specs it handed
off, and the tasks that cover them.

## Scope: only what is not built

- **In:** `Status: grilled` briefs, specs, and tasks in `backlog/`.
- **Out:** a `Status: grilling` brief (challenge it inside the grill), and any cut that would change
  a task in `in_progress/`, `blocked/`, or `done/`. Do not apply such a cut; report it. Removing
  built work is new work for `plan`.

## Discipline

- **The engineer decides every cut.** Propose, recommend, wait. Never cut unilaterally.
- **Measure cost in the artifacts, not by feel:** tasks, components and files touched, new contracts
  (routes, settings, states, schema), unproven assumptions (`TODO(verify)`), failure modes, test
  surface. Measure benefit by who needs it now and what they do without it.
- **Every candidate carries its replacement:** what the user does instead, or which existing
  mechanism serves. Read enough source to know what already exists.
- **Recommend "keep" as readily as "cut".** Show the candidates you would keep, with the reason, so
  the engineer can overrule you.
- **Never candidates:** correctness, data safety, security, and the build/test gates and
  verification of what stays. A plan made smaller by testing less is not simpler.
- **A cut is deferred, not erased:** recorded with what replaces it and what is given up, so it can
  come back without a redesign.

### Where to look

| Smell | Question to ask |
|-------|-----------------|
| A convenience over something callers can already do | Is the workaround one or two calls? |
| A second way to do the same thing | Which one would be missed? |
| A guard for a rare or one-time situation the operator controls | Would a line in the docs do? |
| A need nobody has today | Can it be added later without a redesign? |
| An option, flag, or setting | Would one fixed behavior do? |
| A choice that pulls in another component, a new contract, or an unproven assumption | What is the version that stays inside what is already touched? |
| New machinery next to an existing mechanism | Can the existing one serve? |
| Automatic recovery for something a repeated call fixes | Is the repeat acceptable? |

## Steps

1. **Read** what exists for the target: briefs (*Decisions*, *Edge cases*), specs, `PLAN.md`, the
   backlog tasks, and enough source to know what is already there. Note the stage: which of these
   artifacts exist.
2. **List candidates** using the table above. For each: what it is (decision id, spec section,
   tasks), what it costs, what replaces it, what is given up, and your recommendation (cut or keep).
3. **Ask**, in one round where possible: one question per candidate, cut / keep (plus a middle option
   where one exists), your recommendation preselected. Use a structured multi-choice tool if
   available, else lettered options in chat. Wait for the answers.
4. **Apply** the decided cuts to every artifact that exists, upstream first, so each one describes
   the feature *after* the cuts:
   - **Brief:** add one decision per cut. Keep the decision rows it replaces and mark them
     `superseded by Dn`. List the cut under *Deferred* with its replacement and what is given up.
     Add a *Round log* line. `Status` stays `grilled`.
   - **Specs:** rewrite the affected sections; remove contracts, states, data, and edge cases that
     existed only for a cut; name each cut as out of scope; fix `overview.md`'s index and
     `TODO(verify)` list.
   - **Plan:** delete backlog tasks that only served a cut, merge those left too small, rewrite the
     rest, and fix every `Depends on`. Renumber only inside sprints where no task has left
     `backlog/`; elsewhere leave the gaps. Update `PLAN.md` (index, coverage, open questions), bump
     its version, and note the pass in *Strategy*.
   - **No brief:** record the cuts where the scope is stated: `specs/overview.md` (*Purpose &
     scope*), or `PLAN.md` (*Strategy*) when there are no specs.
5. **Follow the knock-ons.** Look again for machinery that only served a cut (a helper contract, a
   setting, a recovery path, a task) and for new parts an existing mechanism can now replace.
   Remove the first kind and report it. Anything that changes behavior beyond a decided cut goes
   back to the engineer as a new candidate.
6. **Verify.** Search the specs and backlog tasks for every name a cut removed: the only hits left
   say it was cut. Then run the [validate](validate.md) checks.
7. **Report:** a table of the cuts (cut, replaced by, given up); what else went with them; before →
   after counts (tasks, components touched, open `TODO(verify)`); any changed behavior the engineer
   should know about; what is still open. Do not run the next op unasked.
