# Op: `grill` — interrogate a rough idea into a defined feature

A back-and-forth with the engineer that turns a rough idea ("we should add X") into a **grill
brief**: a decision log plus a feature definition complete enough for `scope` to spec without
guessing. **Grill writes only the brief** — no specs, `PLAN.md`, sprints, or source. Skip it when
requirements are already written down.

The brief is `<plan-root>/<grillsDir>/<kebab-name>.md` (default `swe/grills/`), created from
[../references/grill-brief-template.md](../references/grill-brief-template.md). It holds every
decision as it lands, so another agent or session can resume it.

**Invocation:** `av-swe grill <rough idea>` starts one (derive `<kebab-name>`; if that brief exists,
resume it). `av-swe grill <kebab-name>` resumes a `Status: grilling` brief.

## Discipline

- **Recon before the first question** (mandatory when a codebase exists): read the entry points,
  data model, adjacent features, integrations, and config the idea touches. Ground questions in what
  exists ("orders are soft-deleted via `orders.deleted_at` — does X apply to them?"). Reference
  paths; never transcribe source.
- **Bring the edge cases yourself** from recon and the checklist below, each as a decision to make.
  Never ask "any edge cases?".
- **One theme per round, 3–5 questions**, each with your recommendation, the tradeoff, and 2–4
  options. Use a structured multi-choice tool if available, else lettered options in chat.
- **Record after every round, before the next one.** Never hold answers only in memory.
- **Never invent answers.** Unknown → `TODO(verify)` with an owner; "skip / later" → *Deferred*.
- **Challenge contradictions** with an earlier decision, the codebase, or a constraint: show the
  evidence, ask which wins, record resolution and rationale.
- **Stop at convergence**, not a round count; skip questions whose answer would not change the spec.
- **Stay upstream:** no API signatures beyond public contracts, no task breakdown, no sprints.

## Themes (default round order)

One round each; merge or skip a theme only when recon or earlier answers settle it (say so in the
round log). Reorder when a later theme clearly drives earlier ones.

1. **Problem & outcome** — who, what they do today, what done looks like, how success is measured.
2. **Scope boundary** — in, out, smallest shippable version, deferred.
3. **Happy path** — trigger to observable result, actors, what the user sees at each step.
4. **Data & state** — entities/fields, ownership, lifecycle, derived vs stored, migration, retention.
5. **Integration points** — every module, API, job, event, external service, config key, and
   permission touched; dependency direction; who consumes what changes.
6. **Edge cases & failure modes** — walk the checklist; each row is a decision, a `TODO(verify)`,
   or "n/a — reason".
7. **Non-functional** — performance/volume, security & authz, privacy, backward compatibility,
   rollout/flag, observability, rollback.
8. **Acceptance** — a few observable, testable statements covering every must-have decision.

### Edge-case checklist

| Area | Prompts |
|------|---------|
| Inputs | empty / null / missing; max sizes; malformed encodings; duplicates |
| Identity & access | unauthenticated; wrong role/tenant; another user's data; revoked mid-flow |
| State | already exists; deleted / soft-deleted; stale version; concurrent edit |
| Timing | retries & idempotency; partial failure; timeouts; out-of-order events; time zones / DST |
| Scale | one vs. thousands; pagination; hot keys; batch vs. single; dependency rate limits |
| Dependencies | service down / slow / erroring; contract drift; version skew during rollout |
| Data lifecycle | records predating the feature; migration & backfill; deletion & retention; export |
| Observability & ops | logs/metrics; alerting; flag off; rollback with data already written |

## Steps

1. **Open or resume.** New: create the brief with `Status: grilling`, the raw idea verbatim, and the
   start date. Resume: read it, restate decisions so far, open questions, and the next theme in a
   few lines, then continue.
2. **Recon**, filling *Codebase context*.
3. **Rounds.** Per theme: ask, wait, then file each answer into its brief section (*Decisions*, *Edge
   cases*, *Integration points*, *Deferred*, *Open questions*), add a *Round log* line, bump `Last
   updated`.
4. **Converge** when the exit criteria hold: set `Status: grilled`, write *Handoff to scope*, and give
   a readout (rounds; counts of decisions, edge cases, open questions; the deferred list).
5. **Hand off:** the next step is `av-swe scope` ([scope.md](scope.md)), which consumes only
   `grilled` briefs. Do not run it unasked.

## Exit criteria (all must hold)

- *Goals*, *Non-goals*, *Happy path*, *Data & state*, *Integration points*, and *Acceptance
  criteria* hold no template placeholder text.
- Every checklist area has a row in *Edge cases & failure modes* or an "n/a — reason".
- No open question is a blocker (would change the happy path, data model, or an integration
  contract); non-blocking ones stay as `TODO(verify)` with an owner.
- The engineer confirmed the readout. Never close a grill unilaterally.
