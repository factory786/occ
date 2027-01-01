# PROJECT_UNDERSTANDING

What OCC does **now**, what it is **meant** to do, and where the two diverge.

Every claim below is annotated with the code that implements it. Status labels:

- **[WORKS]** — read in the code, consistent with the author's description.
- **[WORKS, OFF]** — implemented but disabled by default or unreachable.
- **[GAP]** — described as intended, not implemented.
- **[WRONG]** — the author's description does not match the code; the code is
  quoted so the description can be corrected.
- **[USER-LAYER]** — not implemented *in the shipped example property file*.
  Core is not at fault; the end user supplies these methods (§1.5).

Companion docs: `REQUIREMENTS.md` (R1–R15), `GOALS.md` (goal register),
`IMPLEMENTATION_PLAN.md` (gaps G1–G23, milestone registry §7), `WORKFLOW.md`
(process), `UNMATCHED_SELECTOR.md` (next requirement), `CHANGELOG.md`,
`doc/occ-design.org` (canonical design).

## Contents

| Section | Answers |
|---|---|
| §0 | Why a complete package goes unused — the two reasons, in the author's words |
| §1 | The author's vocabulary mapped onto code symbols |
| §1.5 | The two layers: core framework vs the end user's property file |
| §2 | The five gates a context passes before a clock-in happens |
| §3 | What "matching" means: the rank formula and the priority lattice |
| §4 | The filter engine: thresholds, two rank functions, `dir`, chain composition |
| §5 | The editor list (`HELM-UNMATCHED-TSK-SELECTOR`): what it does, what breaks, fix order |
| §6 | Proposed / expected working — the settled target model |
| §7 | Fifteen settled decisions and one deferred question |

Read §1.5 before §5: the layer split decides what counts as a defect.

---

## 0. Why the package is installed but unused

Recorded from the author, and confirmed by the code:

1. **Not enough useful contextual properties.** The framework is complete (R12),
   but the shipped *catalogue* is ten sample properties (`currfile`, `root`,
   `git-branch`, `timebeing`, `status`, `key`, `current-clock`, `subtree`,
   `deadline`, `scheduled`). Since the property implementations are the end
   user's file (§1.5), this is content in the user layer, not an architecture
   gap — the framework makes adding one cheap, but nothing ships the properties a
   particular user actually needs.
2. **The context→task selection UX is the hard, unsolved part.** This document
   is mostly about that.

---

## 1. Vocabulary: the author's names vs the code

The design is described in terms of two interactive "selectors". In the code
there is **one selection pipeline** parameterised by a *filter policy*, and
"unmatched" is not a sibling selector — it is the property-editor path.

| Author's name | Code |
|---|---|
| context matching / rank | `occ-obj-rank`, `occ-obj-calculate-rank` (`occ-rank.el`) |
| HELM-MATCHED-TSK-SELECTOR | `occ-obj-select` on `occ-ctx` (`occ-select.el:182`) with `occ-match-filters` (`occ-filter-config.el:139`) |
| CONTEXT-MATCHED-TASKS-HELP-SELECTOR | same thing — `occ-obj-helm-select-buffer` (`occ-select.el:60`) is the helm buffer it opens |
| HELM-UNMATCHED-TSK-SELECTOR | `occ-obj-safe-ignore-quit-properties-window-editor` (`occ-property-editor.el:600`) with `occ-list-filters` (`occ-filter-config.el:125`), i.e. the **property editor's** task list |
| "non-selectable parents shown for hierarchy" | display rank = `occ-obj-rank-max-decendent`, select rank = `occ-obj-rank`; RET gated by `occ-obj-tsk-selectable` |
| dynamic threshold | `occ-static-filter` → `occ-obj-dyn-filter` pivot, keys `M-<up>`/`M-<down>` |

The rest of this document uses the code names.

---

## 1.5 Two layers: the protocol and the property implementations

This distinction governs every status label below, and it was not written down
anywhere in the repo until now.

**Core (the framework).** Object model, rank arithmetic, filter engine, helm UI,
clocking, capture, reflection. It knows *no* concrete property by design; it
works through the `impl` generics.

**Property implementations (`occ-property-methods.el`).** The implementation layer
of the property protocol, tangled from `doc/occ-property-methods.org`. For each
property symbol it supplies `cl-defmethod`s on the `(eql PROP)` specializers of:

```
occ-obj-impl-occ-prop-p   occ-obj-impl-prop=       occ-obj-impl-rank
occ-obj-impl-get          occ-obj-impl-list-p     occ-obj-impl-to-org
occ-obj-impl-from-org     occ-obj-impl-propfmt    occ-obj-impl-require-p
occ-obj-impl-default      occ-obj-impl-inheritable-p
occ-do-impl-operation     occ-do-impl-checkout
```

**Author's rule: this file is the end user's file.** It ships as an initial,
essential *example* of the protocol. Users are expected to write their own
property methods and return whatever rank they consider right. For the project
these are a **black box that must satisfy the protocol only**.

Sample properties shipped (`occ-property-methods.el`): `currfile`, `root`,
`git-branch`, `timebeing`, `status`, `key`, `current-clock`, `subtree`,
`deadline`, `scheduled`, plus the non-rank helpers `file` and `increment`.

Consequences:

1. **Rank values are user policy, not core policy.** Anything of the form "should
   this rank higher?" — including parents-first ordering by tree level — is
   decided inside a property's rank method (Q1/Q3). Core must not hard-code it,
   and neither should this document prescribe it. Adding a `level` property with
   its own rank method is the sanctioned way to express it, not a core change.
2. **A property's participation is self-declaring.** Membership in the ctx or
   nil-ctx rank set follows from which methods exist (§5.2), so "missing" a
   property in a list is not a core bug — it is either a deliberate omission in
   the user file or an example that has not been written yet.
3. **One seam, and it is a real one.** Core *does* name sample properties in its
   default configuration: `occ-do-priority-initialize` (`occ.el:248-259`) declares
   the priority lattice for `root`, `key`, `status`, `currfile`, `timebeing`,
   `current-clock`, `git-branch`, and it is called by core from `occ-initialize`
   (`occ.el:325`). A user who renames or drops those properties must adjust the
   defaults too. **Author's decision (Q12): the lattice is user configuration**, so
   core should stop installing it and ship it as an editable example (G23).
   Everything else is a genuine black box — the property names inside
   `(occ-testing ...)` blocks (`occ-prop-base.el:560-569`) are development
   harnesses, not runtime dependencies.
4. **Documentation gap.** Neither the file header nor `doc/occ-property-methods.org`
   says "users provide these" — the Commentary reads as if it were core. Worth
   stating in the header so the contract is discoverable. **[GAP] doc-only.**

---

## 2. Current working: the clock-in pipeline

Five gates, in order. A context only reaches the selector if all five pass.

### 2.1 Trigger gate — when is anything attempted?

Hooks installed by `occ-initialize-hooks` (`occ.el:262-277`):

```elisp
(add-hook 'post-command-hook 'switch-buffer-functions-run)
(add-hook 'switch-buffer-functions #'occ-switch-buffer-run-curr-ctx-timer-function)
(add-hook 'org-mode-hook           #'occ-add-after-save-hook-fun-in-org-mode)
(add-hook 'org-mode-hook           #'occ-add-org-file-timer)
```

The `buffer-list-update-hook` and elscreen hooks are commented out; buffer
switching is detected via `switch-buffer-functions` only.

Then `occ-do-clock-in-if-chg` (`occ-obj-clock-method.el:292`) requires:

- **time**: > 7 s since the last buffer selection —
  `occ-obj-consider-for-clockin-in-p` (`:263`) against
  `*occ-tsk-current-ctx-time-interval*`;
- **change**: current ctx ≠ `*occ-tsk-previous-ctx*` —
  `occ-obj-try-to-clock-in-p` (`:270`).

**[WORKS]** If either fails, nothing happens and `occ-do-describe-try-to-clock-in`
explains why on the debug channel (`occ-do-describe-try-to-clock-in`, `:305`).

### 2.2 Association gate — is the current clock already right?

`occ-do-clock-in-if-not` (`occ-obj-clock-method.el:198`) calls
`occ-obj-try-current-if-unassociated-p`. If the running clock is already
associated with this context, the whole attempt is skipped (the trailing `prog1 nil` branch).

### 2.3 Selection — the one real selector

`occ-do-clock-in` on `(obj occ-ctx)` — commented "THIS is the main method"
(`occ-clock.el:265-266`) — calls:

```elisp
(occ-obj-select obj (occ-collections-all)
                :filters (occ-match-filters) ...)      ; occ-clock.el:288
```

`occ-obj-select` (`occ-select.el:182`) → `occ-obj-list-select` (`:74`) →
`helm-timed` around `occ-obj-helm-act`.

`occ-obj-select` on `(obj null)` (`occ-select.el:213`) is not a second selector:
it builds `(occ-obj-make-ctx-at-point)` and delegates to the `occ-ctx` method.

### 2.4 Outcome — clock in, or edit a task

```elisp
(if (occ-obj-return-in-labels-p returned-ctxual-tsk occ-return-select-label)
    (occ-do-clock-in ctxual-tsk ...)                       ; selected
  (occ-obj-safe-ignore-quit-properties-window-editor obj   ; quit/timeout/none
     :filters (occ-list-filters) ...))                     ; occ-clock.el:320-330
```

So the "second selector" is reached whenever the first one does **not** return a
selection — quit, timeout, or an empty set. It is not only the "no match" case.
**[WORKS]**

### 2.5 Never unclocked

If the selection was quit/timed out and no unnamed clock is running,
`occ-do-maybe-create-clockedin-unnamed-ctxual-tsk` creates an unnamed task
(`occ-obj-clock-method.el:251`), gated by `(occ-config-clock-in)`.
The counterpart — merging that unnamed time back into real tasks — is
`occ-merge-unamed-task`, which is a stub (`occ-commands.el:318`). **[GAP]**

### 2.6 Single match

**[WORKS, OFF]** `occ-helm-method.el:463`:

```elisp
(if (and auto-select-if-only (= filtered-count 1))
    (occ-build-hsrc-candidate (cl-first candidates-filtered) ...)
```

implemented, but `occ-clock-in-ctx-auto-select-if-only` defaults to `nil`
(`occ-config.el:81`), so by default a single match still opens a one-item helm
session. `occ-clock.el:288` carries the matching TODO.

---

## 3. Current working: what "matching" means

### 3.0 The priority lattice (what "matters more" means)

Property weights are not constants in the code; they are solved from inequality
specs. `occ-do-priority-initialize` (`occ.el:248-259`) installs the shipped
lattice:

```elisp
(occ-do-add-ineq 'root          "nil > (key + 20)")
(occ-do-add-ineq 'key           "nil > 10")
(occ-do-add-ineq 'status        "nil > 2 * root")
(occ-do-add-ineq 'currfile      "nil > status")
(occ-do-add-ineq 'timebeing     "nil > currfile")
(occ-do-add-ineq 'current-clock "nil > timebeing")
(occ-do-add-ineq 'git-branch    "this > root")
(occ-do-set-prop-priorities)
```

Read top to bottom, that is the shipped answer to "which context signal wins":
`root` dominates `key`, `status` dominates `root` by 2x, then `currfile`,
`timebeing`, `current-clock` in ascending precedence, with `git-branch` above
`root` for its own comparison. Weights are recomputed by calc, never hand-tuned
(N2). Because the lattice is *configuration*, changing match behaviour is an
`occ-do-add-ineq` call, not a code edit.

### 3.1 The author's model, corrected

> "we add rank of (parent to rank * somenum) to rank of child"

**[WRONG]** — that is the right idea with the wrong direction and the wrong
factor. The code (`occ-rank.el:410-438`):

```elisp
acquired(tsk) = inheritable(tsk) / descendant-weight(tsk) + nonheritable(tsk)

rank(tsk)     = acquired(tsk) + ancestor-rank(parent(tsk)) / descendant-weight(tsk)
```

and `ancestor-rank-with` (`:330-343`) is *recursive over the whole ancestor
chain*:

```elisp
ancestor-rank(tsk) = inheritable(tsk) + ancestor-rank(parent(tsk))
```

So a matching ancestor contributes to a child **divided by the child's
`occ-tsk-descendant-weight`**, and the contribution includes all ancestors, not
just the parent. There is no hard-coded multiplier; the damping factor is the
descendant weight.

Upward propagation is a **separate** mechanism, `occ-obj-rank-max-decendent`
(`:393-408`): a task's display rank is the max of its own rank and its subtree's
max. That is what makes an ancestor appear when a descendant matches. The code
comment at `:336` records the unfinished part:

```elisp
;; TODO: sibling-count update parent with max child rank value
```

Properties are split by `occ-obj-inheritable-p` (`occ-prop-base.el:596`) into
inheritable vs nonheritable, and the two sums are computed and cached separately
in the rank table (`occ-rank.el:361-392`).

### 3.2 Ranking is per (task, context) and cached

`occ-obj-rank-with` caches into `occ-ranktbl`; `occ-do-operation` invalidates
affected ranks on writes (see `AGENTS.md`, and G3 in `IMPLEMENTATION_PLAN.md`).

### 3.3 The threshold

A threshold is not a single number computed once for the set. It is a **pivot
into the sorted-deduped list of rank values**, held per dynamic filter
(`occ-filter-base.el:284-296`):

```elisp
points  = (delete-dups (mapcar rank sequence))     ; :incremental points-fn
pivot   = (/ (length points) 2)                    ; default: middle
keep    = (compare-fn rank (nth pivot points))     ; compare-fn = >=
```

**[WORKS]** The user moves the threshold live:

| Key | Effect | Where |
|---|---|---|
| `M-<up>` / `M-<down>` | pivot forward / back (more/fewer candidates) | `occ-helm-method.el:336-337` |
| `s-<up>` / `s-<down>` | switch to next / previous filter of the chain | `:339-340` |

**Caveat worth knowing:** the candidate sequence is *not* rank-sorted — there is
no `sort` in the task-list builders (`occ-obj-ctor.el:551-596`), because tree
order is what makes the hierarchy display possible. So `points` comes from tree
order and `(nth pivot points)` is the median *in tree order*, not a percentile of
rank. The threshold is a heuristic pivot, not a statistical cut.

---

## 4. Current working: the filter policy (this is the elegant part)

One engine serves both selectors. A **spec list** of static filters is compiled
into a chain of dynamic filters.

### 4.1 Spec lists

```elisp
;; occ-filter-config.el:139 — matched selector
(list t :incremental (list :positive #'occ-obj-rank) :non-negative :identity)

;; occ-filter-config.el:125 — editor / "unmatched" list
(list nil :incremental :identity)
```

The leading bare `t` / `nil` is the **filter direction** (`filter-dir`). The
recursive builder reads it from any non-keyword element
(`occ-filter-base.el:369-376`), so per-chain direction is already supported.

### 4.2 Two rank functions per filter

`occ-obj-static-to-dyn-filter` (`occ-filter-base.el:248-325`) resolves:

```elisp
rank-select-fn  = (or static-filter-rank-select-fn  rank-select-fn  #'occ-obj-rank)
rank-display-fn = (or static-filter-rank-display-fn rank-display-fn #'occ-obj-rank-max-decendent)
```

- **selectable set** — tasks whose `rank-select` passes the threshold;
- **display set** — tasks whose `rank-display` passes the threshold.

Because display uses `max-decendent`, an ancestor of a matching task is displayed
even though its own rank fails. The display closure also stamps
`occ-obj-tsk-selectable` on every candidate (`occ-filter-base.el:298-305`):

```elisp
(dolist (ctsk sequence) (setf (occ-obj-tsk-selectable ctsk) nil))
(dolist (ctsk (funcall selectable-filter-closure-fn)) (setf (occ-obj-tsk-selectable ctsk) t))
```

and RET refuses non-selectable rows (`occ-helm-method.el:112-127`):

```elisp
(if selectable (helm-maybe-exit-minibuffer)
  (occ-message "ReadOnly %s" (occ-obj-format obj)))
```

**[WORKS]** — the author's requirement "show parents for hierarchy, keep them
non-selectable" is implemented exactly this way, and no separate ancestor-
injection pass exists (none is needed).

**How a chain composes.** Each dynamic filter's `seq-closure-fn` is *the previous
filter's **selectable** closure*, not its sequence:

```elisp
(seq-closure-fn (if prev
                    (occ-obj-dyn-filter-selectable-filter-closure-fn prev)
                  #'(lambda () sequence)))
```

So a stage only ever sees what the inner stage marked selectable. That is why
`:incremental` chained *after* `:positive` pivots over the positive subset only
(Q5) — composition is by selectable output, not by raw sequence.

**One scale trap.** The threshold points are computed with the **select** rank
function, while the display filter compares **display** ranks against those same
points:

```elisp
(setf points (funcall points-fn obj (funcall seq-closure-fn) :rank rank-select-fn))
...
(let ((rank (funcall rank-display-fn ctsk)))
  (occ-obj-filter-comparator compare-fn rank (nth pivot points) filter-dir))
```

The two functions must therefore return numbers on the same scale. They do for
the clock-in list (`occ-obj-rank` and `occ-obj-rank-max-decendent` are both rank
units, and the subtree max is >= the task's own rank). They do **not** for the
editor list — see §5.3.

**Per-spec rank override.** A spec may be a cons `(KEYWORD RANK-FN)`; that
function is taken as `rank-select-fn` for that spec **and for the specs that
follow it**, because it is threaded into the recursive call, while specs
*preceding* it keep the value passed in (`occ-filter-base.el:341-347`).

### 4.3 What the direction knob actually does

```elisp
(defun occ-obj-filter-comparator (compare-fn rank pivot dir)   ; :216-228
  (if dir (funcall compare-fn rank pivot)
        (funcall compare-fn pivot rank)))
```

With `compare-fn = >=`: `dir = t` keeps `rank >= pivot` (the **top** of the rank
distribution); `dir = nil` keeps `pivot >= rank`, i.e. `rank <= pivot` (the
**bottom**). `occ-obj-filter-incrementor/-decrementor` (`:230-247`) flip the step
direction the same way.

So `dir` inverts *which end of the rank distribution passes the threshold*. It
has no notion of tree level.

**Naming:** this one parameter surfaces under three names, all the same thing:

| Surface | Name | Where |
|---|---|---|
| comparator / incrementor / decrementor argument | `dir` | `occ-filter-base.el:216-247` |
| dynamic-filter slot and keyword | `filter-dir` / `:filter-dir` | `occ-filter-base.el:253,331,358,366,373` |
| leading bare element of a spec list | `t` or `nil` | `occ-filter-config.el:125,139` |

So "the leading `t`/`nil` in a spec list" and "the `dir` argument" and
"`filter-dir`" are the same knob; the bare element is what sets `filter-dir` for
the rest of the chain (`occ-filter-base.el:373`).

**Author's convention (Q14): keep both names.** `dir` is the name inside the
small functions; `filter-dir` is the name at the larger scope (slot, keyword,
builder). Each function is internally consistent, so this is a deliberate
readability convention rather than an inconsistency to fix. A reader should know
they are the same parameter — which is why it is recorded here — but no rename is
planned.

---

## 5. HELM-UNMATCHED-TSK-SELECTOR-priortization-work

**Design and plan for this feature: `UNMATCHED_SELECTOR.md`** (requirements
U1–U7, work items U-1…U-8, acceptance criteria A1–A7). This section is the
analysis; that file is the specification.

Author's decision (settled, Q1–Q5): the editor list gets its own rank
calculation — **not against the live context** — with the same filter engine as
the clock-in list, and an **opposite `dir`**. No depth limiting; the count shown
is governed by the same movable threshold.

### 5.1 The two lists rank different things — by object type

This is the part I got wrong on the first pass, and the code is explicit.

```elisp
;; occ-obj.el:241-248
(cl-defstruct (occ-ctsk (:include occ-obj-ctx-tsk))
  ;; Reason to have one more occ-ctsk along with occ-ctxual-tsk to avoid calculating rank.
  ctx tsk)
(cl-defstruct (occ-ctxual-tsk (:include occ-ctsk))
  "Ranked view of a task paired with a context.
This is the form used by ranking and selection; plain occ-ctsk
avoids computing ranks.")
```

- **Clock-in list** builds `occ-ctxual-tsk` (`occ-clock.el:283`) and ranks with
  the **live context**.
- **Editor list** builds `occ-ctsk` (`occ-clock.el:326`,
  `occ-obj-build-ctsk-with` at `occ-obj-ctor.el:551`) and `occ-obj-rank` on a
  `ctsk` deliberately ranks with **nil context** (`occ-rank.el:594-600`):

```elisp
(cl-defmethod occ-obj-rank ((obj occ-ctsk))
  "Return the total rank of the task stored in OBJ with a null context"
  (occ-obj-rank-with (occ-obj-tsk obj) nil))
```

So the author's A2 is correct and already implemented at the ranking layer: the
editor list is **not** a list of all-zero ranks. A nil-context rank is a sum over
the context-free properties, and those differ per task.

### 5.2 Which properties rank without a context

**Author's rule (settled): the nil-ctx rank includes *all* property ranks. It is
each property's rank method that must accommodate nil ctx and return an
appropriate value.** No property list is curated by hand.

That rule is already how the architecture decides membership. The set is derived
by reflection over `occ-obj-impl-rank` methods specialised for
`(occ-obj-tsk, null)` (`occ-prop-base.el:355-362`):

```elisp
(cl-defmethod occ-obj-properties-to-calculate-rank ((class1 symbol) (class2 symbol))
  (occ-cl-method-param-values 'occ-obj-impl-rank
                              (list '\` `(,class1 ,class2 (eql ,'(\, val))))
                              'val))
```

So a property participates in nil-ctx ranking **iff** it has a `(ctx null)` rank
method. Writing the method *is* the registration — consistent with R12.

The whole nil-ctx chain is already wired end to end, which is strong evidence the
mode was designed to be used:

| Layer | nil-ctx method |
|---|---|
| `occ-obj-rank` on `occ-ctsk` | `occ-rank.el:594-600` (passes `nil` explicitly) |
| `occ-obj-rank-with` | unspecialised ctx → works |
| `occ-obj-rank-acquired-with` / `-inheritable-with` / `-nonheritable-with` | unspecialised ctx → works |
| `occ-obj-ancestor-rank-with` | `occ-rank.el:354` |
| `occ-obj-calculate-rank` | `occ-rank.el:87-99` |
| `occ-obj-prop-rank-with` | `occ-rank.el:216-226` |
| `occ-obj-priority-rank` | `occ-prop-base.el:195-206` |
| `occ-obj-intf-rank` | `occ-intf.el:62-64` |

Per-property nil-ctx coverage today:

| Property | nil-ctx rank method | nil-ctx value |
|---|---|---|
| `status` | yes, `occ-property-methods.el:617` | task status |
| `key` | yes, `:641` | task key |
| `current-clock` | yes, `:664` | running clock |
| `timebeing` | yes, `:485` | remaining budget vs clock sum, 0..100 |
| `deadline` | yes, `:723` | deadline |
| `scheduled` | yes, `:748` | scheduled date |
| `currfile` | **no** (only `:97`, ctx required) | — |
| `root` | **no** (only `:185`) | — |
| `git-branch` | **no** (only `:340`) | — |

So 6 of 9 rank-capable properties participate in the shipped example. The 3
absentees are exactly the pure context-*comparison* properties: a path or branch
rank is meaningless without a context, so their honest nil-ctx value is `0`.

This is **example-layer coverage, not a core defect** (§1.5): the user file is
free to define these three, to redefine the other six, or to add properties of
its own. The framework only requires that a property which wants to participate
define the method.

Two facts make adding them safe and cheap:

- a property with no declared priority contributes `0` rather than erroring —
  the `occ-obj-priority-rank` `(ctx null)` override at `occ-prop-base.el:195-206`
  exists for exactly that case;
- nothing else needs editing: no registry, no policy list, no switch.

**[WORKS]** for the six in the sample; **[USER-LAYER]** for the three — the
example does not demonstrate that case yet.

### 5.3 Why the result still was not what the author wanted

Two concrete defects, both in the display half of the filter.

**(a) Display rank uses the *live* context, select rank uses nil.**
`rank-display-fn` defaults to `occ-obj-rank-max-decendent`
(`occ-filter-base.el:267-270`). On a `ctsk` that resolves to the
`(obj occ-obj-tsk)` method, which passes **the stored ctx** — the live context,
not nil (`occ-rank.el:570-575`):

```elisp
(cl-defmethod occ-obj-rank-max-decendent ((obj occ-obj-tsk))
  (occ-obj-rank-max-decendent-with (occ-obj-tsk obj)
                                   (occ-obj-ctx obj)))   ; live ctx, not nil
```

`occ-obj-ctx` on a `ctsk` returns its stored ctx slot
(`occ-obj-accessor.el:145-147`), which is the live context. For unmatched tasks the
contextual subtree max is 0, while the threshold points come from the **nil-ctx
select ranks** (§4.2, scale trap) and are therefore positive. With `dir = nil` the
display test is `pivot >= display-rank`, i.e. `positive >= 0` — **always true**, so
every task is displayed and nothing is pruned. Meanwhile the selectable set is
the bottom slice of the nil-ctx distribution. The user sees the whole tree with a
seemingly arbitrary subset selectable. That is the observed "did not get desired
result", and it is not a tuning problem.

**(b) There is no nil-context method for the subtree maximum.**
`occ-obj-rank-max-decendent-with` is specialised only on `(ctx occ-obj-ctx)`
(`occ-rank.el:393`). Needed for a nil-ctx display rank, and needed if `rank-display`
and `rank-select` are to agree about which context they are ranking against.

### 5.4 What `dir` does, and does not do

```elisp
;; occ-filter-base.el:216-228
(if dir (compare-fn rank pivot)
      (compare-fn pivot rank))
```

With `compare-fn = >=`: `dir = t` keeps `rank >= pivot` (top of the
distribution), `dir = nil` keeps `rank <= pivot` (bottom). Both directions are
useful and both are supported per spec list via the leading `t` / `nil`
(`occ-filter-base.el:369-376`). **`dir` stays** (author's Q4). It chooses *which
end of the rank distribution* is kept; it does not itself encode tree level. Level
preference must therefore come from the nil-ctx **rank function**, which is the
right place for it under N2 (no magic numbers).

### 5.5 The spec list also needs `:positive`

Author's A2: "find all greater than 0 rank tasks, then threshold over those". That
is `:positive` followed by `:incremental` — the order `occ-match-filters` already
uses (`occ-filter-config.el:144-150`). The current editor spec has no `:positive`:

```elisp
;; occ-filter-config.el:125 — current
(list nil :incremental :identity)
```

Also note the dead twins: `occ-list-filters` is defined three times
(`occ-filter-config.el:114`, `:120`, `:125`); only the last is effective, so edits
to the first two are silently discarded.

### 5.6 Empty system (A2, last paragraph)

`filtered-count = 0` yields `occ-build-hsrc-null` (`occ-helm-method.el:459-462`), so
the helm session opens with no candidates and the timed loop resolves to no
selection, whereupon `occ-do-clock-in` falls through to the editor path and
`occ-do-maybe-create-clockedin-unnamed-ctxual-tsk` (`occ-obj-clock-method.el:251`)
may create an unnamed task. So "no tasks in the system" is already handled by
degrading to the unnamed-task handler. **[WORKS]**

### 5.7 Implementation plan for this feature

1. One definition of `occ-list-filters`; delete the dead twins (`:114`, `:120`).
2. Give the editor spec a threshold shape — `(t :incremental :identity)`, per
   `UNMATCHED_SELECTOR.md` §3.5 — with the inversion carried by the *nil context*
   rather than by `dir`. Two earlier versions of this plan were wrong, and are
   recorded here so they are not retried: `(nil :incremental :identity)` cannot
   prune, because the display test degenerates to `(>= pivot 0)`, and
   `(nil :positive :incremental :identity)` cannot display, because a gate filter
   in the head position replaces pruning with `0 > rank` (§5.8).
3. Add `(ctx null)` methods for `occ-obj-rank-max-decendent-with` (subtree maximum
   over the nil-ctx rank) so the display half prunes by the same numbers the
   select half uses.
4. *(user layer, not core)* Demonstrate the nil-ctx case for the three
   context-comparison properties — `currfile`, `root`, `git-branch` — with
   `(ctx null)` rank methods returning `0`, so the example shows all nine
   properties participating rather than six (§5.2). Reflection picks them up; no
   registry edits.
5. *(user layer, not core)* Parents-first ordering is expressed as a **property**,
   e.g. a `level`/depth property whose `occ-obj-impl-rank` returns whatever the
   user wants, declared inheritable, and given a weight through
   `occ-do-add-ineq`. Core needs no change for this: rank values are user policy
   (§1.5). This is the answer to Q1 — a policy in a method, not a knob in the
   engine.
6. Keep `dir`; document it as "which end of the rank distribution is kept".

### 5.8 Review 2026-12-31: the direction hypothesis, tested

The author proposed that `occ-obj-combined-dyn-filter` never forwards
`filter-dir`, so the chain always runs with the default `t`.

**Verdict: the gap is real, the diagnosis is not.** Direction travels as the
leading bare element of the spec list (`occ-filter-config.el:125-131` →
`occ-filter-base.el:369-374`), so `(nil …)` really does build the chain with
`filter-dir = nil`; what is missing is a keyword at the call sites. And the
symptom cannot be caused by the direction either way: with the display rank stuck
at 0, `dir = t` gives `(>= 0 pivot)` — an empty list unless the pivot is 0 — while
`dir = nil` gives `(>= pivot 0)`, always true. Both are decided by the rank, not
by `dir`.

Three facts this review added, none previously recorded:

1. **A `ctsk` answers two contexts** (D6): the builder stores the live ctx
   (`occ-obj-ctor.el:551-555`), `occ-obj-rank` ignores it and passes nil
   (`occ-rank.el:594-600`), and `occ-obj-rank-max-decendent` reads it back
   (`occ-rank.el:570-575`). The rank-scale invariant is broken at the object,
   before any filter runs — which is why fixing the filter layer alone could not
   have worked.
2. **The head spec owns the display closure** (D10) and **`dir` flips gate
   filters** (`UNMATCHED_SELECTOR.md` §2.3): under `dir = nil`, `:positive` keeps
   negatives. So "opposite direction" and "exclude rank 0" are mutually
   exclusive, and the target policy above had to change shape.
3. **The editor lists a smaller collection than clock-in** (D8):
   `occ-collections-default` (`occ-property-editor.el:453-454`) against
   `occ-collections-all` (`occ-clock.el:288-289`). Independent of the filter work,
   and it caps what the editor can ever show.

Full analysis and fix order: `UNMATCHED_SELECTOR.md` §2.1–§2.4. The direction
decision is §5.3 there, and it recommends `dir = t` for the editor.

---

## 6. Proposed / expected working

Settled target model (author, Q1–Q5):

1. **One engine, two policies.** `match-policy` (clock-in, `occ-ctxual-tsk`, live
   ctx, `dir = t`) and `edit-policy` (editor, `occ-ctsk`, nil ctx, `dir = nil`).
   Both are spec lists consumed by `occ-obj-select`; no second selector exists.
2. **Hierarchy is a display property, never a selection property.** Ancestors are
   visible via subtree-maximum display rank and are never selectable unless their
   own rank passes (§4.2). This already works for the clock-in list and must hold
   for the editor list once defect 5.3(b) is fixed.
3. **`dir` is permanent.** It is how the same code expresses "same behaviour,
   opposite direction", and it distinguishes the two policies.
4. **Count shown is threshold-governed, never depth-limited.** The user moves the
   pivot (`M-<up>`/`M-<down>`), switches filter stage (`s-<up>`/`s-<down>`).
5. **Spec chains are extensible.** `:positive`-before-`:incremental` is one
   combination; `:negative`, `:mutual-deviation`, custom rank functions are
   expected future members.
6. **Matched tasks get no special treatment in the editor list** (A3): if a task
   matches elsewhere it may still be offered for editing.
7. **Empty system degrades**, it does not error: no candidates → unnamed-task
   handler.
8. **Single match clocks in** once `occ-clock-in-ctx-auto-select-if-only` is
   enabled; today it defaults to `nil`.
9. **Every outcome is explainable** — trigger refusal already is
   (`occ-do-describe-try-to-clock-in`); threshold and read-only refusals should be
   too.

---

## 7. Decisions and remaining questions

Settled (author):

| # | Question | Decision |
|---|---|---|
| Q1 | Roots only, or roots + one level? | Neither. Same as the clock-in list: a threshold over the ranks; no depth limit. |
| Q2 | Is a threshold meaningful when nothing matches? | Yes — the editor list ranks with **nil** context, so ranks vary; keep rank > 0, pivot over that set. Empty system → unnamed handler. |
| Q3 | Hide tasks matched elsewhere? | No. |
| Q4 | Keep `dir`? | Keep, permanently; it is the mechanism for the opposite-direction policy. |
| Q5 | `:incremental` after `:positive` intended? | Yes, and the chain grammar stays open for more combinations. |
| Q6 | Restrict the editor rank to scheduling/effort properties? | No. The rank includes **all** property ranks; each property's rank method must accommodate nil ctx and return an appropriate value. Membership follows from writing the method (§5.2). |
| Q7 | Should a level/depth property join the nil-ctx rank for parents-first? | Decided **by a property method**, not by the engine. Rank values are user policy; users return whatever rank they consider right (§1.5). |
| Q8 | Should quitting a non-empty clock-in list change the editor's policy? | No — keep current behaviour. Quitting is a deliberate choice *not* to pick a matched task, which is exactly the signal that the user wants to edit a non-matching task into the list. |
| Q9 | Are the shipped property methods core or example? | Example. `occ-property-methods.el` is the end user's file: an initial, essential demonstration of the protocol. Core treats it as a black box that satisfies the protocol only. |
| Q10 | Should the example grow a `level` property as a worked demonstration of user-defined rank policy? | Can be — approved as an example-layer addition, not required by the framework (G22). |
| Q11 | Should the header of `occ-property-methods.el` declare itself the user's file? | Yes — the author forgot to state it; it must say so, and `doc/occ-property-methods.org` with it (G22). |
| Q12 | Should the priority lattice be user configuration rather than called from `occ-initialize`? | Yes — it is for the final user. Core currently installs it at `occ.el:325`, which contradicts the black-box rule (G23). |
| Q13 | Which shape should the lattice take? | **Deferred** — recorded as a future requirement to decide and implement, not settled now (G23). |
| Q14 | Unify `dir` and `filter-dir`? | No. Deliberate convention: `dir` inside small functions, `filter-dir` at larger scope; each function is internally consistent (§4.3). |
| Q15 | Does the example's `level` property ship in the file or in `occ-skeleton.txt`? | Both — the skeleton as the copy-paste template, the shipped file as a worked example. |
| Q16 | Is a bare non-keyword element in a filter spec an acceptable way to express the direction? | **No — it is ugly and confusing; direction must become declarative.** Decided in principle, implementation deferred; annotated in `occ-filter-config.el` and `occ-filter-base.el` by the author. Work item U-9 in `UNMATCHED_SELECTOR.md` §4. |

Still open:

1. **`:positive` or `:non-negative` for the editor list?** `:positive` keeps only
   rank > 0, which empties the list for a fresh org file whose tasks carry no
   `key`/`status`/`timebeing`/`deadline`/`scheduled`. `UNMATCHED_SELECTOR.md` §5.1
   recommends `:positive` with a fallback to `:non-negative` when nothing ranks
   above 0. Needs a decision before U-4 is finalised.
2. **Which shape for the lattice (Q13)?** Deferred to a future requirement: a
   user-defined `occ-do-priority-initialize` that core no longer calls, a
   `defcustom` holding the ineq specs, or an example block in the user's property
   file. The last matches §1.5 best; the first is least invasive.

No other question is open at the level of understanding. Everything else in this
document is either verified behaviour or a settled decision.
