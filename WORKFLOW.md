# WORKFLOW.md — how work is requested, planned, implemented and delivered

**Document type:** development workflow
**Project:** OCC (Org Context Clock)

This file defines *how* work happens here. It does not say *what* to build:
`REQUIREMENTS.md`, `PROJECT_UNDERSTANDING.md`, `GOALS.md` and
`IMPLEMENTATION_PLAN.md` remain authoritative for requirements, behaviour, goal
status and strategy. `AGENTS.md` defers to this file for day-to-day process.

## Modes

| Mode | Use | Scope | Merge authority |
|---|---|---|---|
| **Interactive Mode** (default) | The author asks for one thing and reviews it. | One coherent unit: one goal or one document. | Explicit approval before merge. |
| **Milestone Mode** | The author asks to plan and implement the next milestone. Material questions are asked first. | One milestone from the registry. | Pre-authorized per validated goal inside that milestone. |
| **Bulk Milestone Stack Mode** | The author asks to implement all remaining milestones. | All milestones, one at a time. | Inherited per milestone from Milestone Mode. |

### Mode relationships

- **Milestone Mode** is the planning wrapper. It asks the material questions,
  records the answers, then executes the milestone goal by goal.
- **Bulk Milestone Stack Mode** repeats Milestone Mode per milestone. It is not a
  blanket authorization: the per-milestone questions and stop conditions still
  apply.
- **Interactive Mode** may not implement a goal that no milestone lists.

### Decision register

Material decisions live in `PROJECT_UNDERSTANDING.md` §7 with stable `Q<n>` IDs
and one status: settled, deferred, or open. There is no separate decisions file;
that section *is* the register. Record a decision before relying on it, and keep
the affected goal or milestone in sync when it changes.

## Non-negotiable gates

These hold in every mode, including bulk ones.

1. **Order of work: understand → plan → implement.** No source change starts
   before the behaviour is described in `PROJECT_UNDERSTANDING.md` and the work
   is placed in a milestone. This is the project's standing instruction, not a
   formality.
2. **Hard stop before implementation.** Before creating a branch or editing
   implementation code for a milestone, the agent MUST:
   - select exactly one non-deferred milestone from the registry in
     `IMPLEMENTATION_PLAN.md` §7;
   - study the current state (`GOALS.md` status, the milestone's goals, the
     affected source, open `Q` decisions);
   - send the complete question batch and stop;
   - receive answers or an explicit delegation such as "use your
     recommendation"; and
   - record the answers in `PROJECT_UNDERSTANDING.md` §7 (new `Q` entry) and in
     the milestone's decision log in `IMPLEMENTATION_PLAN.md` §7.
3. **"No material questions" is still a checkpoint.** State the selected
   milestone, exit condition, scope, recommended decisions and that no material
   questions remain — then ask for authorization. The original mode request is
   not authorization.
4. **One goal per branch and commit.** A milestone is not a branch. Do not bundle
   goals. If two goals cannot be separated safely, stop and ask how to split
   them.
5. **No milestone skipping.** Do not start a later non-deferred milestone while
   an earlier one is incomplete.
6. **Goal IDs are not milestone numbers.** `GOALS.md` areas group goals; the
   registry in `IMPLEMENTATION_PLAN.md` §7 assigns each goal to exactly one
   milestone. A goal not in the registry is backlog and cannot be selected.
7. **A partial goal keeps its milestone incomplete.** A milestone closes only
   when every required goal is ✅ or explicitly ⏸ Deferred in the docs.
8. **Documentation conflicts stop the run.** If `GOALS.md`,
   `IMPLEMENTATION_PLAN.md`, `REQUIREMENTS.md` and `PROJECT_UNDERSTANDING.md`
   disagree about scope, status or order, reconcile before implementing.
9. **Clean worktree.** Finish or preserve unrelated work first. Never mix
   pre-existing uncommitted changes into a goal commit.
10. **`agent/master` only.** No agent session commits to, merges into, or pushes
    `master`. If a task appears to require it, stop and ask.
11. **`deps/` is not ours.** Vendored packages are read-only for OCC work. Fix
    upstream or work around; never patch `deps/` for an OCC fix.
12. **`occ-property-methods.el` is the end user's file.** Rank values, level
    preferences and nil-context behaviour of a property belong in a property
    method, never in the engine (`PROJECT_UNDERSTANDING.md` §1.5).
13. **Docs travel with the change.** A commit that changes behaviour updates the
    docs that describe it, in the same commit. Stale commentary counts as a
    defect.
14. **No secrets and no personal data** in any document, test fixture or log.

## Verification gates

A goal is not done because the code exists. Each goal names its verification
layer in `GOALS.md`; the layers are:

| Layer | Command | Notes |
|---|---|---|
| Load | `cask install` then batch load | must not error |
| Compile | `cask build` | new warnings are failures once a baseline exists (G19) |
| Test | `cask exec emacs --batch -l occ-test.el -f ert-run-tests-batch-and-exit` | the regression gate (G2) |
| Objects | `M-x occ-do-verify-objects` on a fixture org file | property/org consistency |
| Docs | every `file:line` citation resolves; cross-references not dangling | mechanical, cheap |
| Manual | Spacemacs: helm session, keys, `ReadOnly`, proactive timer | human-only, cannot be automated |

The manual layer exists because `occ-mode.el` requires Spacemacs'
`core-keybindings`. Any claim of "verified" must name which layers ran and which
Emacs/org versions were used.

## INTERACTIVE MODE

**I1.** Read `PROJECT_UNDERSTANDING.md` for the affected behaviour before
answering or acting. Do not propose a change that contradicts §1.5 (layers),
§4.2 (select/display scale) or §3.3 (rank is user policy).

**I2.** If the request is documentation, write it against the code with
`file:line` citations, then verify the citations.

**I3.** If the request is implementation, confirm the goal exists in `GOALS.md`
and is scheduled in a milestone. If it is not, add it there first.

**I4.** Report what changed, what was verified and what remains open. Never
report a shimmed or partial run as a full verification.

## MILESTONE MODE

### MM1. Scope and authorization

Invoking Milestone Mode authorizes: studying the repository, selecting or
confirming one non-deferred milestone, asking all material questions, recording
the answers, and implementing that milestone's goals one at a time.

It does not authorize work outside the milestone, changes to `deps/`, or
force-pushing shared history.

### MM2. Study the current state

Before asking anything, inspect:

1. `GOALS.md` — status of the milestone's goals and any partial or blocked ones.
2. `IMPLEMENTATION_PLAN.md` §7 — milestone definition, required goals, exit
   condition.
3. `REQUIREMENTS.md` and `PROJECT_UNDERSTANDING.md` for the affected behaviour.
4. The affected source, and the verification layers that can actually run.
5. Open and deferred decisions in `PROJECT_UNDERSTANDING.md` §7.

Do not ask what these documents already answer, and do not silently resolve a
conflict between them.

### MM3. Ask all material questions — then stop

One batch, before any branch or code change. For each question: why it matters,
a recommended answer with rationale, and the consequence of choosing otherwise.
Cover at least:

- the selected milestone and whether any goal should be deferred;
- goal order inside the milestone, and whether any goal should be split;
- open `Q` decisions the milestone depends on;
- acceptance criteria and which verification layers will be used;
- how partially implemented goals are treated;
- any limit on the run.

Kickoff format:

```text
Milestone: <id and name from IMPLEMENTATION_PLAN.md §7>
Exit condition: <quoted>
Current status: <complete | partial | not started, with evidence>

Recommended scope:
- <goal IDs, in order>

Questions:
1. <question>
   Recommendation: <answer and rationale>
   If you choose differently: <consequence>
```

### MM4. Execute, one goal at a time

For each goal, in registry order:

1. branch from the current `agent/master`;
2. implement the smallest change that satisfies the goal's acceptance criteria;
3. run every applicable verification layer and record the result;
4. update `GOALS.md` (status + evidence), `CHANGELOG.md`, and any doc the change
   makes stale — in the same commit;
5. merge fast-forward into `master` and push, when the mode authorizes it;
6. if the goal cannot be finished, leave it 🟡 with a precise note on what
   remains, and stop rather than starting the next goal.

### MM5. Close the milestone

Update the milestone's status and decision log in `IMPLEMENTATION_PLAN.md` §7,
refresh the `GOALS.md` status summary, and state the next non-deferred milestone.
A milestone with a 🟡 or ⬜ goal does not close.

## BULK MILESTONE STACK MODE

**B1.** Run Milestone Mode for the earliest incomplete non-deferred milestone.

**B2.** Do not skip a milestone because it is hard, and do not renumber to make
one easier.

**B3.** Stop the whole run — not just the milestone — if a gate in this file is
violated, a documentation conflict appears, or a goal turns out to need a
decision the author has not made.

**B4.** Report per milestone: goals completed, verification layers run, evidence,
and what remains.

## Delivery

- **`agent/master` is the only branch an agent writes to.** Commit, merge and
  push there, and nowhere else.
- **`master` belongs to the author.** Never commit to it, never merge into it,
  never push it from an agent session, not even when a request says "merge" —
  "merge" means keep `agent/master` current and pushed, not cross-branch
  delivery. Promoting `agent/master` to `master` is the author's action.
- One goal per commit; the commit message names the goal ID.
- Keep `agent/master` linear: rebase or fast-forward locally, never merge other
  branches into it.
- Push `agent/master` after every completed goal so the branch never lags.
- No force-push to shared history.

## Document responsibilities

| Document | Responsibility |
|---|---|
| `AGENTS.md` | Repository facts, constraints, gotchas; defers process to this file |
| `PROJECT_UNDERSTANDING.md` | How it works now, verified; decision register §7 |
| `REQUIREMENTS.md` | What must be true (R1–R15) |
| `GOALS.md` | Goal register, status, acceptance criteria, evidence |
| `IMPLEMENTATION_PLAN.md` | Gaps, phases, **milestone registry §7**, verification feasibility |
| `UNMATCHED_SELECTOR.md` | Specification of the next major requirement |
| `CHANGELOG.md` | What changed in the docs and why |
| `doc/occ-design.org` | Canonical design; kept in sync when architecture changes |
