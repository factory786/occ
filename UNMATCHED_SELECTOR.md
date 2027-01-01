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
| **D5** | Under `dir = nil` the display test is a **tautology**: the comparator calls `(>= pivot rank)` and `rank` is 0. | `occ-filter-base.el:216-228`; the pivot is always a nil-ctx rank, hence `>= 0` (D1). | `(>= pivot 0)` is true for every pivot. The list cannot respond to the threshold keys; only the `selectable` flags move. |
| **D6** | One object answers **two contexts**: the `ctsk` stores the live ctx, `occ-obj-rank` ignores it, `occ-obj-rank-max-decendent` reads it back. | `occ-obj-ctor.el:551-555` stores `ctx`; `occ-rank.el:594-600` ranks with `nil`; `occ-rank.el:570-575` ranks with `(occ-obj-ctx obj)` → `occ-obj-accessor.el:145-149`. | The §3.2 invariant is broken at the object, before any filter runs. |
| **D7** | Direction is expressible **only** as a bare head element in the spec; no call site accepts a direction keyword. | `occ-filter-base.el:327-333`, `:386-403`; `occ-select.el:182-200`; `occ-helm-method.el:425-451`; `occ-clock.el:282-297`. | A spec without a bare head silently means `t`, and no call site can override it. D4 makes the head easy to misread. |
| **D8** | The editor lists `occ-collections-default` (default + unnamed); clock-in lists `occ-collections-all`. | `occ-property-editor.el:453-454`; `occ-clock.el:288-289`; `occ.el:139-147`. | A task outside the default collection can never appear in the editor list, whatever the filter does. |
| **D9** | `:incremental` points are the distinct ranks in **tree order**, unsorted. | `occ-filter-config.el:57-61`. | `(nth pivot points)` is a legal threshold, but stepping the pivot does not sweep monotonically. The name over-promises. |
| **D11** | `:non-negative` encodes "rank >= 0" as "rank > -1", so inverting it gives **rank <= -2**, not rank <= 0. | `occ-filter-config.el:77-86` (`points-gen-fn` returns `(list -1)`, `compare-fn` is `>`); inversion at `occ-filter-base.el:216-228`. | The two directions are not mirror images: `dir = t` drops `-1` and below, `dir = nil` drops `-1` and above, so **-1 belongs to neither** and 0 belongs to only one. |
| **D10** | The **first** element of a spec owns the display closure, so a gate filter there replaces threshold pruning with its own comparison. | `occ-filter-base.el:355-380` returns the filter built for the head spec; helm reads *that* filter's display closure (`occ-helm-method.el:368`, `:379-384`). | **§3.5 as written puts `:positive` first**, whose points are `(list 0)` and comparison is `>` — under `dir = nil` the display test becomes `0 > rank`, i.e. only negative ranks: an empty list. |

---

### 2.1 The cause chain, in order

Five links. Every one is necessary; the last is what the author sees.

1. **The editor ranks against nil, but its objects carry a live context.**
   `occ-obj-build-ctsk-with` (`occ-obj-ctor.el:551-555`) stores the *live* ctx in
   the `occ-ctsk` (struct at `occ-obj.el:241-245`). `occ-obj-rank` on that object
   then ignores the slot and passes `nil` (`occ-rank.el:594-600`), while
   `occ-obj-rank-max-decendent` reads the slot back (`occ-rank.el:570-575`). One
   object, two contexts, no invariant saying which is authoritative.
2. **The display filter is what the user sees.** Helm candidates come from the
   display closure (`occ-helm-method.el:368`, `:379-384`); the selectable closure
   only sets the `selectable` flag that the RET gate reads
   (`occ-helm-method.el:112-127`).
3. **So the visible set is pruned by the *live-ctx* subtree maximum**, which is 0
   for every task that does not already match the current context.
4. **0 against a non-negative pivot is a tautology under `dir = nil`.** The
   comparator calls `(>= pivot rank)`, i.e. `(>= pivot 0)` (`occ-filter-base.el:216-228`).
5. **Therefore the display filter cannot remove anything, at any pivot.** Moving
   the threshold changes the `selectable` flags and the pivot, and the *list
   stays identical*.

That is why the symptom is "the list shows everything, most of it read-only"
rather than "the list is empty" or "the keys do nothing". The keys do something —
they just cannot change the displayed set.

**Which link to cut.** Link 3, by giving the `ctsk` one context for ranking. Cutting
link 4 instead (flipping `dir` to `t`) replaces `(>= pivot 0)` with `(>= 0 pivot)` —
true only when the pivot is 0 — so the list becomes empty as soon as any task
ranks above 0. That is a different wrong answer, not a fix.

### 2.2 Verdict on the `filter-dir` hypothesis: a real gap, not the cause

The claim to test: *`occ-obj-combined-dyn-filter` never passes `filter-dir`, so the
recursive builder always runs with its default `t`.*

**The direction is applied today. It arrives as data, not as a keyword.**

- `occ-list-filters` returns `(nil :incremental :identity)`
  (`occ-filter-config.el:125-131`).
- The editor call passes it through untouched: `occ-clock.el:325` →
  `occ-property-editor.el:614` → `:609` → `:542` → `:453-461` → `occ-select.el:74-96`
  → `:182-200` → `occ-helm-method.el:741` → `:425-451` → `:447-451`.
- `occ-obj-combined-dyn-filter` forwards the list unchanged
  (`occ-filter-base.el:400-403`).
- `occ-obj-build-dyn-filters-recursive` treats a leading non-keyword element as
  the direction and passes it down explicitly (`occ-filter-base.el:327-333`,
  `:369-374`): `nil` is neither a cons nor a keyword, so the sub-list is built
  with `:filter-dir nil`.

The `(filter-dir t)` default is only the default for a spec that has **no** bare
head. `occ-list-filters` has one.

**Decisive argument.** Even if the head were `t`, the symptom would not change.
Both branches are decided by the rank being 0, not by `dir`:

| `dir` | Display test | Result with rank 0 |
|---|---|---|
| `t` | `(>= rank pivot)` → `(>= 0 pivot)` | true only at `pivot = 0`; empty list otherwise |
| `nil` | `(>= pivot rank)` → `(>= pivot 0)` | true always |

A condition that is either "always true" or "true at one point" is not a pruning
filter, and no amount of direction plumbing makes it one.

There is also an observational check: if any task in the collection carries a
non-zero nil-context rank, `dir = t` would have produced an *empty* editor list
(all display ranks are 0 < pivot). The author sees a populated list, which is
itself evidence that `dir = nil` arrived.

**What is genuinely wrong about the direction plumbing** (D7): it exists only as
an untyped bare element in a data list. A spec without one silently means `t`; no
call site can override it; and the three stacked definitions of `occ-list-filters`
(D4) make the head easy to misread. That is worth fixing — as an explicitness
problem, not as the cause.

### 2.3 Two rules the spec must obey

Both follow from the machinery, and §3.5 violates one and ignores the other.

**Rule 1 — the head spec owns the display closure.** The recursive builder returns
the filter built for the *first* spec, and helm shows that filter's display
closure. So the first spec must be the threshold filter (`:incremental`). A gate
filter in that position replaces pruning with its own one-shot comparison: put
`:positive` first and the display test becomes `(> pivot rank)` with
`pivot = 0`, which under `dir = nil` keeps `rank < 0` — an empty list.
`occ-match-filters` gets this right (`:incremental` first, `occ-filter-config.el:139-148`).

**Rule 2 — `dir` flips gate filters too.** `dir` reaches every spec in the chain,
so each gate means the opposite of its name when `dir` is `nil`:

| Gate | pivot | compare | `dir = t` keeps | `dir = nil` keeps | mirror? |
|---|---|---|---|---|---|
| `:incremental` | a data rank | `>=` | `rank >= pivot` | `rank <= pivot` | yes |
| `:positive` | `0` | `>` | `rank >= 1` | `rank <= -1` | yes — 0 is excluded both ways |
| `:non-negative` | `-1` (sentinel) | `>` | `rank >= 0` | `rank <= -2` | **no** — see Rule 3 |
| `:negative` | `0` | `<` | `rank <= -1` | `rank >= 1` | yes |

So "keep rank > 0" under `dir = nil` must be written `:negative`. A gate is not
direction-neutral, and no name in the filter set says so.

**Rule 3 — the pivot must be the boundary value, and the comparison must carry
the inclusivity.** With `>` and pivot `p`, `dir = t` keeps `rank > p` and
`dir = nil` keeps `rank < p`: the two sets are disjoint and **p belongs to
neither**, which is exactly right for "positive" (`p = 0`) and exactly wrong for
`:non-negative`. `:non-negative` gets its boundary by stealth: it encodes
"rank >= 0" as "rank > -1", and inverting *moves the comparison, not the
sentinel*, so the far side becomes `rank < -1`, i.e. `rank <= -2`. The band
`-1 … 0` is silently dropped in both directions (D11).

Correct form, with the anchor value as the boundary and `>=` as the inclusive
comparison:

```elisp
(occ-obj-build-static-filter :non-negative
                             "Non-Negative"
                             :points-gen-fn #'(lambda (ctx sequence &key rank)
                                                (list 0))   ; 0 is the boundary
                             :compare-fn #'>=               ; boundary included
                             ...)
```

Then `dir = t` keeps `rank >= 0` and `dir = nil` keeps `0 >= rank`, i.e.
`rank <= 0` — the mirror the name promises. For integers this is **identical to
today in the `t` direction** (`> -1` ⇔ `>= 0`), so the clock-in list cannot
change; only the inverted direction is repaired. That makes it a safe edit.

The rule does not apply to `:incremental`, whose pivot is a sampled data rank
rather than a boundary; `>=` already mirrors it because the pivot itself is the
included value.

**The consequence that decides the design question.** Gates placed after the head
do not prune the display at all — they only clear `selectable`. And the head's own
comparison keeps `rank <= pivot` when `dir = nil`, i.e. the *bottom* of the
distribution, which always contains the rank-0 tasks. So:

> `dir = nil` and "no rank-0 tasks in the editor list" cannot both be true.

Under `dir = t`, they are the same requirement: rank-0 tasks fall below the pivot
and disappear without any gate at all.

### 2.4 What must be done, in order

| # | Change | Work item | Why here |
|---|---|---|---|
| **F1** | Add the nil-ctx method for the subtree maximum (`occ-rank.el:393`). | U-2 | F2 has nothing to call without it. |
| **F2** | Specialise `occ-obj-rank-max-decendent` on `occ-ctsk` to pass `nil`, mirroring `occ-obj-rank` (`occ-rank.el:594-600`). **Keep the ctx slot** — the editor needs to know which context it is editing toward. | U-3 | Cuts link 3 of §2.1; makes pruning exist at all. |
| **F3** | In any policy, `:incremental` must be the first *filter* (Rule 1). | U-4 | Otherwise the display is the gate's one-shot comparison (D10). |
| **F4** | Decide the editor's direction and gate together (§5.3). The recommended policy needs no gate at all. | U-6, U-9 | Rules 2 and the §5.3 argument. |
| **F5** | Collapse the three `occ-list-filters` definitions to one. | U-1 | The direction head must be readable (D4). |
| **F6** | Decide the editor's collection scope (D8). | U-10 | Independent of the filter; caps what can ever be listed. |

Verifiable order: F1 → F2 → F3 → F4. F5 any time. F6 is a decision, not code.

**What not to do:**

- do **not** flip `dir` to `t` as the fix for "nothing is pruned" — it swaps one
  wrong answer for an empty list (§2.1, last paragraph);
- do **not** remove the `ctx` slot from `occ-ctsk` to make the two contexts agree —
  the editor uses that ctx to build the properties it writes;
- do **not** sort `sequence` or `points` — tree order is what makes read-only
  ancestors displayable (§3.6);
- do **not** add a second selector (U1);
- do **not** put a gate filter first (Rule 1).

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
  (list t            ; see §5.3: the inversion lives in the context, not here
        :incremental ; must be the first filter — it owns the display closure (§2.3)
        :identity))
```

Read: rank against **nil context**; pivot a threshold over the result and keep the
slice **above** it; identity as the tail. No gate filter: with `:incremental`
first, rank-0 tasks fall below the pivot on their own — and when *every* rank is
0 the pivot is 0 and the whole list survives, which is exactly the §5.1 fallback,
obtained without a gate.

**Superseded shape.** An earlier draft of this section read
`(nil :positive :incremental :identity)`. It cannot work, for two independent
reasons: `:positive` first replaces pruning with a one-shot comparison (D10), and
under `dir = nil` the gates mean the opposite of their names (§2.3). The shape
above is the one to implement; §5.3 records why the direction is `t`.

### 3.6 What `dir = nil` will and will not do

`dir` inverts the comparison (`occ-filter-base.el:216-228`) and the pivot step
(`:230-247`). With `>=` as the compare function, `dir = t` keeps `rank >= pivot`
and `dir = nil` keeps `rank <= pivot`.

So the direction chooses **which end of the rank distribution is kept**. It does
not sort, and it does not know about tree level. Note that it also flips the gate
filters (§2.3): under `dir = nil`, `:positive` keeps negatives and `:negative`
keeps positives. Consequences to accept:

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
| **U-9** | Make direction explicit instead of implicit. Either plumb a `filter-dir` keyword through `occ-obj-combined-dyn-filter` → `occ-obj-select` → `occ-obj-helm-build-collection-source`, or keep the bare-head convention and signal an error when a spec has no direction element. | `occ-filter-base.el:327-386`; `occ-select.el:74-200`; `occ-helm-method.el:425-451` | Direction can no longer default silently to `t`, and both policies state theirs in one visible place. |
| **U-11** | Give `:non-negative` its true boundary: pivot `0` with `>=` instead of pivot `-1` with `>`, so the inverted direction keeps `rank <= 0` (Rule 3). | `occ-filter-config.el:77-86` | `dir = t` keeps the same set as today; `dir = nil` keeps `rank <= 0`; no rank falls into both or neither except at the boundary, deliberately. |
| **U-10** | Decide the editor's collection scope: `occ-collections-default` (default + unnamed) as today, or `occ-collections-all` as the clock-in list uses. | `occ-property-editor.el:453-454`; `occ-clock.el:288-289` | If a task in a non-default collection must be editable, the call site changes; otherwise the limitation is documented and can stop surprising anyone. |

U-1 through U-5 and U-11 are core defects (G21). U-6 and U-9 are design
decisions about direction — U-9 is **decided in principle and deferred**: the
author calls the bare non-keyword element "ugly and confusing" and wants a
declarative form (Q16); U-10 is a scope decision. U-7 is user layer (G22). U-8 keeps the
canonical doc in sync (`AGENTS.md` requires it).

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

**The fallback comes for free.** The policy in §3.5 needs no gate at all: with
`:incremental` first and `dir = t`, rank-0 tasks sit below the pivot and vanish
whenever some task ranks higher, and when *every* rank is 0 the pivot is 0 and the
whole list survives. Both halves of the recommendation — "keep rank > 0" and
"never empty" — fall out of the threshold. A gate filter would only add the
flipping problem of §2.3.

### 5.2 Other open items

- **Q13 / G23** — shape of the user-supplied priority lattice. Independent of this
  work, but it decides how a user weights `level` against `currfile`.
- **U-7 placement** — shipped example vs skeleton only (Q15 says both).
- **Performance** — the nil-ctx subtree max is computed per candidate per display
  closure invocation. Rank caching already exists per (task, ctx)
  (`occ-ranktbl`); confirm the nil-ctx entry is cached too, otherwise the display
  closure becomes O(tasks x subtree).

### 5.3 Which end does the editor show?

Once F1 and F2 are in, the direction becomes observable, so it has to be decided
rather than inherited. The arithmetic, from §2.3:

- `dir = t` keeps `subtree-max >= pivot` — the **top** of the nil-ctx distribution;
- `dir = nil` keeps `subtree-max <= pivot` — the **bottom**.

With nil-ctx ranking, most tasks in a normal org file sit at rank 0 (no `key`, no
`status`, no `timebeing`), so "the bottom" means "the tasks with the least signal":
the first screen would be the least informative half, and the tail of the list
would be exactly the tasks a threshold is supposed to hide. That is the literal
reading of Q1, and it is not what a "pick a task to fix" screen wants.

| Option | Policy | Consequence |
|---|---|---|
| **A. Literal Q1** | `(nil :incremental :negative :identity)` — note the gate flip (§2.3) | Bottom end first; rank-0 tasks always present; the gate must be spelled `:negative` to mean "rank > 0", which no reader will guess. |
| **B. Recommended** | `(t :incremental :identity)` — §3.5 | Top end first; rank-0 tasks fall below the pivot by themselves; gates read normally; the fallback of §5.1 emerges without a gate. |
| **C. Invert in the rank function** | user layer returns `(- rank)` | Keeps `dir` untouched, but breaks the select/display scale invariant unless both rank functions invert, and hides the inversion from the policy. Rejected. |

**Recommendation: B.** The "opposite direction" of Q1 is still honoured, but it is
carried by the *context* rather than by the comparison: the clock-in selector
ranks against the live context (what matches), the editor ranks against no
context (what is worth having), and the two therefore select opposite things
without the arithmetic being mirrored as well. Option A is defensible only if the
author wants the least-prioritised tasks first, and then the gate spelling in
§2.3 has to be accepted as part of the design.

**A limitation to accept either way.** One `dir` flips both the comparison and the
pivot step (`occ-filter-base.el:216-247`). "Keep the top slice but step downward"
is therefore not expressible. If that is the wanted UX, the engine needs a second
parameter, which contradicts U6's "one permanent direction"; decide that here or drop the idea.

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
| A8 | Two tasks with different nil-ctx ranks, editor list open | the **displayed** set changes when `M-<up>` / `M-<down>` move the pivot — proving the display filter is not the tautology of D5 | U3, U4 |
| A9 | A spec with no direction element | the policy is rejected loudly, or its direction is stated explicitly; it never silently becomes `t` | U6, U9 |
| A11 | `:non-negative` in both directions | `dir = t` and `dir = nil` keep `rank >= 0` and `rank <= 0` respectively; no rank is dropped by both | U11 |
| A10 | A task with rank 0 under nil ctx, and another task ranked above 0 | the rank-0 task is absent from the list; with every rank at 0, the list is not empty | U4, §5.1 |

---

## 7. Verification plan

| Layer | How | Covers |
|---|---|---|
| Unit | `ert` over `occ-obj-static-to-dyn-filter` with a synthetic sequence and stub rank functions | the invariant (§3.2), direction inversion, pivot stepping, `:positive` semantics |
| Unit | `ert` over `occ-obj-rank` / `occ-obj-rank-max-decendent` on a synthetic task tree with nil ctx | U-2, U-3 |
| Integration | build both policies over the same task list and compare selectable vs displayed sets | U1, U2, U5 |
| Unit | `ert`: display closure with an identically-0 display rank and `dir = nil` returns the whole sequence (documents D5); with nil-ctx ranks it returns a strict subset (proves the fix) | A8 |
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
| U6 `dir` permanent | §3.6, §5.3 | U-9 | A2, A9 |
| Direction as explicit data | §2.2, §3.4 | U-9 | A9 |
| Rank-0 policy | §5.1, §2.3 | U-4, U-6 | A10 |
| Gate inversion is a true mirror | §2.3 (Rule 3) | U-11 | A11 |
| U7 rank is user policy | §3.3 | U-7 | — |
| Degrade when empty | §3.1 | none (already true) | A5 |
| Editor scope | §2 (D8) | U-10 | — |

Note: §5.3 recommends `dir = t` for the editor, which changes the value of U6's
one direction but not its shape (one parameter, permanently part of the spec).

---

## 9. Definition of done

1. U-1 … U-5 and U-8 landed; U-6 decided and reflected in the spec; U-7 optional.
2. `PROJECT_UNDERSTANDING.md` §5 rewritten to describe the implemented behaviour
   instead of the defect, and §7 updated with U-6's decision.
3. G21 closed in `IMPLEMENTATION_PLAN.md`; G22 updated if U-7 landed.
4. Both selectors exercised over the same task tree in one headless test (A6).
5. The display filter is provably non-tautological (A8): a test fails if a future
   change reintroduces a rank scale mismatch.
6. U-9 and U-10 decided and recorded; U-6 reflects §5.3.
5. No behaviour change to the clock-in list (A7).
