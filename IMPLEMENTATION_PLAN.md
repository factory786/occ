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

**Not verified by execution.** A load was attempted on 2026-12-31 (see §4) and
failed in the dependency closure, five requires deep, before any OCC code ran.
Everything below is a reading of the source, not a test result.

## 2. Known gaps and defects

Ordered by how much they block other work.

| # | Issue | Evidence |
|---|-------|----------|
| G1 | **No executable verification.** No emacs/cask in the environment; no CI, no Makefile. Emacs is installable, but the repo still does not load — see §4. | §4.1–4.2 |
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
| G15 | **A required vendored file is absent.** `org-capture+-lib.el` is missing from `deps/org-capture+/` — and from upstream too. Three files require it, so **nothing loads**. | `occ-macros.el:42`, `deps/org-capture+/org-capture+.el:37`, `deps/org-clock-resolve-advanced/org-rl-clock.el:32` |
| G16 | **Two dependencies are not publicly installable.** `info+` and `org-onchange` are on neither GNU ELPA nor MELPA. | §4.2 |
| G17 | **`Cask` does not describe the real dependency closure.** It lists `org-onchange` (no root file requires it; only `deps/lotus-utils/org-insert-utils.el` does) and omits `list-utils` and `elscreen`, both of which are required. | `Cask:77`, `occ-obj-ctor.el:84`, `deps/lotus-utils/lotus-utils.el` |
| G18 | **Org version drift.** `occ-pkg.el` declares org `9.6.9`; Emacs 30.1 ships `9.7.11`. The property-set reflection reads cl-generic internals, the most version-sensitive code in Emacs. | `occ-pkg.el`, `occ-cl-utils.el` |

## 3. Plan

### P0 — Make the repo load, then make it verifiable (blocks everything else)

Revised after the load probe in §4. The original P0 assumed the blocker was a
missing Emacs; it is not. The blocker is the dependency closure.

1. **Supply `org-capture+-lib.el`** (G15). Until this file exists nothing loads,
   not even to byte-compile. Either vendor it, or say where it lives, or reduce
   the three `require`s to whatever subset is genuinely used.
2. **Vendor `info+` and `org-onchange`** into `deps/` (G16). Neither is publicly
   installable, so no amount of `package-install` closes the gap.
3. **Get one clean batch load**, shimming `core-keybindings` outside Spacemacs
   (G5/G14). This is the first point at which any code executes.
4. **Pin Emacs and org** in a CI image, and record that green load as the
   baseline commit (G18). Without a recorded baseline an agent cannot tell a
   regression from a pre-existing break.
5. **Add a `Makefile`** (`deps`, `load`, `compile`, `test`) so the `AGENTS.md`
   commands are one word each, and `Cask`/`occ-pkg.el` describe the real closure
   (G3, G4, G17).

*Done when:* `make load` succeeds from a clean checkout on a pinned Emacs, and
`make test` runs (green, or failing only on tests that are themselves the work).

*Not in P0:* making OCC load in plain Emacs. That is P8 and a non-goal today; a
stub is enough to get batch verification.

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

## 4. Verification feasibility

What an AI agent can and cannot establish about this project, measured by
attempting an actual batch load on 2026-12-31 (Debian 13, `emacs-nox` 30.1, org
9.7.11, GNU ELPA + MELPA reachable).

### 4.1 What was proven to work

- Emacs installs in minutes from Debian; network access to GNU ELPA, MELPA and
  GitHub is fine. "No Emacs in the container" is not the obstacle.
- These install cleanly from MELPA and are not a problem: `dash`, `s`,
  `switch-buffer-functions`, `helm`, `magit`, `list-utils`, `elscreen`.
- Byte-compiling and `--batch` ert work in principle, and shims can be injected
  through an extra `-L` directory without touching the tree.

### 4.2 The dependency closure, as it actually loads

`occ.el` → `occ-obj-ctor` → `occ-obj-common` → `occ-prop-intf` →
`occ-util-common` → (`eval-when-compile`) `org-misc-utils-lotus`. Loading dies
five requires deep, before any OCC code runs.

| Feature | Required by | Source | Status |
|---------|-------------|--------|--------|
| `org-capture+-lib` | `occ-macros.el:42`, `deps/org-capture+/org-capture+.el:37`, `deps/org-clock-resolve-advanced/org-rl-clock.el:32` | **should be** vendored in `deps/org-capture+/` | **file absent**; 404 upstream at `sharad/occ` too |
| `info+` | `deps/lotus-utils/org-misc-utils-lotus.el:45` | ELPA | **unavailable** on GNU ELPA and MELPA |
| `org-onchange` | `deps/lotus-utils/org-insert-utils.el` (no root file) | ELPA | **unavailable** on GNU ELPA and MELPA |
| `core-keybindings` | `occ-mode.el:42`, reached from `occ.el:51` | Spacemacs distribution | **not a package**; needs a stub |
| `list-utils` | `occ-obj-ctor.el:84` | MELPA | installable, but missing from `Cask` |
| `elscreen` | `deps/lotus-utils/{lotus-utils,lotus-misc-utils,org-misc-utils-lotus}.el` | MELPA | installable, but missing from `Cask` |
| `helm`, `magit`, `dash`, `s`, `switch-buffer-functions` | various | MELPA | installable |

Consequence: three of the load-blocking features cannot be obtained from any
public archive, and one is a file that is missing from the repository itself.
Reaching a first execution requires hand-written shims — which is exactly the
kind of scaffolding that makes any later "it loads" claim untrustworthy unless
the shims are checked in and reviewed.

### 4.3 What stays out of reach even with a perfect environment

1. **Temporal and interactive behavior — the product's core.** OCC's value is in
   idle timers, adaptive timeouts (3 s / 17 s / 30 s), buffer-switch hooks, helm
   sessions that auto-close, and minibuffer-recursion guards. `--batch` has no
   idle time and no key events, and there is no X server (no Xvfb installed). An
   agent can exercise the *decisions*, not the *experience*.
2. **No ground truth.** No CI, no green baseline, placeholder tests (G2). The
   agent cannot distinguish "I broke it" from "it was already broken". This is
   the most limiting factor, and it is a process gap, not a tooling gap.
3. **Subjective criteria.** "Minimal intervention", "does not distract the
   workflow" are in `GOALS.md` and cannot be asserted by a test. Only a human
   judge closes those.
4. **Reflection fragility.** `occ-cl-utils.el` reads `cl--struct-*` and
   cl-generic internals against a declared org 9.6.9 and an installed 9.7.11 on
   Emacs 30.1 — five years newer than the code. Whether the property sets still
   derive correctly is unknowable without running it, and everything downstream
   depends on that layer.
5. **Spacemacs as the real runtime.** The true target is a config distribution,
   not a package. Reproducing it faithfully is out of scope for verification.

### 4.4 What would close the gap

- P0 items 1–4: supply the missing file, vendor the unobtainable packages, get
  one clean batch load, record it as a baseline.
- **A batch harness with injected fakes.** The clock engine's gates are pure
  predicates — `occ-obj-try-to-clock-in-p`, `occ-obj-consider-for-clockin-in-p`,
  `occ-obj-current-unassociated-p`, `occ-obj-try-current-if-unassociated-p` — and
  the rank/filter layer is arithmetic over structs. If the timer scheduler and
  the helm selector are injected rather than called, most of the engine becomes
  deterministically testable headlessly. This is the single change that would
  move the majority of the logic from "agent cannot verify" to "agent can
  verify", leaving only UX and real-time feel to a human.

## 5. Verification strategy

- Load and byte-compile under `--batch` on a pinned Emacs; treat new warnings as
  failures. Blocked until P0 items 1–4 are done (§4.2).
- ert suite as the regression gate (P2).
- `occ-do-verify-objects` against a fixture org file for property/org
  consistency after each property-layer change.
- Predicate-level tests with an injected selector for the clock gates (§4.4).
- Manual smoke test for the proactive path: two projects, switch buffers, watch
  the timed selector and the unnamed fallback. Human-only.

## 6. Risks

| Risk | Mitigation |
|------|------------|
| The missing `org-capture+-lib.el` is unfixable from public sources. | Ask the maintainer; failing that, reduce the three `require`s to the subset actually used. |
| Unobtainable deps (`info+`, `org-onchange`) are never vendored. | Vendor them in `deps/` like the other eleven packages; they are small. |
| Hand-written shims silently diverge from Spacemacs behavior. | Check the shims into the repo and review them; keep them in one file. |
| Spacemacs-only symbols make batch loading impossible. | Stub the Spacemacs entry points in the test harness; keep `occ-mode.el` the only file that needs them. |
| Reflection over `cl--struct-*` / cl-generic internals is version-sensitive. | Pin the Emacs version used for verification; add a reflection test (P2.4) that fails loudly on Emacs upgrades. |
| Rank cache invalidation is easy to miss on new write paths. | Make "invalidate ranks" part of the `occ-do-operation` contract, and test it (P2.2). |
| Finishing stubs breaks the "not run ahead" discipline. | Implement in the order above; keep stubs signalling `occ-error` until their turn. |
| An agent reports "verified" on the strength of a shimmed load. | Any claim must name the shims used and the Emacs/org versions. |
