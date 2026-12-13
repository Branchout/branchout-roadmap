# 005 — Modules on the PATH (`BRANCHOUT_MODULES`)

Status: draft.

## Problem

`branchout <module>` runs one of two things: a function inside `branchout`, or an executable
`branchout-<module>` in the same directory as `branchout`. Every module has to ship inside
the branchout repository and its packages.

That stops modules from living in their own repositories with their own release cycle, which
is what `branchout-todo` (spec 007) needs. The obvious fix, searching the whole PATH for
`branchout-<whatever was typed>`, has two problems:

- **Any typed word runs a program.** Every `branchout-*` executable anywhere on the PATH
  becomes a branchout command, including ones the user never meant to expose, and ones a
  directory early on the PATH happens to contain.
- **Dependencies are invisible.** Nothing in the projection says which modules its team
  relies on, so a teammate missing one finds out from an error.

## Goals

1. A projection names the extra modules it uses: `BRANCHOUT_MODULES` in the `Branchoutfile`.
2. `branchout <name>` searches the PATH only when `<name>` is listed. Anything else behaves
   exactly as it does today.
3. Built-in modules always win, so a listed module can't replace a built-in one.
4. The user can see which modules a projection lists and where each one resolves.
5. A module outside the branchout repository gets the same environment as a built-in one.

## Non-goals

- Installing modules. `branchout` finds them, and packaging (spec 004) or the user installs
  them.
- Per-user modules in `branchoutrc`. The module list is a team decision, committed and
  reviewed with the projection. A user can still run any program directly.
- Version constraints between `branchout` and a module (see Future work).
- Lookup outside a projection. With no `Branchoutfile`, nothing is listed, so nothing is
  searched for.

## Design

### Configuration

```
BRANCHOUT_MODULES="todo"
```

A space-separated list of module names in the `Branchoutfile`. Each name must match
`^[a-z][a-z0-9-]*$`. A name with a slash, a dot or anything else is rejected, so a listed
name can never become a path.

### Dispatch order

`execute` in `branchout` becomes:

1. A function `branchout_<module>`: as today.
2. An executable `${BRANCHOUT_PATH}/branchout-<module>`: as today.
3. **New:** if `<module>` is in `BRANCHOUT_MODULES`, the first `branchout-<module>` on the
   PATH (`command -v`), skipping a match inside `BRANCHOUT_PATH`, which step 2 already
   checked.
4. Otherwise the existing "not installed" error.

Step 3 runs only after steps 1 and 2 fail, so built-in commands pay nothing for it.

### Reading the list

Today `execute` reads the `Branchoutfile` only for function modules (it sources
`branchout-configuration` and `branchout-environment` there). Step 3 needs the list before
exec, so the dispatcher finds the projection the same way `branchout-environment` does, and
reads only `BRANCHOUT_MODULES` from its `Branchoutfile` (`grep '^BRANCHOUT_MODULES='`).
It does not source the whole file, and it doesn't fail outside a projection: there the list
is empty.

### The module's environment

Before exec, the dispatcher exports `BRANCHOUT_PATH` (the directory of the running
`branchout`). An external module sources `${BRANCHOUT_PATH}/branchout-configuration` and
`${BRANCHOUT_PATH}/branchout-environment`, exactly as built-in modules do. That's the
contract for a module living outside the repository: it uses the installed branchout's
helpers, and never a copy of its own.

### Seeing what's listed

`branchout modules` prints each listed module and where it resolves:

```
todo    /home/user/.local/bin/branchout-todo
github  not found on PATH
```

`branchout help` adds the listed modules under "Modules", so the help shows what this
projection uses.

## Error handling

| Case | Message |
|---|---|
| listed, not on the PATH | `branchout-todo is listed in BRANCHOUT_MODULES but is not on the PATH` |
| listed, same name as a built-in | warning on `branchout modules`: the built-in runs and the listing has no effect |
| invalid name in the list | `BRANCHOUT_MODULES has an invalid module name: <name>`, raised only when dispatch reaches step 3 or by `branchout modules`, so a bad entry can't break built-in commands |
| not listed, not built in | unchanged: `branchout-<name> is not installed (or doesn't exist)` |

An unlisted name is never looked up, not even to suggest listing it.

## Testing

bats, in `bats/branchout-modules.bats`, with a fake `branchout-<name>` in a directory put on
the PATH:

- listed and on the PATH: it runs, with `BRANCHOUT_PATH` exported;
- listed and missing: the listed-but-missing error;
- on the PATH but not listed: the existing error, and the fake is never run;
- a listed name that matches a built-in: the built-in runs;
- outside a projection: nothing is looked up;
- invalid names (`../x`, `a/b`, `A`, empty) are rejected;
- `branchout modules` output, found and not found.

## Migration

None. With `BRANCHOUT_MODULES` unset, dispatch behaves as it does today. The branchout
projection adds `BRANCHOUT_MODULES="todo"` once `branchout-todo` ships.

## Future work

- **Version requirements.** A module declares the oldest `branchout` it works with, and
  `branchout` checks it before exec.
- **Install hints.** An optional install command per module, printed by the
  listed-but-missing error.
