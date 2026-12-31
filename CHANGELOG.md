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

- `REQUIREMENTS.md` — functional and non-functional requirements (R1–R13, N1–N6)
  and acceptance criteria, reconstructed from `README.org`, `doc/vision.org` and
  `doc/occ-design.org`.
- `GOALS.md` — vision, goals, non-goals, binding design principles and success
  criteria.
- `IMPLEMENTATION_PLAN.md` — layer-by-layer state map, defect inventory
  (G1–G18), phased plan (P0–P8), verification feasibility and strategy, risks.
  §4 records a real load attempt: what the environment can provide, the actual
  dependency closure, and what remains unverifiable by an agent.
- `CHANGELOG.md` — this file.

### Documented (not fixed)

Each of these is recorded in `IMPLEMENTATION_PLAN.md` §2 with its evidence.

- No executable verification: no `emacs`/`cask` in the environment, no CI, no
  Makefile. A load attempt after installing Emacs 30.1 is recorded in
  `IMPLEMENTATION_PLAN.md` §4.
- **The repo does not load.** `deps/org-capture+/org-capture+-lib.el` is missing
  from the tree (and from upstream), yet three files require it.
- `info+` and `org-onchange` are on neither GNU ELPA nor MELPA.
- `Cask` lists `org-onchange` (unused by root files) and omits `list-utils` and
  `elscreen` (both required).
- Org version drift: declared `9.6.9` vs `9.7.11` shipped with Emacs 30.1.
- Test suite is placeholder-only; `ert-occ-test` is marked `:expected-result
  :failed`.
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
