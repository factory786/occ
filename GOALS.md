# GOALS — OCC (Org Context Clock)

## Vision

A task/todo application should be **proactive** (`doc/vision.org`): it should
notice what you are doing and offer the right action, instead of waiting for you
to remember it.

For OCC specifically: **clocking a task and being in that task's context should
stay in sync**, and OCC is the thing that keeps them in sync.

## Goals

1. **Zero-attention clocking.** The common case — you moved to a different
   project, you should be clocking something else — is handled without a
   command, a menu, or a remembered keystroke.
2. **Context is a property of the task.** `ROOT`, `CURR_FILE`, `GIT_BRANCH`,
   `TIME_BEING`, ... live in the task's own org drawer. The task carries its
   context with it, so matching needs no separate configuration.
3. **Rank, do not filter with rules.** Tasks are scored against the live context
   and presented best-first. Weights are declared as inequalities and solved,
   not sprinkled through the code.
4. **Sync is bidirectional.** Either the task moves to the context (*match*) or
   the context moves to the task (*checkout*). Both are first-class.
5. **Always accounted for.** If nothing matches, an unnamed task absorbs the
   time. A gap in the clock is a bug, not a state.
6. **Low ceremony.** Prompts are timed and auto-close; quiet mode exists; the UI
   is keyboard-only and exits on selection.
7. **One engine, two policies.** Clocking in and editing a task to match are the
   same operation with opposite parameters. One selection pipeline, one filter
   engine, two declarative policies — never two code paths that drift.
8. **Open property protocol.** A property is a set of methods. Adding one must
   not require touching a registry, a class, or a switch statement; the menus,
   rank sets and checkout sets follow automatically from reflection.

## Non-goals

- Not a general project-management tool, not an org-agenda replacement, not a
  reporting suite (only light day-summary/report helpers exist).
- Not portable to plain Emacs: Spacemacs (`core-keybindings`) is assumed.
- Not a multi-user or server component; state is local buffers and timers.
- Not a fork of the vendored `deps/` packages. Fixes go in `occ-*.el`.

## Design principles (binding)

| Principle | Consequence |
|-----------|-------------|
| Proactive, not reactive | Timers and buffer-switch hooks are the primary entry points; commands are the secondary ones. |
| Polymorphism over parameter threading | One accessor covers marker, tsk and subclasses, instead of `(or a b c)` chains. Indirection is deliberate (`doc/devel.org`). |
| Runtime reflection over registries | Supported property sets come from scanning `cl-defmethod` signatures. Do not refactor this away. |
| Not run ahead | Base feature first, advanced feature second. Unfinished features stay as explicit `(occ-error "Implement it.")` stubs. |
| Read-only contexts | A context is derived state; only tasks (org entries) are writable. |
| Properties are user code | Concrete properties live in the user's file (`occ-property-methods.el`); core sees them only through the `impl` generics and must not encode their policy. Rank values, including any notion of "higher-level tasks rank higher", belong to a property method. The property *weights* are likewise user configuration, not core defaults. |
| Cache with invalidation | Ranks are cached per (task, context); every write path must reset the affected ranks. |

## Success criteria

- The user never has to ask "what am I clocked into?" and never finds an
  unclocked stretch caused by OCC's own inattention.
- A wrong clock is corrected by OCC proposing a fix (edit properties, checkout,
  or unnamed task) rather than by the user hunting through the task tree.
- Adding a new context property takes one file of methods and no other edits.
- When OCC must ask the user to make a task match, the task it offers is a
  *higher-level* one, so a single edit covers everything below it.
- Changing selection behaviour means editing a policy (a spec list and two rank
  functions), never touching the engine.
