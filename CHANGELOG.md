# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Version scheme: Emacs/MELPA style (`YYYYMMDD.HHMM`).

The clone used for this survey has a single grafted commit, so real release
history is unavailable. The baseline entry below records the state of the source
**as observed**, not a released version. It is the reference point future
entries diff against.

---

## [Unreleased]

### Added

- **D11 + Rule 3, `UNMATCHED_SELECTOR.md` §2.3**: `:non-negative` encodes
  "rank >= 0" as "rank > -1", so inverting it keeps `rank <= -2`, not `rank <= 0`.
  The two directions are therefore not mirrors: `-1` is dropped by both and the
  band `-1…0` is only half-covered. Rule 3 states the fix — **the pivot must be
  the boundary value and the comparison must carry the inclusivity** — with the
  corrected definition (`points (list 0)`, `compare >=`) and the safety note that
  the `t` direction keeps the identical set, so the clock-in list cannot change.
- New work item **U-11** and goal **OG-30** (gate inversion is a true mirror);
  acceptance criterion **A11**; traceability row. G21 extended with (i).
- **Q16** in `PROJECT_UNDERSTANDING.md` §7: the bare non-keyword direction element
  is rejected as a design ("ugly and confusing"); a declarative form is required.
  Decided in principle, implementation deferred, with the author annotating
  `occ-filter-config.el` and `occ-filter-base.el` in the meantime. This turns U-9
  from "open question" into "deferred decision".

### Added

- **Diagnosis of the unmatched selector**, in `UNMATCHED_SELECTOR.md` §2: the
  cause chain (five links, ending at the tautology), a verdict on the
  `filter-dir` hypothesis, the two rules a policy must obey, and the fix order
  F1–F6. Seven defects now recorded (D1–D10). Three were found in this review:
  - **D5** — under `dir = nil` the display test is `(>= pivot rank)` with
    `rank = 0`, i.e. `(>= pivot 0)`: true for every pivot, so the list cannot
    respond to the threshold keys.
  - **D6** — a `ctsk` answers **two contexts**: the builder stores the live ctx,
    `occ-obj-rank` ignores it, `occ-obj-rank-max-decendent` reads it back. The
    invariant is broken at the object, not at the filter.
  - **D10** — the **first** element of a spec owns the display closure, so a gate
    filter there replaces threshold pruning with a one-shot comparison.
- **The `filter-dir` question settled** (`UNMATCHED_SELECTOR.md` §2.2). Direction
  is *applied* today: it travels as the leading bare element of the spec list, and
  `occ-obj-build-dyn-filters-recursive` passes it down explicitly. The real gap is
  that it is untyped data — a spec with no head element silently means `t`, and no
  call site can override it (new work item U-9).
- **Rule: `dir` flips gate filters** (§2.3). Under `dir = nil`, `:positive` keeps
  *negatives* and `:negative` keeps positives, because `dir` reaches every spec in
  the chain. Consequence: "opposite direction" and "exclude rank 0" are mutually
  exclusive — the bottom end of a nil-context distribution always contains the
  rank-0 tasks.
- **New decision §5.3: which end the editor shows.** Recommends `dir = t` with the
  inversion carried by the nil context, giving the policy `(t :incremental
  :identity)` — no gate, and the §5.1 fallback emerges for free (all ranks 0 ⇒
  pivot 0 ⇒ whole list).
- New goals **OG-28** (direction explicit) and **OG-29** (editor collection
  scope); new work items **U-9**, **U-10**; new acceptance criteria **A8–A10**.

### Changed

- **The target editor policy in `UNMATCHED_SELECTOR.md` §3.5 is superseded.** It
  read `(nil :positive :incremental :identity)`, which cannot work twice over:
  `:positive` first kills display pruning (D10), and under `dir = nil` the gate
  means the opposite of its name. `PROJECT_UNDERSTANDING.md` §5.7 keeps both
  wrong shapes with the reason, so they are not retried.
- **G21** in `IMPLEMENTATION_PLAN.md` now carries the four further defects (e),
  (f), (g), (h) plus the unsorted-`:incremental`-points note.
- **`PROJECT_UNDERSTANDING.md` §5.8** records the review verdict and the three new
  facts.

### Changed

- **Branch policy: `agent/master` only.** `WORKFLOW.md` §Delivery and
  `AGENTS.md` now state that an agent session commits, merges and pushes
  `agent/master` and nothing else; `master` belongs to the author and promoting
  a change to it is the author's action. The earlier "push `master` and
  `agent/master` together" rule is withdrawn.

### Added

- **`WORKFLOW.md`** — how work is requested, planned, implemented and delivered.
  Three modes (Interactive, Milestone, Bulk Milestone Stack), thirteen
  non-negotiable gates, the six verification layers, and the delivery rules.
  Gates worth noting: understand → plan → implement as a hard order; a hard stop
  for the milestone question batch before any branch or code change; one goal per
  branch and commit; `deps/` is never ours to patch; `occ-property-methods.el` is
  the user's file; docs travel with the change in the same commit.
- **`GOALS.md` rewritten as a goal register** — `OG-1` … `OG-27` with acceptance
  criteria, status markers (✅ / 🟡 / ⬜ / 🔴 / ⏸), milestone assignment and
  evidence; a status summary by area; a backlog section. Vision, product goals,
  non-goals, binding principles and success criteria are kept, now clearly
  separated from the work register.
- **Milestone registry, `IMPLEMENTATION_PLAN.md` §7** — M0 documentation baseline
  (complete), M1 loadable and verifiable, M2 unified dual-policy selector, M3
  packaging, M4 user layer, M5 stub completion, M6 optional decoupling
  (deferred). Each milestone names its required goals, exit condition and the
  phases and gaps it draws on; §7.1 records why the order is what it is; §7.3 is
  the per-milestone decision log required by the workflow.

### Changed

- `AGENTS.md`, `UNMATCHED_SELECTOR.md` and `PROJECT_UNDERSTANDING.md` now point
  at the workflow and at the milestone that schedules the selector work.


- **`UNMATCHED_SELECTOR.md`** — the next major requirement, specified end to end:
  requirements U1–U7, design, work items U-1…U-8, acceptance criteria A1–A7,
  verification plan, traceability and a definition of done. It turns the author's
  intent ("same code for both selectors, opposite direction, elegant and
  logically beautiful") into a checkable specification.
- Requirement **R15** — one engine, two selection policies — and goal 7 in
  `GOALS.md` ("One engine, two policies").
- Phase **P9** in `IMPLEMENTATION_PLAN.md` summarising the ordered work.
- `AGENTS.md` now points at `UNMATCHED_SELECTOR.md` as the next major requirement.

### Documented design decisions

- **The scale invariant.** Threshold points are computed from the select rank
  function, then display ranks are compared against them, so the two rank
  functions must share a scale. The clock-in list satisfies this (subtree max >=
  own rank), which is what produces read-only ancestors; the editor list violates
  it, which is the root cause of the unpruned tree.
- **`dir` selects an end of the rank distribution**, it does not sort and does not
  know tree level. Parents-first must therefore come from a property's rank
  method (U7), not from the engine.
- **`:positive` can empty the editor list** for a fresh org file, because rank-0
  tasks are dropped. Open decision U-6, with a fallback to `:non-negative`
  recommended.

### Documentation

- Recorded how a filter chain composes: each stage's `seq-closure-fn` is the
  previous filter's **selectable** closure, so a stage only sees what the inner
  stage marked selectable. This is why `:incremental` after `:positive` pivots
  over the positive subset only.
- Recorded the scale trap in the filter engine: threshold points are computed
  with the **select** rank function, while the display filter compares
  **display** ranks against those points, so the two must share a scale. This is
  the precise mechanism behind the editor list showing an unpruned tree
  (display ranks 0 vs a positive pivot).
- Recorded that a cons spec `(KEYWORD RANK-FN)` overrides the rank function for
  that spec and for the specs following it, not for those preceding it.
- `dir` / `filter-dir` are the same parameter and both names stay (Q14): `dir`
  inside the small functions, `filter-dir` at larger scope, each internally
  consistent. Downgraded from a gap to a documented convention.
- Q13 (which shape the user-supplied priority lattice should take) is recorded as
  a **future requirement** to decide and implement, not settled now.
- Q15: the example `level` property belongs in both the shipped property file and
  `occ-skeleton.txt`.


- Recorded that `dir` (comparator/incrementor argument) and `filter-dir`
  (dynamic-filter slot, `:filter-dir` keyword) are **one parameter**, set by the
  leading bare `t`/`nil` of a spec list. Three names for the knob that
  distinguishes the two selector policies (G24).
- Decided the priority lattice is user configuration, not core: `occ-initialize`
  currently installs it at `occ.el:325`, contradicting the black-box rule (G23).
- Decided `occ-property-methods.el` and `doc/occ-property-methods.org` must state
  that they are the end user's file (G22), and approved adding a `level` property
  as a worked example of user-defined rank policy.

- `PROJECT_UNDERSTANDING.md` now separates the two layers of the project: the
  core framework and `occ-property-methods.el`, which is the **end user's**
  implementation file (an initial example of the property protocol, meant to be
  replaced or extended). Core sees properties only through the `impl` generics.
  Consequences recorded: rank values — including any "higher-level tasks rank
  higher" policy — belong to a property method, not to the engine; and a
  property's participation in a rank set follows from which methods exist, so a
  missing property is a user-layer omission, not a core bug.
- Recorded the one place where the black-box rule leaks: the default priority
  lattice in `occ-do-priority-initialize` (`occ.el:248-259`) names seven sample
  properties, so renaming them requires editing the defaults.
- Documented the shipped priority lattice as the answer to "which context signal
  wins" (§3.0): `root`, `key`, `status`, `currfile`, `timebeing`,
  `current-clock`, `git-branch`, solved by calc rather than hand-tuned.
- Corrected an earlier claim in this file: the editor list does **not** rank all
  tasks equally. It builds `occ-ctsk`, whose `occ-obj-rank` deliberately ranks
  with a nil context (`occ-rank.el:594-600`), so its ranks vary over the
  context-free properties. The direction knob therefore works as the author
  intended; the defect is on the display side (see next item).
- Recorded the concrete cause of the editor list showing an unpruned tree:
  `rank-display-fn` defaults to `occ-obj-rank-max-decendent`, which on a `ctsk`
  uses the stored live context (`occ-rank.el:570-575`) and yields 0 for unmatched
  tasks, so with `dir = nil` the display test always passes.


### Changed

- `deps/info+/info+.el` and `deps/activity/archive/{org-onchange,org-mail-misc,org-note-mail}.el`
  added. `info+` resolves the require in `deps/lotus-utils/org-misc-utils-lotus.el`
  and is loaded from the tree, so only one shim remains (`core-keybindings`).
  The three archive files all load, but no file requires them, and
  `deps/activity/archive/` is not on `load-path`.
- `deps/org-capture+/org-capture+-lib.el` added (upstream `8e6fb24`, 1127
  lines). Three files required this feature and the file was absent, so the
  package could not load at all. It now loads: `(featurep 'occ)` is `t` and
  1285 `occ-*` functions are defined under Emacs 30.1.
- `deps/lotus-utils/*` and other vendored packages updated upstream in the same
  range.

### Verified

First successful execution of the package in this environment, recorded in
`IMPLEMENTATION_PLAN.md` §4:

- Load succeeds with MELPA deps plus one shim (`core-keybindings`).
- `batch-byte-compile occ*.el`: 0 errors, 356 warnings, 62 of 63 files compiled
  (`occ-version.el` sets `no-byte-compile: t`). 276 are unused-argument or
  unused-variable noise. The rest include two hard arity errors
  (`occ-util-plist-mapcar` at `occ-obj-ctor.el:155`, `org-entry-delete` at
  `occ-prop-org.el:107`), four duplicate function definitions, and 39
  unknown-function or free-variable references.
- `ert`: 4 tests, 1 as expected. `occ-test-stats-mode` passes; `ert-occ-test`
  passes unexpectedly (mislabelled self-test); `ert-occ-test-match-prop-method-args`
  fails on a commented-out method variant; `ert-occ-test-occ-insinuated` fails
  because batch never calls `occ-insinuate`.

### Added

- `REQUIREMENTS.md` — functional and non-functional requirements (R1–R13, N1–N6)
  and acceptance criteria, reconstructed from `README.org`, `doc/vision.org` and
  `doc/occ-design.org`.
- `GOALS.md` — vision, goals, non-goals, binding design principles and success
  criteria.
- `IMPLEMENTATION_PLAN.md` — layer-by-layer state map, defect inventory
  (G1–G20), phased plan (P0–P8), verification feasibility and strategy, risks.
  §4 records what an agent can and cannot establish, measured rather than
  assumed: the dependency closure, the compile warnings, and the test results.
- `CHANGELOG.md` — this file.

### Documented (not fixed)

Each of these is recorded in `IMPLEMENTATION_PLAN.md` §2 with its evidence.

- No regression gate: no CI, no Makefile, no recorded baseline. Load, compile and
  ert all run now (see above), but nothing pins the result.
- `info+` is vendored at `deps/info+/` and loads from the tree, but is
  redundant on Emacs 27+: it redefines `outline-invisible-p`, which is now
  builtin with the same implementation. Its single use site is one `when` at
  `org-misc-utils-lotus.el:1008`, so the `require` should go upstream.
- `org-onchange` is declared in `Cask` and vendored at
  `deps/activity/archive/`, but **no file requires it** and none of the 23
  functions its three files define is called anywhere in the repo. Moving them
  to `deps/activity/` would put them on `load-path` but would also ship them
  inside the `activity` MELPA package (`recipes/activity`), so they stay put
  until something adopts them.
- `Cask` omits `list-utils`, `elscreen`, `session` and `undo-tree`, all required
  to load.
- Org version drift: declared `9.6.9` vs `9.7.11` shipped with Emacs 30.1. The
  one reflection test fails on that stack.
- 396 byte-compile warnings, including 59 calls to functions "not known to be
  defined" and 26 free-variable references — the likeliest source of latent
  breakage and worth triaging.
- `ert-occ-test-match-prop-method-args` cannot pass: it calls for the
  `(ctx occ-ctx)` method of `occ-obj-cl-method-sigs-matched-arg`, which is
  commented out at `occ-obj-common.el:344-350`.
- `ert-occ-test` is `(should t)` marked `:expected-result :failed`, so it can
  only ever report "passed unexpectedly".
- `ert-occ-test-occ-insinuated` assumes `occ-insinuate` already ran, which batch
  mode never does.
- `Cask` `files` omits 14 shipped files and lists a non-existent
  `occ-deprecated.noel`.
- Version drift: `Cask` `20191027.2325` vs `occ-pkg.el` `20190310.2156`.
- `occ-mode.el` hard-requires Spacemacs' `core-keybindings` and `which-key`;
  neither is declared as a dependency.
- `occ-obj-avgrank` / `occ-obj-varirank` on `occ-ctx` reference undefined
  accessors `occ-ctx-avgrank` / `occ-ctx-varirank`.
- `occ-obj-list-p` called with 4 arguments in a stub body
  (`occ-property-methods.el:593`).
- `occ-obj-has-p` generic defined twice.
- `timebeing` `increment` operation unimplemented.
- Day-workflow commands, `occ-do-log-note`, `occ-obj-make-anonymous`,
  `occ-do-clock-in-force`, `occ-merge-unamed-task` are stubs.
- `occ-resolve-clock.el` registers an `org-rl-intf` backend whose callbacks are
  placeholders.
- `Cask` sources include defunct `marmalade` and a machine-local path.

---

## [0.1.0-baseline] — 2026-12-31

State of the source at survey time. Not a tagged release.

### Added (present and working in source, unverified by execution)

- **Object model**: `cl-defstruct` hierarchy rooted at `occ-obj` with
  `:include` inheritance (`occ-obj.el`), constructors in `occ-obj-ctor.el`,
  generic accessors in `occ-obj-accessor.el`.
- **Property protocol**: properties as `cl-defmethod`s specialized on
  `(eql prop)`; org drawer storage under `OCC_`-prefixed keys; intf/impl split
  (`occ-intf.el` → `occ-impl.el` → `occ-property-methods.el`); runtime
  introspection of supported property sets by reflecting on method signatures
  (`occ-cl-utils.el`, `occ-prop-base.el`).
- **Properties**: `currfile`, `root`, `git-branch`, `timebeing`, `status`,
  `key`, `current-clock`, `subtree`, `deadline`, `scheduled`.
- **Ranking**: per-property 0/100 scores cached per (task, context) in
  `occ-ranktbl`, inheritable/non-inheritable/max-descendant aggregation
  (`occ-rank.el`); priorities solved from user-declared inequalities via calc
  (`occ-normalize-ineqs.el`).
- **Filters**: static specs compiled to dynamic filter chains with live pivot
  movement (`occ-filter-base.el`, `occ-filter-op.el`, `occ-filter-config.el`).
- **Proactive clock engine**: buffer-switch and idle timers, change gate,
  association gate, adaptive timeouts, quiet mode
  (`occ-obj-clock-method.el`, `occ-clock.el`).
- **Selection UI**: timed helm session over ranked candidates, null / single /
  real sources, generated action packs, property-specific edit and checkout
  actions (`occ-select.el`, `occ-helm*.el`, `occ-prop-gen-*.el`).
- **Unnamed-task fallback**: automatic unnamed task creation so the user is
  never unclocked (`occ-unnamed.el`, `deps/org-clock-unnamed-task`).
- **Property editor**: timed, non-destructive editor on a cloned org buffer
  (`occ-property-editor.el`).
- **Capture**: `*Occ Capture*` buffer plus child-task induction and optional
  clock-in (`occ-capture.el`, `occ-obj-simple.el`).
- **Collector and collections**: `*occ-collector*` registry, `:tree` / `:list`
  specs, file discovery (`occ.el`, `occ-tree-tsk.el`, `occ-list-tsk.el`).
- **Packaging**: MELPA recipe `recipes/occ` shipping root `*.el`; `Cask`
  manifest; `occ-pkg.el` metadata.

### Unimplemented at baseline

- Day workflow (`occ-start-day`, `occ-show-up`, `occ-stop-day`, `occ-pack-up`,
  `occ-curr-tsk-continue-for`, `occ-continue-prev`, `occ-interrupt-clock-in`).
- `occ-do-clock-in-force`, `occ-do-log-note`, `occ-do-curr-tsk-log-note`,
  `occ-obj-make-anonymous`, `occ-merge-unamed-task`.
- `timebeing` increment operation.
- `org-clock-resolve-advanced` backend behaviour beyond registration.
