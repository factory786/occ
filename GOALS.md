# GOALS — OCC (Org Context Clock)

**Document type:** canonical goal register and implementation status
**Project:** OCC (Org Context Clock)

**Status:** documentation baseline complete (M0). No implementation milestone has
started. The next scheduled milestone is **M1 — loadable and verifiable**, after
which **M2 — unified dual-policy selector** is the author's priority.

This file is the single source of truth for what OCC aims to achieve, what is
implemented, and what remains. It exists so that a developer or an agent can see
progress without reconstructing it from conversation history or from reading
every source file.

## How to use this file

- **Before starting work:** read the status summary, then the goals of the
  selected milestone. Do not implement a goal that no milestone lists.
- **When adding a goal:** assign a stable ID (`OG-<n>`). Never renumber.
- **When completing a goal:** set ✅, and give evidence — tests, commands,
  commits, or documented manual verification.
- **When partially completing:** set 🟡 and state exactly what remains. A partial
  goal keeps its milestone open (`WORKFLOW.md` gate 7).
- **When reopening:** say why it was reopened.
- **Do not mark a goal achieved because its code exists.** Acceptance criteria
  must be verified (`WORKFLOW.md`, verification gates).

### Document responsibilities

| Document | Responsibility |
|---|---|
| `WORKFLOW.md` | How work is requested, planned, implemented, delivered |
| `REQUIREMENTS.md` | What must be true (R1–R15) |
| `PROJECT_UNDERSTANDING.md` | How it works now, verified, with the decision register §7 |
| `GOALS.md` | This file: goal register, status, acceptance criteria, evidence |
| `IMPLEMENTATION_PLAN.md` | Gaps, phases, milestone registry §7 |
| `UNMATCHED_SELECTOR.md` | Specification of the next major requirement |
| `CHANGELOG.md` | What changed in the docs and why |

### Status legend

| Marker | Meaning |
|---|---|
| ✅ Achieved | Done and verified against its acceptance criteria. |
| 🟡 Partial | Some of it exists; acceptance criteria are not fully met. |
| ⬜ Not achieved | Planned, not implemented or not verified. |
| 🔴 Blocked | Cannot proceed: unresolved dependency or decision. |
| ⏸ Deferred | Intentionally postponed. |

## Status summary

_Last updated: 2026-12-31._

| Area | Milestone | Achieved | Partial | Not achieved | Deferred |
|---|---|---:|---:|---:|---:|
| 1. Documentation baseline | M0 | 3 | 0 | 0 | 0 |
| 2. Loadability and verification | M1 | 0 | 0 | 5 | 0 |
| 3. Unified dual-policy selector | M2 | 0 | 0 | 9 | 0 |
| 4. Packaging correctness | M3 | 0 | 0 | 4 | 0 |
| 5. User layer and property protocol | M4 | 0 | 0 | 3 | 0 |
| 6. Stub completion | M5 | 0 | 0 | 5 | 0 |
| 7. Optional decoupling | M6 | 0 | 0 | 0 | 1 |
| **Total** | | **3** | **0** | **26** | **1** |

---

## Vision

A task/todo application should be **proactive** (`doc/vision.org`): it should
notice what you are doing and offer the right action, instead of waiting for you
to remember it.

For OCC specifically: **clocking a task and being in that task's context should
stay in sync**, and OCC is the thing that keeps them in sync.

## Product goals

1. **Zero-attention clocking.** The common case — you moved to a different
   project, you should be clocking something else — is handled without a
   command, a menu, or a remembered keystroke.
2. **Context is a property of the task.** `ROOT`, `CURR_FILE`, `GIT_BRANCH`,
   `TIME_BEING`, ... live in the task's own org drawer. The task carries its
   context with it, so matching needs no separate configuration.
3. **Rank, do not filter with rules.** Tasks are scored against the live context
   and presented best-first. Weights are declared as inequalities and solved,
   not sprinkled through the code.
4. **Sync is bidirectional.** Either the task moves to the context (*match*) or
   the context moves to the task (*checkout*). Both are first-class.
5. **Always accounted for.** If nothing matches, an unnamed task absorbs the
   time. A gap in the clock is a bug, not a state.
6. **Low ceremony.** Prompts are timed and auto-close; quiet mode exists; the UI
   is keyboard-only and exits on selection.
7. **One engine, two policies.** Clocking in and editing a task to match are the
   same operation with opposite parameters. One selection pipeline, one filter
   engine, two declarative policies — never two code paths that drift.
8. **Open property protocol.** A property is a set of methods. Adding one must
   not require touching a registry, a class, or a switch statement; the menus,
   rank sets and checkout sets follow automatically from reflection.

## Non-goals

- Not a general project-management tool, not an org-agenda replacement, not a
  reporting suite (only light day-summary/report helpers exist).
- Not portable to plain Emacs: Spacemacs (`core-keybindings`) is assumed.
- Not a multi-user or server component; state is local buffers and timers.
- Not a fork of the vendored `deps/` packages. Fixes go in `occ-*.el`.

## Design principles (binding)

| Principle | Consequence |
|-----------|-------------|
| Proactive, not reactive | Timers and buffer-switch hooks are the primary entry points; commands are the secondary ones. |
| Polymorphism over parameter threading | One accessor covers marker, tsk and subclasses, instead of `(or a b c)` chains. Indirection is deliberate (`doc/devel.org`). |
| Runtime reflection over registries | Supported property sets come from scanning `cl-defmethod` signatures. Do not refactor this away. |
| Not run ahead | Base feature first, advanced feature second. Unfinished features stay as explicit `(occ-error "Implement it.")` stubs. |
| Read-only contexts | A context is derived state; only tasks (org entries) are writable. |
| Properties are user code | Concrete properties live in the user's file (`occ-property-methods.el`); core sees them only through the `impl` generics and must not encode their policy. Rank values, including any notion of "higher-level tasks rank higher", belong to a property method. The property *weights* are likewise user configuration, not core defaults. |
| Cache with invalidation | Ranks are cached per (task, context); every write path must reset the affected ranks. |

## Success criteria

- The user never has to ask "what am I clocked into?" and never finds an
  unclocked stretch caused by OCC's own inattention.
- A wrong clock is corrected by OCC proposing a fix (edit properties, checkout,
  or unnamed task) rather than by the user hunting through the task tree.
- Adding a new context property takes one file of methods and no other edits.
- When OCC must ask the user to make a task match, the task it offers is a
  *higher-level* one, so a single edit covers everything below it.
- Changing selection behaviour means editing a policy (a spec list and two rank
  functions), never touching the engine.

---

## Work goal register

Each goal belongs to exactly one milestone (`IMPLEMENTATION_PLAN.md` §7). A goal
not listed there is backlog and cannot be selected.

### Area 1 — Documentation baseline (M0)

## OG-1 — Survey documents exist and are grounded in the code ✅ Achieved

**Acceptance criteria:** the behaviour model, requirements, goals, plan and
changelog exist; every `file:line` citation resolves against the tree; status
labels are used consistently.

**Evidence:** `PROJECT_UNDERSTANDING.md` (§0–§7), `REQUIREMENTS.md`, `GOALS.md`,
`IMPLEMENTATION_PLAN.md`, `CHANGELOG.md`. Citations verified mechanically (0
unresolvable, 2026-12-31). Commits `0aa3c3f` … `7b7c96d`.

## OG-2 — Decisions recorded with stable IDs ✅ Achieved

**Acceptance criteria:** every settled question has a stable `Q<n>` ID, a
decision and a rationale; deferred and open questions are distinguished.

**Evidence:** `PROJECT_UNDERSTANDING.md` §7 — Q1–Q15, one deferred (Q13), one
open (the `:positive` choice, `UNMATCHED_SELECTOR.md` §5.1).

## OG-3 — Next major requirement specified ✅ Achieved

**Acceptance criteria:** requirements, design, work items, acceptance criteria,
verification plan, traceability and a definition of done for the dual-policy
selector.

**Evidence:** `UNMATCHED_SELECTOR.md` (U1–U7, U-1…U-8, A1–A7).

### Area 2 — Loadability and verification (M1)

## OG-4 — Reproducible batch load ⬜ Not achieved

**Acceptance criteria:** `cask install` then a batch load of the package succeeds
from a clean checkout on a pinned Emacs/org; the versions are recorded.

**Gaps:** G18 (org version drift), P0 items 2–3.

## OG-5 — Byte-compile baseline ⬜ Not achieved

**Acceptance criteria:** `cask build` completes; the warning count and the
categorised list are recorded; new warnings count as failures.

**Gaps:** G19 (356 warnings, 0 errors).

## OG-6 — ert regression gate ⬜ Not achieved

**Acceptance criteria:** the batch ert run is green; the three mislabelled or
harness-limited tests are triaged (fixed, relabelled, or documented as
harness-limited).

**Gaps:** G2, G20.

## OG-7 — Object consistency check in the gate ⬜ Not achieved

**Acceptance criteria:** `occ-do-verify-objects` runs on a fixture org file in
batch and fails loudly on a property/org mismatch.

## OG-8 — CI regression gate ⬜ Not achieved

**Acceptance criteria:** a CI job runs load + compile + ert + the docs citation
check on every push; a red job blocks a merge.

**Gaps:** G1.

### Area 3 — Unified dual-policy selector (M2)

Full spec: `UNMATCHED_SELECTOR.md`.

## OG-9 — One `occ-list-filters` definition ⬜ Not achieved

**Acceptance criteria:** exactly one definition remains; the five static filters
are still registered; the duplicate-definition warning is gone.

**Work item:** U-1. **Gap:** G21(d).

## OG-10 — Nil-context subtree maximum ⬜ Not achieved

**Acceptance criteria:** `(occ-obj-rank-max-decendent-with tsk nil)` returns the
subtree maximum over nil-context ranks; equals the task's own rank for a leaf.

**Work item:** U-2. **Gap:** G21(b).

## OG-11 — `ctsk` display rank uses nil context ⬜ Not achieved

**Acceptance criteria:** for a `ctsk` in an unmatched context, the display rank
equals the nil-context subtree maximum, not 0 — so the display filter is provably
non-tautological: with two different nil ranks the displayed set changes as the
pivot moves (`UNMATCHED_SELECTOR.md` A8).

**Work item:** U-3. **Gap:** G21(a), G21(e). **Root cause:** G21(f) — a `ctsk`
stores the live ctx, `occ-obj-rank` ignores it, `occ-obj-rank-max-decendent` reads
it back.

## OG-12 — Editor policy shape ⬜ Not achieved

**Acceptance criteria:** the editor spec is `(t :incremental :identity)` — the
threshold shape of `UNMATCHED_SELECTOR.md` §3.5 — with `:incremental` **first**
(a gate filter there replaces pruning) and the inversion carried by the nil
context, not by `dir` (§5.3). With candidates present it excludes rank-0 tasks and
the pivot prunes the rest; with every rank at 0 the list is not empty.

**Work item:** U-4. **Gap:** G21(c), G21(f), G21(g).

## OG-13 — Read-only ancestors in the editor list ⬜ Not achieved

**Acceptance criteria:** an ancestor whose subtree maximum passes but whose own
rank fails is displayed, and `RET` on it prints `ReadOnly`.

**Work item:** U-5.

## OG-14 — `:positive` versus fallback decided ⬜ Not achieved

**Acceptance criteria:** the direction and the rank-0 policy are decided together
(`UNMATCHED_SELECTOR.md` §5.3), recorded as a `Q` entry and reflected in the spec.
Under the recommended option the gate disappears: rank-0 tasks fall below the
pivot, and an all-zero rank set still yields a non-empty list.

**Work items:** U-6, `UNMATCHED_SELECTOR.md` §5.1 and §5.3.

## OG-28 — Direction is explicit, not implicit ⬜ Not achieved

**Acceptance criteria:** a spec without a direction element is rejected loudly, or
the direction is passed as an explicit keyword; it never silently defaults to `t`.

**Work item:** U-9. **Gap:** G21(d) and the review note in
`UNMATCHED_SELECTOR.md` §2.2.

## OG-29 — Editor collection scope decided ⬜ Not achieved

**Acceptance criteria:** the editor list's collection scope is either widened to
match clock-in (`occ-collections-all`) or documented as default-plus-unnamed only.

**Work item:** U-10. **Gap:** G21(h).

## OG-30 — Gate inversion is a true mirror ⬜ Not achieved

**Acceptance criteria:** `:non-negative` uses pivot `0` with `>=`, so `dir = t`
keeps `rank >= 0` and `dir = nil` keeps `rank <= 0`; no rank is dropped by both
directions. The `t` direction keeps the same set as today.

**Work item:** U-11. **Gap:** G21(i). **Rule:** `UNMATCHED_SELECTOR.md` §2.3 (Rule 3).

### Area 4 — Packaging correctness (M3)

## OG-15 — `Cask` file list complete ⬜ Not achieved

**Acceptance criteria:** every file required at load time is listed; a clean
install from the recipe loads the package.

**Gap:** G3.

## OG-16 — Version single-sourced ⬜ Not achieved

**Acceptance criteria:** `Cask` and `occ-pkg.el` agree; one place is
authoritative.

**Gap:** G4.

## OG-17 — Declared dependencies match reality ⬜ Not achieved

**Acceptance criteria:** `occ-mode.el`'s Spacemacs dependency and the vendored
versus ELPA split are declared; no undeclared hard dependency remains.

**Gaps:** G5, G16, G17.

## OG-18 — No dead package sources ⬜ Not achieved

**Acceptance criteria:** every source in `Cask` resolves; dead ones are removed
or documented.

**Gap:** G13.

### Area 5 — User layer and property protocol (M4)

## OG-19 — Property file declares itself user code ⬜ Not achieved

**Acceptance criteria:** the Commentary of `occ-property-methods.el` and
`doc/occ-property-methods.org` state that they are the end user's file, an
initial example of the protocol.

**Gap:** G22. **Decision:** Q11.

## OG-20 — Priority lattice is user configuration ⬜ Not achieved

**Acceptance criteria:** core no longer installs the lattice from
`occ-initialize`; the lattice ships as editable example configuration; the shape
is decided and recorded.

**Gap:** G23. **Decisions:** Q12 settled, Q13 deferred.

## OG-21 — `level` property as worked example ⬜ Not achieved

**Acceptance criteria:** a `level` property with a nil-context rank method exists
in both `occ-property-methods.el` and `occ-skeleton.txt`; the engine is
unchanged.

**Decisions:** Q10, Q15.

### Area 6 — Stub completion (M5)

## OG-22 — Latent defect fixes ⬜ Not achieved

**Acceptance criteria:** stale accessors, the malformed stub call and the
duplicate generic are resolved; the reference tests pass.

**Gaps:** G6, G7, G8.

## OG-23 — `timebeing` increment ⬜ Not achieved

**Acceptance criteria:** incrementing a timebeing property works and is tested.

**Gap:** G9.

## OG-24 — Unnamed-task merge ⬜ Not achieved

**Acceptance criteria:** consecutive unnamed tasks merge into one entry instead
of accumulating.

**Gap:** G12.

## OG-25 — Day workflow ⬜ Not achieved

**Acceptance criteria:** the day-summary workflow runs end to end.

**Gap:** G10.

## OG-26 — Resolve-clock backend ⬜ Not achieved

**Acceptance criteria:** the placeholders are replaced by a working backend.

**Gap:** G11.

### Area 7 — Optional decoupling (M6)

## OG-27 — Reduce Spacemacs lock-in ⏸ Deferred

**Acceptance criteria:** the package loads outside Spacemacs with the Spacemacs
entry points isolated to `occ-mode.el`.

**Gap:** G14. **Why deferred:** the author's target is Spacemacs; the benefit is
portability, not behaviour.

---

## Backlog

Goals discovered but not yet assigned to a milestone. Add them here first, then
assign an ID and a milestone — never implement from the backlog.

- Property-protocol specification document (what each of the 13 generics must
  return, per context type). Identified in `PROJECT_UNDERSTANDING.md` §7 as the
  missing document between understanding and implementation.
