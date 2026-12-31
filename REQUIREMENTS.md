# REQUIREMENTS — OCC (Org Context Clock)

Requirements as reconstructed from `README.org`, `doc/vision.org`,
`doc/occ-design.org` and the code. Where this file and the code disagree, the
code wins and this file must be fixed.

## 1. Problem statement

Manual `org-clock` use fails in two ways:

1. **Forgetting to clock in.** The user works, and no clock is running.
2. **Clocking into the wrong task.** A clock runs, but it does not correspond to
   what the user is actually doing.

Both create unaccounted or mis-attributed time. Asking the user to remember, or
to pick from a large task tree, does not scale when work jumps between projects
many times per hour.

## 2. Functional requirements

| ID  | Requirement | Where |
|-----|-------------|-------|
| R1  | **Context capture.** Derive the current context (buffer, file, project root, git branch, time) from the environment with no user input. | `occ-prop-base.el`, `occ-property-methods.el` (`occ-obj-impl-get` on `occ-ctx`) |
| R2  | **Task context as properties.** Store a task's contextual requirements in its org drawer under `OCC_`-prefixed keys; list-valued properties are space-split. | `occ-prop-org.el`, `occ-obj-impl-to-org` / `from-org` |
| R3  | **Ranking.** Score every known task against the current context (per-property 0/100, aggregated). Property weights come from user-declared inequalities solved by calc, never from hard-coded constants. Cache per (task, context); invalidate on every write. | `occ-rank.el`, `occ-normalize-ineqs.el`, `occ-ranktbl` |
| R4  | **Proactive clock-in.** On buffer switch and idle — and not more often than every ~7 s, and only when the context actually changed — offer the tasks matching the new context. If the selection is quit, times out, or matches nothing, open the property editor so the user can make a task match. | `occ-obj-clock-method.el:263-292`, `occ-clock.el:266-330` |
| R5  | **Never unclocked.** If no task is associable, clock into an automatically created *unnamed task*. | `occ-unnamed.el`, `deps/org-clock-unnamed-task` |
| R6  | **Two-way sync.** *Match*: pick the task that fits the environment. *Checkout*: change the environment (open file/dir, switch branch) to fit the chosen task. | `occ-prop-gen-checkout-actions.el`, `occ-do-impl-checkout` |
| R7  | **Fast, timed selection UI.** Helm-based, keyboard-driven, auto-closing after a timeout. Tasks are shown in tree order (never rank-sorted, so parent-child structure survives), filtered by a movable rank threshold. `RET` exits only on selectable tasks: a row is selectable when its own rank passes, but displayed whenever its **subtree maximum** passes, so ancestors appear read-only purely to show hierarchy. | `occ-select.el`, `occ-helm-method.el:112-127`, `occ-filter-base.el:248-325` |
| R8  | **Minimal interruption.** Quiet mode, adaptive timeouts, ignored buffers/files, and no prompting from inside minibuffers or recursive edits. | `occ-config.el`, `occ-obj-clock-method.el` |
| R9  | **In-place property editing.** Edit a task's context properties in a temporary window on a cloned buffer, so the user's real position is untouched. | `occ-property-editor.el` |
| R10 | **Capture.** Create child tasks from org-capture+ templates, induct them as children of the target task, optionally clock in. | `occ-capture.el`, `occ-obj-simple.el`, `occ-helm-actions-config.el` |
| R11 | **Collection management.** Register org files and a collection spec (`:tree` / `:list`); discover and offer to add org files the user visits. | `occ.el`, `occ-obj-ctor.el` |
| R12 | **Open property protocol.** Adding a property must mean adding `cl-defmethod`s only — no class, registry or table edits. Supported property sets are derived at runtime by reflecting on method signatures. The shipped implementations (`occ-property-methods.el`) are an **example for the end user**, who may replace or extend them; core must not encode property policy, and must treat properties as a black box satisfying the protocol. The single permitted seam is default configuration: the priority lattice (`occ.el:248-259`) names seven sample properties, so it is **user configuration** and core must stop installing it from `occ-initialize` (G23). | `occ-cl-utils.el`, `occ-prop-base.el`, `occ-skeleton.txt`, `occ-property-methods.el`, `occ.el:248-259` |
| R13 | **Day workflow and clock-resolve integration.** Start/stop day, show-up, pack-up, continue, interrupt, merge unnamed, log note; register OCC as a backend of `org-clock-resolve-advanced`. | `occ-commands.el`, `occ-resolve-clock.el` — **declared, not implemented** |
| R14 | **Prioritised listing when nothing matches.** The list offered for editing ranks against **nil context** (not the live one) over the context-free properties, keeps rank > 0, then pivots a threshold — same engine as R7 but with the opposite `dir`. It should favour higher-level tasks so one property edit fixes a subtree. — **partly implemented**: nil-ctx ranking works (`occ-ctsk`), but the display half still ranks against the live context and the editor spec lacks `:positive` (G21, `PROJECT_UNDERSTANDING.md` §5.3, `UNMATCHED_SELECTOR.md`). The nil-ctx rank must cover **all** properties, each property's own rank method supplying its nil-ctx value; membership follows from reflection over `(occ-obj-tsk, null)` rank methods, so `currfile`/`root`/`git-branch` need such a method (value `0`) to take part (§5.2). | `occ-filter-config.el` (`occ-list-filters`), `occ-rank.el:594-600` |
| R15 | **One engine, two selection policies.** The clock-in selector and the property-editor selector must run through the same pipeline (`occ-obj-select` → `occ-obj-list-select` → `occ-obj-helm-act`) and the same filter engine, differing only in declarative policy: object type (`occ-ctxual-tsk` vs `occ-ctsk`), context (live vs nil), spec list, and `dir`. Rank values — including any preference for higher-level tasks — are user policy expressed in property methods, never in the engine. — **declared, not implemented** (G21). Requirements U1–U7, work items U-1…U-8 and acceptance criteria A1–A7: `UNMATCHED_SELECTOR.md`. | `occ-filter-base.el`, `occ-filter-config.el`, `occ-rank.el`, `UNMATCHED_SELECTOR.md` |

## 3. Non-functional requirements

- **N1 Portability.** Must load and run inside Spacemacs; `occ-mode.el`
  hard-requires `core-keybindings`. Loading outside Spacemacs is not a target.
- **N2 No magic numbers.** Rank priorities are solved from inequality specs
  (`occ-do-add-ineq`); changing a weight means changing a declaration.
- **N3 Naming.** `occ-obj-*` accessors, `occ-do-*` actions, `occ-run-*`
  launchers, `occ-make-*` (fresh) vs `occ-build-*` (coerce/reuse), `*occ-*` for
  global runtime state.
- **N4 Feature discipline.** "Do not run ahead": finish the base feature before
  adding the advanced one. Unimplemented features stay visible as stubs that
  signal `(occ-error "Implement it.")`; they are not silently deleted.
- **N5 Verifiability.** ert tests inline in `occ-test.el`; runtime consistency
  check `M-x occ-do-verify-objects`.
- **N6 Packaging.** MELPA recipe `recipes/occ` ships root `*.el`; `Cask` and
  `occ-pkg.el` must list the same files and the same version.

## 4. Assumptions and constraints

- Single interactive user, one Emacs instance, org-mode 9.6+.
- Runtime dependencies: helm, magit, org-capture+, switch-buffer-functions,
  org-onchange, plus the vendored packages in `deps/`.
- `deps/` is vendored upstream code: OCC fixes never edit it.
- No CI, no Makefile; the package manifest is `Cask`.

## 5. Acceptance criteria (observable)

1. Switching from a project buffer to another project's buffer eventually
   offers that project's tasks, ranked, with no user command.
2. A task with `OCC_ROOT` set matches files under that root; without a match the
   user is clocked into an unnamed task rather than left unclocked.
3. Editing a property through the editor changes the org drawer and invalidates
   the affected ranks.
4. Checkout of `currfile` / `root` / `git-branch` makes the environment match the
   task before clock-in.
5. Adding a new property requires only new `cl-defmethod`s, and it appears in the
   edit/checkout menus automatically.
