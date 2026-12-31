# UNMATCHED_SELECTOR — one engine, two selection policies

**Status: requirement and design settled; not implemented.**
**Milestone M2** (`GOALS.md` OG-9 … OG-14), requirement **R15** (with **R14** as
its behavioural half), gap **G21**.
Companion: `PROJECT_UNDERSTANDING.md` §4 (engine) and §5 (this feature).

The author's statement of the requirement, verbatim:

> I wanted to use same code that is used with HELM-MATCHED-TSK-SELECTOR in
> `occ-filter-base.el` but in opposite way. I have tried to introduce some
> parameter named `DIR` in filtering function. But I did not get desired result.
> I wanted to use same code for both selectors ... as it will look elegant,
> logically beautiful. But unfortunately it is not yet completed.

This document turns that into a requirement, a design, and an ordered plan.

---

## 1. Requirement

### 1.1 What the two selectors are for

| Selector | Purpose | Object ranked | Context ranked against | Direction |
|---|---|---|---|---|
| `HELM-MATCHED-TSK-SELECTOR` | clock in to a task that already matches where I am | `occ-ctxual-tsk` | the **live** context | `dir = t` |
| `HELM-UNMATCHED-TSK-SELECTOR` | edit a task so that it *becomes* a match | `occ-ctsk` | **nil** (no context) | `dir = nil` |

The second is reached whenever the first returns no selection — quit, timeout, or
empty (`occ-clock.el:318-330`). Quitting is a deliberate signal, not an accident:
the user declines the matched tasks and wants to pull another task into the list
(Q8).

### 1.2 Requirements

| ID | Requirement |
|---|---|
| **U1** | Both selectors run through the **same** selection pipeline (`occ-obj-select` → `occ-obj-list-select` → `occ-obj-helm-act`) and the **same** filter engine (`occ-filter-base.el`). No second implementation. |
| **U2** | The two policies differ only in declarative data: the spec list (which static filters, in which order, with which rank functions) and the direction. |
| **U3** | The editor list ranks against **nil context**, over every property whose rank method supports nil ctx; each property's method decides its own nil-ctx value. |
| **U4** | The editor list keeps ranks > 0, then applies a movable threshold — the same threshold semantics as the clock-in list, opposite direction. |
| **U5** | Ancestors are shown for hierarchy and are **not selectable** unless their own rank passes. This already holds for the clock-in list and must hold for the editor list. |
| **U6** | `dir` / `filter-dir` remains a first-class, permanent part of the engine: it is how "same behaviour, opposite direction" is expressed. |
| **U7** | Rank values — including any preference for higher-level tasks — are **user policy**, expressed in a property's rank method, never in the engine. |

### 1.3 Why the "elegance" criterion is a requirement

One engine with two declarative policies is not decoration. Two parallel
selectors would drift: a fix to ancestor display, threshold stepping, or the
read-only RET rule would have to be made twice and would eventually disagree.
The cost of the single engine is exactly one invariant that must be stated and
enforced (§3.2).

---

## 2. Current state, verified

**Working (do not regress):**

- one pipeline; both selectors are `occ-obj-select` calls (`occ-clock.el:282-288`
  for clock-in, `occ-clock.el:318-330` for the editor);
- nil-context ranking exists end to end and is used by the editor list: it builds
  `occ-ctsk` (`occ-clock.el:326`, builder at `occ-obj-ctor.el:551`) and
  `occ-obj-rank` on a `ctsk` passes `nil` explicitly (`occ-rank.el:594-600`);
- the direction knob is implemented and is applied to both the comparison and the
  pivot stepping (`occ-filter-base.el:216-247`);
- select/display split with read-only ancestors (`occ-filter-base.el:267-270`,
  `:298-305`, RET gate at `occ-helm-method.el:112-127`);
- movable threshold keys (`occ-helm-method.el:336-340`);
- empty system degrades to the unnamed-task handler (`occ-helm-method.el:459-462`,
  `occ-obj-clock-method.el:251`).

**Defects blocking the intended behaviour:**

| ID | Defect | Evidence | Effect |
|---|---|---|---|
| **D1** | The display rank of a `ctsk` is computed with the **stored live ctx**, not nil, so it is 0 for unmatched tasks. | `occ-rank.el:570-575` passes `(occ-obj-ctx obj)`; `occ-obj-accessor.el:145-147` returns the `ctsk` ctx slot. | With `dir = nil` the display test is `pivot >= 0`, always true. Nothing is pruned. |
| **D2** | No nil-ctx method for the subtree maximum. | `occ-obj-rank-max-decendent-with` specialised only on `(ctx occ-obj-ctx)`, `occ-rank.el:393`. | D1 cannot be fixed without adding it. |
| **D3** | The editor spec has no `:positive`, so "keep rank > 0, then pivot" is not what runs. | `occ-filter-config.el:125` is `(nil :incremental :identity)`; compare `occ-match-filters` at `:139`. | Every task is a candidate regardless of rank. |
| **D4** | `occ-list-filters` is defined three times; only the last is effective. | `occ-filter-config.el:114`, `:120`, `:125`. | Edits to the first two are silently discarded — which alone would produce "I changed it and nothing happened". |

---

## 3. Design

### 3.1 Two policies, one engine

```
context switch ──► occ-do-clock-in ──► occ-obj-select ──► occ-obj-list-select ──► helm
                                            │
                        ┌───────────────────┴────────────────────┐
                        │                                        │
              match-policy                              edit-policy
        ctxual-tsk · live ctx · dir t              ctsk · nil ctx · dir nil
        (t :incremental                            (nil :positive :incremental
           (:positive occ-obj-rank)                   :identity)
           :non-negative :identity)
```

A policy is data: a spec list plus the two rank functions it defaults to. The
engine is untouched by the choice; only the spec differs.

### 3.2 The invariant: select and display ranks must share a scale

The engine computes threshold **points from the select rank function** and then
compares **display ranks** against those points (`occ-filter-base.el:284-296`
builds `points` with `:rank rank-select-fn`; the display closure compares
`(funcall rank-display-fn ctsk)`).

Therefore:

> **Invariant.** `rank-select-fn` and `rank-display-fn` must return numbers on the
> same scale, for the same candidate type and the same context.

The clock-in list satisfies it: `occ-obj-rank` and `occ-obj-rank-max-decendent`
are both rank units, and a subtree maximum is >= the task's own rank, so a parent
with a matching descendant passes the display test while failing the select test.
That single fact is what produces "ancestors visible, read-only" without any
ancestor-injection pass.

The editor list violates it: display ranks are 0 (live ctx) while points come
from positive nil-ctx select ranks. D1 + D2 are the violation; the invariant is
the reason D1 matters.

### 3.3 Where "prefer higher-level tasks" lives

Not in the engine. Under U7, a user expresses level preference as a property:

```elisp
;; example shape only — user-layer code, not core
(cl-defmethod occ-obj-impl-rank ((tsk occ-obj-tsk) (ctx null) (prop (eql level)))
  ...)                                   ; e.g. inverse tree depth, 0..100
(cl-defmethod occ-obj-impl-inheritable-p ((prop (eql level))) t)
(occ-do-add-ineq 'level "nil > ...")     ; weight it through the lattice
```

Because a property participates in nil-ctx ranking **iff it has a `(ctx null)`
rank method** (reflection over `occ-obj-impl-rank`, `occ-prop-base.el:355-362`),
no registry, policy list or switch is involved. This is why the design needs no
engine support for levels: the engine already ranks whatever the user defines.

### 3.4 Spec grammar

| Element | Meaning |
|---|---|
| bare `t` / `nil` (non-keyword, non-cons) | sets the direction for the remaining specs (`occ-filter-base.el:369-376`) |
| `:keyword` | one static filter from the registry (`occ-filter-config.el:51-104`) |
| `(KEYWORD RANK-FN)` | same, and `RANK-FN` becomes `rank-select-fn` for that spec **and the specs following it** (`occ-filter-base.el:344-350`) |

Registered filters and their semantics:

| Filter | Points | Compare | Keeps |
|---|---|---|---|
| `:incremental` | distinct ranks in sequence order | `>=` | ranks at or above a movable pivot |
| `:positive` | `(0)` | `>` | rank > 0 |
| `:non-negative` | `(-1)` | `>` | rank >= 0 |
| `:negative` | `(0)` | `<` | rank < 0 |
| `:identity` | `(0)` | always t | everything |

A chain composes by **selectable** output: each stage's sequence is the previous
stage's selectable closure, so `:incremental` after `:positive` pivots over the
positive subset only (U4).

### 3.5 Target editor policy

```elisp
(defun occ-list-filters ()
  "Task list for the property editor: nil-ctx ranks, highest first."
  (list nil
        :positive
        :incremental
        :identity))
```

Read: rank against nil context; drop everything at rank 0 or below; then pivot a
threshold over what remains, from the top (`dir = nil` inverts the comparison so
the kept slice is the upper end — see §3.6); identity as the tail.

### 3.6 What `dir = nil` will and will not do

`dir` inverts the comparison (`occ-filter-base.el:216-228`) and the pivot step
(`:230-247`). With `>=` as the compare function, `dir = t` keeps `rank >= pivot`
and `dir = nil` keeps `rank <= pivot`.

So the direction chooses **which end of the rank distribution is kept**. It does
not sort, and it does not know about tree level. Consequences to accept:

- the list stays in **tree order** — no `sort` in the builders
  (`occ-obj-ctor.el:551-596`), because tree order is what preserves hierarchy;
- "first screen" therefore means "the slice the pivot keeps", not "the top of a
  sorted list";
- parents-first must come from the rank function (§3.3), not from `dir`.

### 3.7 Alternatives considered and rejected

| Alternative | Why rejected |
|---|---|
| A second selector implementation | Violates U1; guaranteed drift. |
| Depth limiting (show roots only) | The author chose threshold-governed counts (Q1); a depth limit cannot adapt to how many candidates there are. |
| Sorting by rank | Destroys tree display, hence destroys read-only-ancestor presentation (U5). |
| Encoding level in the engine | Violates U7 and N2 (no magic numbers); levels are a property, like every other signal. |

---

## 4. Work items

Ordered so each step is verifiable on its own. No step depends on a later one.

| ID | Work | File | Done when |
|---|---|---|---|
| **U-1** | Collapse the three `occ-list-filters` definitions to one; keep current behaviour identical. | `occ-filter-config.el:114-131` | One definition; `occ-filter-config-initialize` still registers the same five filters; the duplicate-definition warning disappears. |
| **U-2** | Add a nil-ctx method for the subtree maximum. | `occ-rank.el` (beside `:393`) | `(occ-obj-rank-max-decendent-with tsk nil)` returns the subtree max over nil-ctx ranks, and equals the task's own rank for a leaf. |
| **U-3** | Make the display rank of a `ctsk` use nil context, restoring the §3.2 invariant. | `occ-rank.el` (`occ-obj-rank-max-decendent`, `:570-575`) | For a `ctsk` in an unmatched context, display rank equals the nil-ctx subtree max, not 0. |
| **U-4** | Give the editor spec the shape in §3.5. | `occ-filter-config.el:125` | With candidates present, the editor list excludes rank-0 tasks and the pivot prunes the rest. |
| **U-5** | Confirm read-only ancestors in the editor list. | no change expected | An ancestor whose subtree max passes but whose own rank fails is displayed and prints `ReadOnly` on RET. |
| **U-6** | Decide `:positive` vs `:non-negative` for the editor list (§5.1). | `occ-filter-config.el` | Decision recorded here and in `PROJECT_UNDERSTANDING.md` §7; spec matches the decision. |
| **U-7** | Optional, user layer: ship a `level` property in `occ-property-methods.el` and `occ-skeleton.txt` as the worked example of U7. | user file, `occ-skeleton.txt` | A user can copy it; the engine needs no change. |
| **U-8** | Documentation: the two policies and the invariant stated in `doc/occ-design.org`. | `doc/occ-design.org` | Canonical design doc agrees with this file. |

U-1 through U-5 are core defects (G21). U-6 is a design decision. U-7 is user
layer (G22). U-8 keeps the canonical doc in sync (`AGENTS.md` requires it).

---

## 5. Open design decisions

### 5.1 `:positive` may empty the list

`:positive` keeps **rank > 0**. A task with no `key`, no `status`, no
`timebeing`, no `deadline` and no `scheduled` ranks 0 under nil context, so it
disappears from the editor list entirely. For a fresh org file that means the
editor list is **empty**, which defeats the purpose of "pick a task to edit".

Options:

| Option | Effect |
|---|---|
| `:positive` (author's stated intent, Q2) | Only tasks that already carry some signal are offered. Predictable, but a fresh file shows nothing. |
| `:non-negative` | Rank-0 tasks are offered too; the pivot then has to do all the work, and with all ranks equal the pivot is meaningless. |
| `:positive` + fallback | If the positive set is empty, fall back to `:non-negative` so the user can always pick something. |

**Recommendation: the fallback.** It honours the author's "keep rank > 0" for the
normal case while never presenting an empty list. Needs the author's decision
before U-4 is finalised.

### 5.2 Other open items

- **Q13 / G23** — shape of the user-supplied priority lattice. Independent of this
  work, but it decides how a user weights `level` against `currfile`.
- **U-7 placement** — shipped example vs skeleton only (Q15 says both).
- **Performance** — the nil-ctx subtree max is computed per candidate per display
  closure invocation. Rank caching already exists per (task, ctx)
  (`occ-ranktbl`); confirm the nil-ctx entry is cached too, otherwise the display
  closure becomes O(tasks x subtree).

---

## 6. Acceptance criteria

Observable, checkable behaviour. Each maps to a requirement.

| # | Given | Then | Req |
|---|---|---|---|
| A1 | A context with no matching task | the editor list opens with candidates ranked by nil-ctx properties, **not** every task in the collection | U3, U4 |
| A2 | The editor list is open | `M-<up>` / `M-<down>` change how many candidates are shown, from the top end | U4, U6 |
| A3 | A candidate whose parent also has a passing subtree maximum | the parent is displayed, and `RET` on it prints `ReadOnly` | U5 |
| A4 | A task with rank 0 under nil ctx | excluded, or (if §5.1 fallback is chosen) shown only when nothing ranks above 0 | U4, §5.1 |
| A5 | No task exists at all | the editor path degrades to the unnamed-task handler; no error, no empty helm loop | U1 |
| A6 | Any change to the filter engine | both selectors behave consistently, because there is one engine | U1, U2 |
| A7 | The clock-in list | behaviour is unchanged from today | U1 |

---

## 7. Verification plan

| Layer | How | Covers |
|---|---|---|
| Unit | `ert` over `occ-obj-static-to-dyn-filter` with a synthetic sequence and stub rank functions | the invariant (§3.2), direction inversion, pivot stepping, `:positive` semantics |
| Unit | `ert` over `occ-obj-rank` / `occ-obj-rank-max-decendent` on a synthetic task tree with nil ctx | U-2, U-3 |
| Integration | build both policies over the same task list and compare selectable vs displayed sets | U1, U2, U5 |
| Manual | Spacemacs only: the helm session, keys, `ReadOnly` message | A2, A3 |

The first three are headless and therefore belong in CI once a regression gate
exists (G1). The manual layer stays manual because `occ-mode.el` requires
Spacemacs' `core-keybindings`.

---

## 8. Traceability

| Requirement | Design | Work items | Acceptance |
|---|---|---|---|
| U1 one pipeline | §3.1 | U-1, U-4 | A6, A7 |
| U2 policies as data | §3.1, §3.4 | U-4 | A6 |
| U3 nil-ctx ranking | §3.3 | U-2, U-3 | A1 |
| U4 threshold, opposite dir | §3.5, §3.6 | U-4, U-6 | A1, A2, A4 |
| U5 read-only ancestors | §3.2 | U-2, U-3, U-5 | A3 |
| U6 `dir` permanent | §3.6 | none (already true) | A2 |
| U7 rank is user policy | §3.3 | U-7 | — |
| Degrade when empty | §3.1 | none (already true) | A5 |

---

## 9. Definition of done

1. U-1 … U-5 and U-8 landed; U-6 decided and reflected in the spec; U-7 optional.
2. `PROJECT_UNDERSTANDING.md` §5 rewritten to describe the implemented behaviour
   instead of the defect, and §7 updated with U-6's decision.
3. G21 closed in `IMPLEMENTATION_PLAN.md`; G22 updated if U-7 landed.
4. Both selectors exercised over the same task tree in one headless test (A6).
5. No behaviour change to the clock-in list (A7).
