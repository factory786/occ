# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Version scheme: Emacs/MELPA style (`YYYYMMDD.HHMM`).

The clone used for this survey has a single grafted commit, so real release
history is unavailable. The baseline entry below records the state of the source
**as observed**, not a released version. It is the reference point future
entries diff against.

---

## [Unreleased]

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
  `deps/activity/archive/`, but **no file requires it** — only comments and
  `lwarn` log categories mention the name. The same goes for its neighbours
  `org-mail-misc` and `org-note-mail`. All three load if
  `-L deps/activity/archive` is added, but that directory is not on the default
  `load-path`, so the `Cask` entry cannot resolve from a clean checkout.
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
