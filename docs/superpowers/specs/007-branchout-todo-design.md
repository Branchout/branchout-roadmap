# 007 — `branchout-todo` design

Status: draft. Repository: [Branchout/branchout-todo](https://github.com/Branchout/branchout-todo).

## Problem

The `todo` skill builds a good daily list: ranked, deduplicated by reproducible ids, drawn
from every source a workspace and its user configure. Then it stops, on purpose ("Do not
start any item"). Work begins one item at a time, by hand, in whichever terminal is free,
and nothing remembers where each item got to.

The review orchestrator (`review-branchout-prs.sh`) shows that the other half already works:
it finds work, keeps a capped pool of Claude sessions in tmux windows, watches each
session's transcript for a verdict, and leaves the session open when a person is needed.
But it only knows one kind of work (a PR review), with one step (approve or request changes).

`branchout-todo` joins the two. The todo sources feed a backlog. A manager moves backlog
items through their stages, one Claude session per stage, never running more than the pool
size at once.

## Goals

1. Keep a backlog of todo work in a store: beads when `bd` is installed, otherwise a plain
   state directory.
2. Groom the backlog. Keep **ready work at three times the pool size** (15 for a pool of 5)
   by promoting items from the icebox, and leave the rest in the icebox.
3. Move each item through its stages: `idea → scope → plan → detail → review → complete`,
   and to `notneeded` from any of them.
4. Run up to `BRANCHOUT_TODO_SESSIONS` (default 5) sessions at once, each advancing one item
   by one stage.
5. Open a session in tmux or Konsole, as configured. When an item already has a live
   session, find it and focus it instead of starting another.
6. Stay a branchout module in its own repository: `branchout todo <command>`, found through
   `BRANCHOUT_MODULES` (spec 005), configured in the `Branchoutfile` and `branchoutrc`,
   tested with bats.

## Non-goals (v1)

- Sprint planning, estimates or velocity. The only capacity rule is the ready buffer.
- Changing the `todo` skill's reporting contract. It still never starts or changes work.
- Running sessions in the claude-workers container. v1 runs locally, as the user.
- Replacing the review orchestrator. See [Future work](#future-work).
- Any terminal other than tmux and Konsole.

## Architecture

```
 todo sources ──▶ /todo --json --all ──▶ branchout todo groom ──▶ store (beads | state dir)
                                                                     ▲            │
                                                     outcome         │            │ ready items
                                                                     │            ▼
                                     wrapper ◀── terminal backend ◀── branchout todo run
                               (one claude session                   (manager, pool of N)
                                per item and stage)
```

Three loops, each owned by one command:

| Loop | Command | Cadence | Does |
|---|---|---|---|
| Groom | `branchout todo groom` | on start, every `BRANCHOUT_TODO_GROOM_INTERVAL`, and whenever ready work falls below the target | reads the sources, updates the backlog, fills the ready buffer |
| Dispatch | `branchout todo run` | every poll (default 60s) | collects outcomes, frees slots, starts sessions on ready items |
| Work | the wrapper, one per session | the session's lifetime | drives one stage of one item and reports the outcome |

### Two axes per item

An item has a **stage** (how far the work has got) and a **position** (whether it is
wanted now). They change independently.

**Stage**, in order. An item *at* a stage has that stage's document written. The next session
writes the next one.

| Stage | Means | The session that moves it on |
|---|---|---|
| `idea` | a line from a source, nothing more | writes `scope.md`: what, why, done-when, which repos; or decides `notneeded` |
| `scope` | the work is bounded | writes `plan.md`: approach, steps, risks |
| `plan` | the approach is chosen | writes `detail.md`: files, functions, tests, in order |
| `detail` | ready to build | builds it in a worktree, raises the PR(s); stage becomes `review` |
| `review` | waiting on reviewers | none: the item is blocked until the PR is merged (→ `complete`) or closed |
| `complete` | done | terminal |
| `notneeded` | dropped, from any stage, with the reason | terminal |

Every session may also end with the item **blocked** (it waits on a person, a date or
another item) or **needs-you** (the session stays open for the user).

Items whose source already describes them well can start later than `idea`: a source may
set an initial stage (a PR to review starts at `detail`, see Future work).

**Position**:

| Position | Means |
|---|---|
| `icebox` | known, not wanted yet |
| `backlog` | wanted; ready when also unblocked, unclaimed and not in a terminal or `review` stage |
| `active` | claimed by a running session |

### Gates

Some transitions should wait for the user even when a session could carry on.
`BRANCHOUT_TODO_GATES` lists stages where the session stops and asks for sign-off before the
next stage starts. The default is `plan` (the user approves the plan before anything is
built). A gated item ends its session as `needs-you`. `branchout todo approve <id>`, or
approving inside the open session, puts it back in the ready set.

## Components

### `branchout-todo` (dispatcher)

`branchout todo <command>`:

| Command | Does |
|---|---|
| `groom [--dry-run]` | one groom pass, printing what it promoted, added and marked stale |
| `run [--dry-run]` | starts the manager, and in tmux mode the dashboard; attaches if one is already running |
| `status` | the board: per stage and position, active sessions and their state |
| `open <id>` | focus the item's live session, resume its last one, or start one |
| `move <id> icebox\|backlog\|notneeded [reason]` | manual moves |
| `approve <id>` | pass a gate |
| `where` | store backend, state directory, terminal backend, pool size and target |

### Store (`branchout-todo-store`)

A sourceable helper with one interface and two backends:

`store_list [filter]`, `store_get <id>`, `store_upsert <id> <fields>`,
`store_set <id> <field> <value>`, `store_claim <id> <session>` (atomic, fails if claimed),
`store_release <id>`.

- **beads**, used when `BRANCHOUT_TODO_STORE` is `beads`, or `auto` and `bd` is on the PATH.
  The todo id is the bead's external reference, so grooming updates the bead instead of
  making a new one. Rank is the bead's priority. Blocked items are blocked beads, and an
  item waiting on another item is a dependency between them. Stage and position are labels.
  `bd ready` gives the ready set.
- **dir**, the fallback: `$BRANCHOUT_STATE/todo/items/<key>/` with one file per field
  (`stage`, `position`, `rank`, `next`, `waits_on`, `session`). `<key>` is the id encoded
  to be safe as a filename (`repo#104` → `repo%23104`). Claim is `mkdir <key>/claim`, which
  is atomic.

Whichever backend is used, each item's stage documents (`scope.md`, `plan.md`, `detail.md`,
`outcome.log`) live in `$BRANCHOUT_STATE/todo/items/<key>/`. The store holds state, and the
directory holds the work.

All of it is in `$BRANCHOUT_STATE`, which is private to the user. None of it goes in a
projection repository or the brain.

### Groomer (`branchout-todo-groom`)

1. Run `branchout claude -- -p "/todo --json --all"`. It needs the `todo` skill's `--json`
   output (a change to branchout-skills, see Migration).
2. For each item: upsert by id. Update `next`, `rank`, `deadline`, `waits_on` and the blocked
   flag. Never move stage or position backwards, and never touch an active item.
3. **New items** go to the icebox, except rank class 1 (deadline today, SLA breach), which
   goes straight to the backlog.
4. **Missing items** (in the store, not active, not in the sources' output): the sources drop
   done work, so mark the item `stale`. One that is still missing on the next groom goes to
   `notneeded` with the reason "dropped by sources", unless it is at `review` (then the PR
   state decides).
5. **Fill the buffer.** Target = `BRANCHOUT_TODO_SESSIONS × BRANCHOUT_TODO_READY_FACTOR`
   (5 × 3 = 15). While ready < target, promote the best icebox item: rank, then deadline,
   then age. Never demote to make room. Too much ready work is fine.

The groomer is a script with one Claude call, the `/todo` run. Ranking is the skill's job,
so the groomer only sorts by what the skill returned.

### Manager (`branchout-todo-run`)

Each poll:

1. **Reap.** For each active item, read the wrapper's status file. Apply the outcome to the
   store, then release the claim unless the outcome is `needs-you` (the session holds its
   slot while the user works in it).
2. **Check reviews.** For items at `review`, read the PR state with `gh`: merged → `complete`,
   closed unmerged → back to `detail` with a note.
3. **Groom** when ready < target or the interval has passed.
4. **Dispatch.** While active < pool: take the best ready item, claim it, dispatch it.
5. **Heal.** An active item whose session is gone with no outcome is `STALLED`: release it
   and notify. It goes back in the ready set, and the next session resumes it.

Reused from `review-branchout-prs.sh`: the credential check, notifications, the stall
timeout, the dry-run path, the shutdown that leaves sessions running, and the status-file
layout the dashboard reads.

### Wrapper (`branchout-todo-session`)

One per session, adapted from `review-branchout-wrapper.sh`:

- Starts an interactive `claude` (no `-p`) through `branchout claude`, with
  `--session-id <uuid>` recorded in the store so `open` can resume it, and sends
  `/todo-stage <id>`.
- Tails the session transcript for the outcome line the skill prints:
  `**Outcome**: advanced <stage> | blocked <on> | notneeded <reason> | needs-you <why>`.
- On `advanced`, `blocked` or `notneeded`: writes the status, ends claude, and the window or
  tab closes. On `needs-you` or no outcome: leaves claude in the foreground for the user, as
  the review wrapper does for ATTENTION.
- One session per item per stage. The stage documents carry the context to the next stage,
  so a fresh session starts clean. Resume (`--resume`) is only used within the same stage.

### `todo-stage` skill (in branchout-skills)

The prompt each session runs: `/todo-stage <id>`. It reads the item and its documents, does
the one transition its stage calls for (table above), writes the document, and prints the
outcome line. For `detail → review` it works in a worktree of each target repo, never in a
shared clone, and raises PRs following the repo's conventions. It never runs a second stage
in the same session.

It lives in branchout-skills, beside `todo`, so every agent can run it, and so the stage
rules are versioned with the skill rather than in the shell scripts.

### Terminal backends (`branchout-todo-terminal`)

One interface: `term_spawn <name> <command>`, `term_exists <name>`, `term_focus <name>`,
`term_list`. `<name>` is the todo id, which is also the window or tab title.

- **tmux** (from the review orchestrator): one tmux session `todo-<BRANCHOUT_NAME>` with a
  `dashboard` window, a `manager` window and a window per item. `exists` and `list` read
  `tmux list-windows`. `focus` uses `select-window`.
- **konsole**: tabs in the Konsole window the manager was started from, found through
  `KONSOLE_DBUS_SERVICE` and `KONSOLE_DBUS_WINDOW`. `spawn` calls `newSession` on the
  window, then `setTitle` and `runCommand` on the new session via `qdbus`. `exists` and
  `list` match session titles. The manager keeps a map from id to session number in the
  state directory and checks it against Konsole on every poll, since the user can close a
  tab at any time. Without those variables (the manager was not started in Konsole), the
  backend fails with a clear message instead of guessing a window.

`BRANCHOUT_TODO_TERMINAL=auto` picks konsole inside Konsole, otherwise tmux.

## Configuration

| Variable | Default | Where |
|---|---|---|
| `BRANCHOUT_MODULES` | must include `todo` | Branchoutfile ([spec 005](005-branchout-modules-design.md)) |
| `BRANCHOUT_CLAUDE_PLUGINS` | must include `branchout-skills@branchout-marketplace` | Branchoutfile ([spec 006](006-branchout-claude-plugins-design.md)) |
| `BRANCHOUT_TODO_SESSIONS` | `5` | Branchoutfile, branchoutrc overrides |
| `BRANCHOUT_TODO_READY_FACTOR` | `3` | Branchoutfile |
| `BRANCHOUT_TODO_TERMINAL` | `auto` (`tmux`, `konsole`) | branchoutrc |
| `BRANCHOUT_TODO_STORE` | `auto` (`beads`, `dir`) | branchoutrc |
| `BRANCHOUT_TODO_GATES` | `plan` | Branchoutfile, branchoutrc overrides |
| `BRANCHOUT_TODO_POLL` | `60` seconds | branchoutrc |
| `BRANCHOUT_TODO_GROOM_INTERVAL` | `1800` seconds | branchoutrc |
| `BRANCHOUT_TODO_STALL_TIMEOUT` | `600` seconds | branchoutrc |

## Error handling

- **No todo configuration** (neither layer): `groom` stops and points at the `todo` skill's
  "Writing configuration". `run` still dispatches whatever is already ready.
- **The `/todo` run fails or returns invalid JSON**: the groom is skipped and logged, and the
  store is left as it was. A failed groom never marks items stale.
- **Claim race** (two managers): `store_claim` is atomic, so the loser skips the item. `run`
  also refuses to start a second manager for the same projection.
- **Credentials**: checked before every dispatch, with the review orchestrator's check.
- **beads disappears** between runs: `auto` would fall back to `dir` with an empty backlog,
  so `auto` records the backend it chose and refuses to switch silently.

## Testing

bats, in the branchout style, with fake `claude`, `bd`, `tmux`, `qdbus` and `gh` scripts on a
restricted PATH (the review repo's pattern):

- the store contract, run against both backends;
- groom: upsert, icebox and backlog rules, stale then notneeded, buffer fill, no change to
  active items, a failed `/todo`;
- the manager: reap each outcome, cap at N, heal a stalled session, review → complete;
- terminal: the commands each backend sends, and `exists` after a tab is closed by hand;
- the wrapper: outcome-line parsing, and a transcript with no outcome.

## Migration and dependencies

1. **[Spec 005](005-branchout-modules-design.md), modules on the PATH**: `branchout todo`
   reaches `branchout-todo` because the projection lists it, `BRANCHOUT_MODULES="todo"`.
2. **[Spec 006](006-branchout-claude-plugins-design.md), Claude plugins per projection**:
   `todo` and `todo-stage` come from `branchout-skills`, declared in
   `BRANCHOUT_CLAUDE_PLUGINS`. `groom` and `run` call `branchoutClaudeRequire` first and stop
   with the install command if it's missing, rather than starting sessions that can't run
   the skill. Every Claude call takes `CLAUDE_CONFIG_DIR` from `branchout claude env`.
3. **branchout-skills**: add `--json` to `todo` (the merged items in the item-contract
   shape), and add the `todo-stage` skill.
4. **branchout-todo**: phases, each usable alone:
   1. `store` and `groom`, with the `dir` backend, plus `status`. A visible backlog, no
      sessions.
   2. `run` with tmux, the wrapper, and `todo-stage` for `idea → scope → plan`
      (documents only, nothing built).
   3. `detail → review` (worktrees and PRs) and review tracking.
   4. The beads backend.
   5. The Konsole backend.
5. **Packaging** (spec 004): install `branchout-todo*` anywhere on the PATH. With spec 005 it
   no longer has to sit beside the other modules.

## Future work

- **Reviews as a source.** PRs waiting on the user's review enter at `detail`, and their
  stage session runs `/review-branchout-pr`. The review orchestrator then becomes this
  manager plus one source, sharing the pool.
- **Worker identity.** Run stage sessions in the claude-workers container, like the
  review wrapper's `worker` mode.
- **Ideas from the user.** `branchout todo add "<idea>"` for work that no source sees, which
  needs an id rule for user-entered items in the workspace's todo config.
- **Remote pickup.** The review orchestrator's Remote Control window, so needs-you sessions
  can be answered from a phone.
