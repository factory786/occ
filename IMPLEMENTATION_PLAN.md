# IMPLEMENTATION PLAN — OCC

Survey snapshot: 2026-12-31. 63 root `*.el` files, ~20.7k lines; 12 vendored
packages in `deps/`; 12 MELPA recipes. Single grafted commit in this clone, so
no usable history — the state below was read from the source.

**Behavioural model lives in `PROJECT_UNDERSTANDING.md`** (trigger → association
→ selection → outcome pipeline, the rank formula, and the filter policy). This
file covers state and gaps; read that one to understand *how* a clock-in happens.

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

**Verified by execution, with one shim.** As of `2fea9c0` the package loads and
byte-compiles under Emacs 30.1 / org 9.7.11 using MELPA deps plus a single shim
for Spacemacs' `core-keybindings` — see §4 for exactly what was needed and what
the result does and does not prove.

## 2. Known gaps and defects

Ordered by how much they block other work.

| # | Issue | Evidence |
|---|-------|----------|
| G1 | **No regression gate.** No CI, no Makefile, no recorded baseline. A load and compile now work (§4.1), but nothing pins them. | §4.1 |
| G2 | **The test suite cannot be green as written.** `ert-occ-test` is `(should t)` marked `:expected-result :failed`, so it reports "PASSED unexpectedly"; `ert-occ-test-match-prop-method-args` fails outright; `ert-occ-test-occ-insinuated` needs `occ-insinuate` to have run. | §4.5 |
| G3 | **`Cask` file list is incomplete.** 14 shipped files are missing, and `occ-deprecated.noel` is listed but absent. | `Cask` vs `ls *.el` |
| G4 | **Version drift.** `Cask` says `20191027.2325`, `occ-pkg.el` says `20190310.2156`. | both files |
| G5 | **Undeclared hard dependency.** `occ-mode.el` requires `core-keybindings` and `which-key`; neither is in `Cask` or `occ-pkg.el`. | `occ-mode.el:41-42` |
| G6 | **Stale accessors, confirmed at runtime.** `occ-obj-avgrank` / `occ-obj-varirank` on `occ-ctx` call `occ-ctx-avgrank` / `occ-ctx-varirank`, which no struct defines; `(fboundp 'occ-ctx-avgrank)` → `nil` while `(fboundp 'occ-obj-avgrank)` → `t`. A `void-function` the moment that path is reached. | `occ-obj-accessor.el:676`, `occ-obj.el:233`, §4.1 |
| G7 | **Malformed stub call.** `occ-obj-list-p` invoked with 4 arguments. | `occ-property-methods.el:593` |
| G8 | **Duplicate generic.** `occ-obj-has-p` defined twice. | `occ-prop-utils.el:110`, `occ-prop-base.el:1097` |
| G9 | **`timebeing` increment unimplemented.** The `increment` operation signals `occ-error` for both `occ-obj-tsk` and `marker`. | `occ-property-methods.el:566-595` |
| G10 | **Day workflow unimplemented.** `occ-start-day`, `occ-show-up`, `occ-stop-day`, `occ-pack-up`, `occ-curr-tsk-continue-for`, `occ-continue-prev`, `occ-interrupt-clock-in`, `occ-do-clock-in-force`, `occ-obj-make-anonymous`, `occ-merge-unamed-task`, `occ-do-log-note`, `occ-do-curr-tsk-log-note`. | `occ-commands.el` |
| G11 | **Resolve-clock backend is placeholders.** Registration works; `occ-rl-clock-*`, `occ-rl-select-other-clock`, `occ-rl-capture+-helm-templates-alist` all ignore their arguments. | `occ-resolve-clock.el` |
| G12 | **Unnamed tasks accumulate.** `occ-merge-unamed-task` is a stub, so unnamed time is never folded back into named tasks. | `occ-commands.el:321` |
| G13 | **Dead package sources.** `Cask` sources `marmalade` (defunct) and a machine-local path `~/.xemacs/elpa/upload`. | `Cask` |
| G14 | **Spacemacs lock-in.** `occ-mode.el` cannot load in plain Emacs. | `occ-mode.el:41-42` |
| G15 | ~~**A required vendored file is absent.**~~ **Resolved** in `8e6fb24`, which added `deps/org-capture+/org-capture+-lib.el` (1127 lines). The package now loads. | `deps/org-capture+/org-capture+-lib.el` |
| G16 | **`info+` is vendored; `org-onchange` is vendored but entirely unused.** `deps/info+/info+.el` (391 KB, Drew Adams) satisfies the require at `deps/lotus-utils/org-misc-utils-lotus.el:45` and loads from the tree. It still shadows the builtin `outline-invisible-p` with an identical implementation, so dropping the `require` upstream in `lotus-utils` remains the cleaner fix. `deps/activity/archive/{org-onchange,org-mail-misc,org-note-mail}.el` load, but **no file requires them and none of the 23 functions they define is called anywhere in the repo**. Moving them to `deps/activity/` would put them on `load-path` but would also ship them inside the `activity` MELPA package (`recipes/activity`: `:files ("deps/activity/*.el")`), and still would not make `Cask:77` resolve — that line needs deleting, not relocating. | `deps/info+/`, `deps/activity/archive/`, `Cask:77`, `recipes/activity` |
| G17 | **`Cask` does not describe the real dependency closure.** Missing `list-utils`, `elscreen`, `session`, `undo-tree`, all of which the load requires; and it lists `org-onchange`, which nothing requires (G16). | `Cask`, §4.2 |
| G18 | **Org version drift, and it bites.** `occ-pkg.el` declares org `9.6.9`; Emacs 30.1 ships `9.7.11`. The reflection test fails on this stack (G20). | `occ-pkg.el`, §4.5 |
| G19 | **356 byte-compile warnings, 0 errors.** 276 are unused-argument/variable noise; the rest include two hard arity errors (`occ-util-plist-mapcar`, `org-entry-delete`), four duplicate function definitions, and 39 unknown-function / free-variable references. | §4.4 |
| G20 | **The reflection test fails for a knowable reason.** `ert-occ-test-match-prop-method-args` calls `occ-obj-cl-method-sigs-matched-arg` with an `occ-ctx`, but only the `(args cons)` method is active; the `(ctx occ-ctx)` variant it needs is commented out directly below it. | `occ-prop-base.el:122`, `occ-obj-common.el:344-350` |
| G21 | **Editor-list prioritisation is half-wired.** Core defects: (a) `rank-display-fn` defaults to `occ-obj-rank-max-decendent`, which on a `ctsk` uses the **stored live ctx** (`occ-rank.el:570-575`), giving 0 for unmatched tasks — so with `dir = nil` the display test `pivot >= 0` always passes and nothing is pruned; (b) no `(ctx null)` method for `occ-obj-rank-max-decendent-with` (`occ-rank.el:393`); (c) the editor spec is `(nil :incremental :identity)` with no `:positive` (`occ-filter-config.el:125`), unlike `occ-match-filters`; (d) `occ-list-filters` is defined three times, only the last effective. The nil-ctx *ranking* itself works: the list builds `occ-ctsk` and `occ-obj-rank` on a `ctsk` ranks with nil (`occ-rank.el:594-600`). Fix list: `PROJECT_UNDERSTANDING.md` §5.7 and `UNMATCHED_SELECTOR.md` §4 (work items U-1…U-6). | `occ-filter-config.el`, `occ-rank.el`, `occ-filter-base.el` |
| G22 | **The user-file contract is undocumented, and the example under-demonstrates it.** `occ-property-methods.el` is the end user's implementation file — an initial example of the property protocol, meant to be replaced or extended — but neither its Commentary nor `doc/occ-property-methods.org` says so; both read as core. Decided (Q11): both must state it. Only 6 of 9 rank-capable properties demonstrate the `(ctx null)` rank case, and no property demonstrates a *level*-style rank policy, so the two patterns a user must copy are incompletely shown; a `level` property may be added as a worked example in **both** the shipped file and `occ-skeleton.txt` (Q10, Q15). | `occ-property-methods.el`, `doc/occ-property-methods.org` |
| G23 | **(FUTURE REQUIREMENT — decide and implement later.) Core installs the priority lattice, which belongs to the user.** `occ-initialize` calls `occ-do-priority-initialize` (`occ.el:325`), which hard-codes the `occ-do-add-ineq` chain for seven sample properties (`occ.el:248-259`). That is the one place where core names concrete properties, and it contradicts the black-box rule. Decided (Q12): the lattice is user configuration; the shape is deferred (Q13). Options: — a user-defined `occ-do-priority-initialize` that core stops calling, a `defcustom` of ineq specs, or an example block in the user's property file. See `PROJECT_UNDERSTANDING.md` §1.5 and §7. | `occ.el:248-259`, `occ.el:325` |

**Naming convention, not a defect.** The filter direction is `dir` inside the small functions (`occ-obj-filter-comparator` / `-incrementor` / `-decrementor`) and `filter-dir` at larger scope (dynamic-filter slot, `:filter-dir` keyword, recursive builder); the leading bare `t`/`nil` of a spec list is what sets it. Each function is internally consistent, so both names stay (Q14). `dir` and `filter-dir` are the same parameter — see `PROJECT_UNDERSTANDING.md` §4.3.

## 3. Plan

### P0 — Make the repo load, then make it verifiable (blocks everything else)

Revised twice. The first version assumed the blocker was a missing Emacs; the
second assumed a missing vendored file. Both are now supplied, and the load and
compile succeed (§4.1). What remains is making that result reproducible and
trustworthy.

1. ~~Supply `org-capture+-lib.el`~~ — done upstream in `8e6fb24` (G15).
2. **Commit the last shim** — `core-keybindings`, now the only one — in a single
   reviewed file that stubs `spacemacs/set-leader-keys-for-minor-mode`. A green
   load that depends on an untracked `/tmp` file proves nothing to the next
   person. `info+` no longer needs one: it is vendored at `deps/info+/`.
3. **Declare the real dependency set** in `Cask`/`occ-pkg.el`: add `list-utils`,
   `elscreen`, `session`, `undo-tree`, `el-mock`; drop `org-onchange` (G17).
4. **Pin Emacs and org** in a CI image and record the current load/compile as the
   baseline commit (G1, G18). This is the item that converts "it loaded once on
   someone's machine" into a regression gate.
5. **Add a `Makefile`** (`deps`, `load`, `compile`, `test`) so the `AGENTS.md`
   commands are one word each, and fix the `Cask` file list (G3, G4).
6. **Get the suite to a meaningful green** (G2): flip or delete the `(should t)`
   self-test, decide the fate of the reflection test (G20), and let the
   insinuation test run after `occ-insinuate` rather than assuming it.

*Done when:* `make load && make compile && make test` reproduces from a clean
checkout on a pinned Emacs, with the shims in-tree and reviewed.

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

### P9 — Unified dual-policy selector (R14/R15, G21)

Full requirement, design, acceptance criteria and traceability:
**`UNMATCHED_SELECTOR.md`**. Summary of the ordered work:

1. **U-1** one `occ-list-filters` definition (drop the dead twins at
   `occ-filter-config.el:114,120`).
2. **U-2** `(ctx null)` method for `occ-obj-rank-max-decendent-with`.
3. **U-3** make a `ctsk`'s display rank use nil ctx, restoring the select/display
   scale invariant.
4. **U-4** editor spec becomes `(nil :positive :incremental :identity)`.
5. **U-5** confirm read-only ancestors in the editor list.
6. **U-6** decide `:positive` vs `:non-negative` — open, see
   `UNMATCHED_SELECTOR.md` §5.1 (`:positive` alone can empty the list for a fresh
   org file; recommendation is a fallback).
7. **U-7** optional user-layer `level` property as a worked example.
8. **U-8** mirror the two policies and the invariant into `doc/occ-design.org`.

Definition of done and the headless verification plan are in that file (§7, §9).

## 4. Verification feasibility

What an AI agent can and cannot establish about this project, measured by two
batch attempts on 2026-12-31 (Debian 13, `emacs-nox` 30.1, org 9.7.11, GNU ELPA
+ MELPA reachable). The first failed in the dependency closure; the second, after
`8e6fb24` supplied the missing file, succeeds.

### 4.1 What works now

Measured on 2026-12-31: Debian 13, `emacs-nox` 30.1, bundled org 9.7.11, GNU
ELPA + MELPA reachable.

- **Load**: `emacs --batch -L . -L deps/* -l occ.el` succeeds.
  `(featurep 'occ)` → `t`, and 1285 `occ-*` functions are defined.
- **Compile**: `batch-byte-compile occ*.el` exits 0 with **0 errors, 356 warnings**
  (§4.4).
- **Test**: `ert-run-tests-batch-and-exit` runs 4 tests — 1 passes, 3 unexpected
  (§4.5).
- What that cost: 10 MELPA installs (`dash`, `s`, `switch-buffer-functions`,
  `helm`, `magit`, `list-utils`, `elscreen`, `session`, `undo-tree`, `el-mock`)
  and 1 hand-written shim (`core-keybindings`).

Caveat that must travel with any "it works" claim: this is **one** Emacs/org
pair, on a stack years newer than the code, with one shim standing in for a
Spacemacs core file that is not a package at all. It shows the code is not
fundamentally broken; it does not show it behaves correctly.

### 4.2 The dependency closure, as it actually loads

The chain is `occ.el` → `occ-obj-ctor` → `occ-obj-common` → `occ-prop-intf` →
`occ-util-common` → (`eval-when-compile`) `org-misc-utils-lotus`. Before
`8e6fb24` it died there, five requires deep, on `info+`. It now completes.

| Feature | Required by | Source | Status |
|---------|-------------|--------|--------|
| `org-capture+-lib` | `occ-macros.el:42`, `deps/org-capture+/org-capture+.el:37`, `deps/org-clock-resolve-advanced/org-rl-clock.el:32` | vendored | **fixed** in `8e6fb24` (1127 lines) |
| `info+` | `deps/lotus-utils/org-misc-utils-lotus.el:45` | vendored at `deps/info+/` | **resolved**; verified loading from the tree. Still shadows the builtin `outline-invisible-p` with an identical implementation — dropping the `require` upstream is cleaner |
| `org-onchange` | **nothing** | vendored at `deps/activity/archive/` | **loadable but unused.** `(require 'org-onchange)` succeeds with `-L deps/activity/archive`, as do `org-mail-misc` and `org-note-mail`, but **0 of their 23 `defun`s is called anywhere** and nothing requires them. Relocating them to `deps/activity/` would put them on `load-path` at the cost of shipping them in the `activity` MELPA tarball (`recipes/activity`: `:files ("deps/activity/*.el")`), and would still not make `Cask:77` resolve. That line needs deleting, not relocating |
| `core-keybindings` | `occ-mode.el:42`, reached from `occ.el:51` | [Spacemacs core](https://github.com/syl20bnr/spacemacs/blob/develop/core/core-keybindings.el) | **not a package**; a stub is the only option. Real use is `spacemacs/set-leader-keys-for-minor-mode` (`occ-mode.el:123`), so a faithful stub no-ops that macro rather than being empty |
| `list-utils` | `occ-obj-ctor.el:84` | MELPA | installed; **undeclared** in `Cask` |
| `elscreen` | `deps/lotus-utils/{lotus-utils,lotus-misc-utils,org-misc-utils-lotus}.el` | MELPA | installed; **undeclared** |
| `session` | `occ-debug-method.el` | MELPA | installed; **undeclared** |
| `undo-tree` | `occ-debug-method.el` | MELPA | installed; **undeclared** |
| `el-mock` | `occ-test.el`, `occ-prop-base.el` (dev dep, loaded at runtime) | MELPA | installed; declared as development only |
| `helm`, `magit`, `dash`, `s`, `switch-buffer-functions` | various | MELPA | installed, declared |

Consequence: one shim remains, and it is unavoidable — Spacemacs core is a config
distribution file, not something `package-install` can fetch. The vendored
`deps/info+/` removed the other. An untracked shim in `/tmp` still is not
verification; P0 item 2 is to put it in-tree.

### 4.3 What stays out of reach even with a perfect environment

1. **Temporal and interactive behavior — the product's core.** OCC's value is in
   idle timers, adaptive timeouts (3 s / 17 s / 30 s), buffer-switch hooks, helm
   sessions that auto-close, and minibuffer-recursion guards. `--batch` has no
   idle time and no key events, and there is no X server (no Xvfb installed). An
   agent can exercise the *decisions*, not the *experience*.
2. **No ground truth.** The load now succeeds, but nothing pins it: no CI, no
   recorded baseline. An agent can observe the current state but still cannot
   tell "I broke it" from "it was already broken". This is the most limiting
   factor, and it is a process gap, not a tooling gap.
3. **Subjective criteria.** "Minimal intervention", "does not distract the
   workflow" are in `GOALS.md` and cannot be asserted by a test. Only a human
   judge closes those.
4. **Reflection fragility — now measured, and it fails.** `occ-cl-utils.el` reads
   `cl--struct-*` and cl-generic internals against a declared org 9.6.9 and an
   installed 9.7.11 on Emacs 30.1. The one test aimed at that layer does not pass
   (§4.5, G20), so property-set derivation on modern Emacs is an open question
   rather than a hypothetical one — and everything downstream depends on it.
5. **Spacemacs as the real runtime.** The true target is a config distribution,
   not a package. Reproducing it faithfully is out of scope for verification.

### 4.4 Byte-compile result (G19)

`batch-byte-compile occ*.el` over all 63 root files, after loading `occ.el` with
`deps/` on `load-path` **and** `.elc` output redirected to a temp dir (otherwise
the compile picks up its own stale output and the counts shift): **exit 0, 0
errors, 356 warnings.** 62 `.elc` are produced; `occ-version.el` opts out with
`no-byte-compile: t`. One warning comes from `deps/`. By kind:

| Count | Warning |
|-------|---------|
| 230 | Unused lexical argument |
| 46 | Unused lexical variable |
| 23 | Function not known to be defined |
| 16 | Reference to free variable |
| 8 | Docstring wider than 80 characters |
| 6 | Value from call unused |
| 4 | Function defined multiple times in this file |
| 3 | Obsolete function |
| 2 | Obsolete macro |
| 2 | Called with 3 arguments, but accepts only 2 |
| 2 | Deprecated positional args to `define-minor-mode` |
| 2 | Non-symbol arguments to `cl-defgeneric` |

The unused-argument, unused-variable and docstring rows are noise. The rest are
named defects, and four are worth acting on without further thought:

| Finding | Where |
|---|---|
| `occ-util-plist-mapcar` called with 3 arguments, accepts 2 | `occ-obj-ctor.el:155` |
| `org-entry-delete` called with 3 arguments, accepts 2 | `occ-prop-org.el:107` |
| `occ-cl-method-param-signs`, `occ-cl-method-param-case` each defined twice | `occ-cl-utils.el:341,350` |
| `occ-list-filters` defined **three times** (two warnings) | `occ-filter-config.el:114,120,125` |

The first two are hard arity errors: `wrong-number-of-arguments` the moment the
path runs. The duplicates mean the earlier definitions are dead — a copy-paste
edit that changed one and not the others. For `occ-list-filters` this is not
cosmetic: the *third* definition is the effective one, so an edit to the first
two changes nothing and looks like a code bug (see G21). Add the obsolete-`helm` call (`helm-mark-
current-line` → `helm-select-current-line`, `occ-helm-method.el:98`) and the 39
unknown-function / free-variable references, and that is the triage list.

### 4.5 Test result (G2, G20)

4 tests, 1 result as expected, 3 unexpected:

| Test | Result | Reading |
|------|--------|---------|
| `occ-test-stats-mode` | passed | genuinely green |
| `ert-occ-test` | **passed unexpectedly** | it is `(should t)` marked `:expected-result :failed`, so a "pass" is reported as a failure. Self-test marker that must be flipped or deleted. |
| `ert-occ-test-match-prop-method-args` | **failed** | `cl-no-applicable-method`: the test passes an `occ-ctx` as the third argument, but the `(ctx occ-ctx)` method it needs is commented out at `occ-obj-common.el:344-350`; only the `(args cons)` variant is active. The test was never updated when the method was replaced. |
| `ert-occ-test-occ-insinuated` | **failed** | asserts `occ-insinuate` already ran; in batch nothing calls it. A harness problem, not a code defect. |

So of three "unexpected" results, one is a mislabelled self-test, one is a
harness gap, and one is a genuine inconsistency between a test and the method it
targets. None of the three is evidence of a broken clock engine.

### 4.6 What would close the gap

- P0 items 2–5: check the shims in, declare the real deps, pin Emacs/org, record
  the baseline. That converts this one-off run into a gate.
- **Triage the 39 unknown-function / free-variable warnings** (§4.4). Cheap, mechanical, and the
  likeliest source of real latent breakage.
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
  failures. Both now pass (§4.1); the gate is missing, not the capability.
- ert suite as the regression gate (P2), once the three mislabelled or
  harness-limited tests in §4.5 are settled.
- `occ-do-verify-objects` against a fixture org file for property/org
  consistency after each property-layer change.
- Predicate-level tests with an injected selector for the clock gates (§4.6).
- Manual smoke test for the proactive path: two projects, switch buffers, watch
  the timed selector and the unnamed fallback. Human-only.

## 6. Risks

| Risk | Mitigation |
|------|------------|
| The missing `org-capture+-lib.el` was unfixable from public sources. | Resolved upstream (`8e6fb24`); keep vendored deps complete so this cannot recur. |
| `info+` stays required by `deps/lotus-utils`. | It is not unobtainable (EmacsWiki), just redundant on Emacs 27+. Drop the `require` upstream in `lotus-utils`; per `AGENTS.md`, `deps/` is not ours to patch. |
| A stub for `core-keybindings` diverges from Spacemacs behavior. | Stub `spacemacs/set-leader-keys-for-minor-mode` as a no-op in one reviewed file, and keep `occ-mode.el` the only consumer. |
| Spacemacs-only symbols make batch loading impossible. | Stub the Spacemacs entry points in the test harness; keep `occ-mode.el` the only file that needs them. |
| Reflection over `cl--struct-*` / cl-generic internals is version-sensitive. | Pin the Emacs version used for verification; add a reflection test (P2.4) that fails loudly on Emacs upgrades. |
| Rank cache invalidation is easy to miss on new write paths. | Make "invalidate ranks" part of the `occ-do-operation` contract, and test it (P2.2). |
| Finishing stubs breaks the "not run ahead" discipline. | Implement in the order above; keep stubs signalling `occ-error` until their turn. |
| An agent reports "verified" on the strength of a shimmed load. | Any claim must name the shims used and the Emacs/org versions. |
