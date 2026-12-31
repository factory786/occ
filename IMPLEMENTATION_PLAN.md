# IMPLEMENTATION PLAN — OCC

Survey snapshot: 2026-12-31. 63 root `*.el` files, ~20.7k lines; 11 vendored
packages in `deps/`; 12 MELPA recipes. Single grafted commit in this clone, so
no usable history — the state below was read from the source.

## 1. What exists

| Layer | Files | State |
|-------|-------|-------|
| Entry / collector | `occ.el`, `occ-main.el` | Collector registry, hooks, initialize/uninitialize. Working. |
| UI / commands | `occ-mode.el`, `occ-commands.el`, `occ-helm*.el`, `occ-util-method.el` | Selection, property edit, clock-out, quiet mode, spec mgmt, insinuate. Day workflow is stubs. |
| Clock engine | `occ-obj-clock-method.el`, `occ-clock.el`, `occ-unnamed.el` | Trigger → change gate → association gate → selector → `org-clock-clock-in`. Working. |
| Selection / filters / rank | `occ-select.el`, `occ-filter*.el`, `occ-rank.el`, `occ-normalize-ineqs.el` | Ranked, thresholded, timed helm session. Working. |
| Object model | `occ-obj*.el`, `occ-tsk.el`, `occ-tree*.el`, `occ-list-tsk.el` | `cl-defstruct` hierarchy + `cl-defmethod` dispatch. Working. |
| Property protocol | `occ-prop*.el`, `occ-property-methods.el`, `occ-property-editor.el` | 10 properties implemented (`currfile`, `root`, `git-branch`, `timebeing`, `status`, `key`, `current-clock`, `subtree`, `deadline`, `scheduled`). |
| Intf/impl split | `occ-intf.el`, `occ-impl*.el` | Thin delegators over per-property impls. Working. |
| Capture | `occ-capture.el`, `occ-obj-simple.el` | Capture buffer + child induction + optional clock-in. Working. |
| Support | `occ-cl-utils.el`, `occ-macros.el`, `occ-assert.el`, `occ-predicate.el`, `occ-print.el`, `occ-debug-method.el` | Reflection, macros, predicates, printing. Working. |
| Resolve-clock | `occ-resolve-clock.el` | Registration only; all backend functions are placeholders. |

**Not verified by execution.** This environment has no `emacs` and no `cask`, so
nothing here has been loaded or byte-compiled. Everything above is a reading of
the source, not a test result.

## 2. Known gaps and defects

Ordered by how much they block other work.

| # | Issue | Evidence |
|---|-------|----------|
| G1 | **No executable verification.** No emacs/cask in the environment; no CI, no Makefile. | `which emacs cask` → none |
| G2 | **Tests are placeholders.** Only two `ert-deftest`s; `ert-occ-test` is `(should t)` and marked `:expected-result :failed`. | `occ-test.el:75-79` |
| G3 | **`Cask` file list is incomplete.** 14 shipped files are missing, and `occ-deprecated.noel` is listed but absent. | `Cask` vs `ls *.el` |
| G4 | **Version drift.** `Cask` says `20191027.2325`, `occ-pkg.el` says `20190310.2156`. | both files |
| G5 | **Undeclared hard dependency.** `occ-mode.el` requires `core-keybindings` and `which-key`; neither is in `Cask` or `occ-pkg.el`. | `occ-mode.el:41-42` |
| G6 | **Stale accessors.** `occ-obj-avgrank` / `occ-obj-varirank` on `occ-ctx` call `occ-ctx-avgrank` / `occ-ctx-varirank`, which no struct defines → `void-function` if ever reached. | `occ-obj-accessor.el:676`, `occ-obj.el:233` |
| G7 | **Malformed stub call.** `occ-obj-list-p` invoked with 4 arguments. | `occ-property-methods.el:593` |
| G8 | **Duplicate generic.** `occ-obj-has-p` defined twice. | `occ-prop-utils.el:110`, `occ-prop-base.el:1097` |
| G9 | **`timebeing` increment unimplemented.** The `increment` operation signals `occ-error` for both `occ-obj-tsk` and `marker`. | `occ-property-methods.el:566-595` |
| G10 | **Day workflow unimplemented.** `occ-start-day`, `occ-show-up`, `occ-stop-day`, `occ-pack-up`, `occ-curr-tsk-continue-for`, `occ-continue-prev`, `occ-interrupt-clock-in`, `occ-do-clock-in-force`, `occ-obj-make-anonymous`, `occ-merge-unamed-task`, `occ-do-log-note`, `occ-do-curr-tsk-log-note`. | `occ-commands.el` |
| G11 | **Resolve-clock backend is placeholders.** Registration works; `occ-rl-clock-*`, `occ-rl-select-other-clock`, `occ-rl-capture+-helm-templates-alist` all ignore their arguments. | `occ-resolve-clock.el` |
| G12 | **Unnamed tasks accumulate.** `occ-merge-unamed-task` is a stub, so unnamed time is never folded back into named tasks. | `occ-commands.el:321` |
| G13 | **Dead package sources.** `Cask` sources `marmalade` (defunct) and a machine-local path `~/.xemacs/elpa/upload`. | `Cask` |
| G14 | **Spacemacs lock-in.** `occ-mode.el` cannot load in plain Emacs. | `occ-mode.el:41-42` |

## 3. Plan

### P0 — Make the repo verifiable (blocks everything else)

1. Provide an Emacs: container image or `apt install emacs-nox`; run `cask
   install`, then `cask exec emacs --batch -l occ.el -f occ-do-verify-objects`
   style load checks, plus `byte-compile` with warnings as errors.
2. Add a minimal `Makefile` target set (`deps`, `load`, `compile`, `test`) so the
   commands in `AGENTS.md` are one word each.
3. Record the first real load result — including which Spacemacs-only symbols
   must be stubbed outside Spacemacs.

*Done when:* `make load` and `make test` run green (or reproduce a known,
documented failure) on a clean checkout.

### P1 — Packaging correctness

1. Regenerate `Cask` `files` from `ls *.el`; drop `occ-deprecated.noel`.
2. Single-source the version: `occ-pkg.el` matches `Cask`.
3. Add `core-keybindings` / `which-key` (or document them as soft deps behind
   `with-eval-after-load`).
4. Remove dead `Cask` sources.

*Done when:* `cask build` produces a package containing every shipped file, and
a version bump touches one obvious place.

### P2 — Real test coverage

1. Property protocol round-trip: org drawer → occ value → org drawer, for each
   implemented property, including list-valued ones.
2. Rank: per-property score, inheritable vs non-inheritable aggregation,
   cache invalidation after a write.
3. Filters: threshold movement over a synthetic ranked set.
4. Reflection: `occ-obj-properties-to-edit` and friends return the property set
   that actually has methods.
5. Replace the placeholder `ert-occ-test`; keep the insinuation test.

*Done when:* the property, rank and filter layers have tests that fail if the
protocol regresses, and `make test` is the gate.

### P3 — Latent defect fixes

G6 (stale accessors — either add the slots or delete the methods), G7 (4-arg
call), G8 (duplicate generic). Small, independent, do first once P0 exists.

### P4 — Complete `timebeing` (G9)

Implement the `increment` operation for `timebeing` on `occ-obj-tsk` and
`marker`: adjust the entry's time value, write through `occ-do-operation`,
invalidate ranks. Reuse the existing `occ-obj-impl-default` (10 minutes when the
task is current) rather than inventing a new default.

### P5 — Day workflow (G10)

`occ-start-day` / `occ-stop-day` / `occ-show-up` / `occ-pack-up` are a lifecycle
around the clock engine: establish a day boundary, ensure a clock is running,
close it out. Design them on top of the existing gates (`occ-do-clock-in-curr-ctx`,
`occ-clock-out`) before writing code. `occ-do-clock-in-force` and
`occ-interrupt-clock-in` belong to the same slice. `occ-do-log-note` is a
prerequisite for the workflow notes.

### P6 — Resolve-clock backend (G11)

Fill in the `org-rl-intf` callbacks so `org-clock-resolve-advanced` can drive
OCC: predicate, clock-in, clock-out, other-clock selection, capture templates.

### P7 — Unnamed-task merge (G12)

`occ-merge-unamed-task`: select an unnamed task (or range), select a target
named task, move/merge the clock entries, then delete or archive the unnamed
heading. Needs the clock-history notes that `occ-do-clock-in` already writes.

### P8 — Optional: reduce Spacemacs lock-in (G14)

Guard the `core-keybindings` require and degrade to a plain prefix key when
Spacemacs is absent. Only worth doing if plain-Emacs use is a real target; it is
a non-goal today.

## 4. Verification strategy

- Load and byte-compile under `--batch`; treat new warnings as failures.
- ert suite as the regression gate (P2).
- `occ-do-verify-objects` against a fixture org file for property/org
  consistency after each property-layer change.
- Manual smoke test for the proactive path: two projects, switch buffers, watch
  the timed selector and the unnamed fallback.

## 5. Risks

| Risk | Mitigation |
|------|------------|
| Spacemacs-only symbols make batch loading impossible. | Stub the Spacemacs entry points in the test harness; keep `occ-mode.el` the only file that needs them. |
| Reflection over `cl--struct-*` / cl-generic internals is version-sensitive. | Pin the Emacs version used for verification; add a reflection test (P2.4) that fails loudly on Emacs upgrades. |
| Rank cache invalidation is easy to miss on new write paths. | Make "invalidate ranks" part of the `occ-do-operation` contract, and test it (P2.2). |
| Finishing stubs breaks the "not run ahead" discipline. | Implement in the order above; keep stubs signalling `occ-error` until their turn. |
