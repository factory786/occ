# PROJECT_UNDERSTANDING

What OCC does **now**, what it is **meant** to do, and where the two diverge.

Every claim below is annotated with the code that implements it. Status labels:

- **[WORKS]** — read in the code, consistent with the author's description.
- **[WORKS, OFF]** — implemented but disabled by default or unreachable.
- **[GAP]** — described as intended, not implemented.
- **[WRONG]** — the author's description does not match the code; the code is
  quoted so the description can be corrected.

Companion docs: `REQUIREMENTS.md` (R1–R13), `GOALS.md`, `IMPLEMENTATION_PLAN.md`
(gaps G1–G20, verification §4), `doc/occ-design.org` (canonical design).

---

## 0. Why the package is installed but unused

Recorded from the author, and confirmed by the code:

1. **Not enough useful contextual properties.** The property framework is
   complete (R12), but the property *catalogue* is small: `currfile`, `root`,
   `git-branch`, `timebeing`, `status`, `key`, `current-clock`. Adding one
   property is cheap (`cl-defmethod`s only), so this is a content gap, not an
   architecture gap.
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

---

## 5. HELM-UNMATCHED-TSK-SELECTOR-priortization-work

**Status: [GAP]** — and the reason it did not converge is now identifiable.

Goal (author): in the unmatched list, prefer **higher-level** tasks, so that a
user edits a parent once and its children inherit the match.

What the code gives:

1. The framework supports two directions and per-spec rank functions — so
   "same code, opposite way" is structurally **already achieved**: the two spec
   lists differ only by `t` vs `nil` plus which static filters are chained.
2. But direction inverts the *rank comparison*, while the goal is about *tree
   depth*. In the unmatched case every task has the same rank (nothing matches),
   so every threshold setting is equivalent and the pivot cannot express
   "parents first". **Turning `dir` cannot produce the desired result — not
   because it is buggy, but because it is the wrong axis.**
3. What the goal actually needs is a **level-aware rank function** for the
   editor list: e.g. rank by shallowness (negated depth, or
   `ancestor-rank`/`-with height`) passed as `rank-select-fn`/`rank-display-fn`,
   or a depth-limiting static filter. The plumbing exists:
   `occ-obj-build-dyn-filters-recursive` already accepts
   `(list :positive #'some-rank-fn)` per spec (`occ-filter-config.el:147-148`
   shows the shape, commented out with `occ-obj-member-tsk-rank`).
4. There is also a live trap that makes "I changed it and nothing happened" the
   expected observation: **`occ-list-filters` is defined three times**
   (`occ-filter-config.el:114`, `:120`, `:125`). Only the last definition is
   effective; edits to the first two are silently dead. The file's own
   commentary admits this ("defined three times; the last definition wins").
   The same is true of the `occ-obj-filter-*` direction helpers if edited
   without re-checking which spec list consumes them.

Recommended decomposition of this work (no code yet, per current instruction):

- **(a)** one definition per spec list; delete the dead twins;
- **(b)** express the editor policy as its own named policy
  (`level-policy` + `rank-display-fn` + `rank-select-fn`), not as "the other
  direction";
- **(c)** give the editor list a level-aware rank function;
- **(d)** only then decide whether `dir` is still needed, and if not, drop it
  from the spec grammar so the two policies cannot be confused again.

---

## 6. Proposed / expected working

Target model, stated so it can be checked against the code later:

1. **Two named policies**, not two selectors: `match-policy` (clock-in) and
   `edit-policy` (property editor). Each is `(chain, direction, rank-select,
   rank-display, level-policy)`. Both run through the one existing pipeline.
2. **Hierarchy is a display property, never a selection property.** Ancestors
   are always visible via `max-decendent` display rank and never selectable
   unless their own rank passes. This is already true (§4.2); keep it.
3. **The editor list is prioritised by level**, so the first screen shows roots.
   Depth-limiting and level-ranking are interchangeable knobs; prefer ranking so
   the tree stays intact.
4. **Single match clocks in**, with confirmation when something else is already
   clocked (`auto-select-if-only` on by default; the `'confirm` mode noted in the
   TODO at `occ-obj-clock-method.el:227`).
5. **Every outcome is explainable**: why this context did/did not trigger, why
   these candidates passed the threshold, why a row is read-only. Today only the
   trigger gate explains itself (`occ-do-describe-try-to-clock-in`).
6. **Threshold is documented as a pivot, not a score.** If a true cut is wanted,
   the sequence must be rank-sorted, which conflicts with tree display — decide
   explicitly.

---

## 7. Open questions for the author

1. In the editor list, should the first screen show **roots only**, or roots plus
   one level?
2. If every task is unmatched, is a rank threshold meaningful at all, or should
   the editor list be governed purely by depth?
3. Should the editor list exclude tasks already fully matched elsewhere?
4. Is `dir` still wanted once level-based ranking exists, or should the spec
   grammar carry only rank functions and a level policy?
5. `occ-match-filters` chains `:incremental` **after** `:positive`, so the pivot
   operates on the already-positive set. Is that intended, or should the pivot
   range over all ranks?
