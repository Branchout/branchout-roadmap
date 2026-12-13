# 006 — Claude plugins per projection (`BRANCHOUT_CLAUDE_PLUGINS`)

Status: draft. Depends on 001 (`branchout claude`).

## Problem

A projection's agents depend on skills: the branchout projection needs `branchout-skills`
(`branchout`, `todo`, `review-branchout-pr`), and `branchout-todo` (spec 007) can't run a
session without `todo` and `todo-stage`. Today nothing declares that, and nothing checks it.
`AGENTS.md` asks the agent to notice a missing skill and ask the user.

The options so far are both wrong:

- **Install globally** (`~/.claude`): the skill then loads in every session on the machine,
  including projections and work that have nothing to do with it. Users often don't want that.
- **Commit `.claude/settings.json` with `enabledPlugins`**: rejected in Branchout/branchout#98.
  `.claude` is personal configuration that most people ignore globally, and committing it
  forces Claude-specific config on everyone.

`branchout claude` already gives each projection its own Claude config folder, under the
user's branchout state, outside every repository. A plugin installed from a `branchout claude`
session lands there: per projection, not global, and no files in the repo to ignore. What's
missing is a declared list and a check.

## Goals

1. The `Branchoutfile` names the plugins the projection needs, and where they come from.
2. `branchout claude where` reports each one as installed, disabled or missing.
3. `branchout claude` warns at launch when one is missing, and doesn't refuse to start.
4. `branchout claude plugins install` installs the missing ones into the projection's config
   folder, on request.
5. A module can require plugins and stop early with the install command
   (`branchout-todo` does).
6. A user can load a working copy of a plugin for one projection, for developing it.

## Non-goals

- Installing anything without the user asking. A plugin runs code, so install stays an
  explicit command.
- Project or local install scope. Both write into the repository's `.claude`, which is what
  #98 rejected. Installs are always `--scope user`, where "user" is the projection's own
  config folder because `CLAUDE_CONFIG_DIR` points there.
- Other agents. The variables are named for Claude because only Claude acts on them. Codex
  and Gemini install skills differently (see `AGENTS.md`), and a shared form can come later.
- Pinning plugin versions.

## Design

### Configuration

In the `Branchoutfile`, shared by the team:

```
BRANCHOUT_CLAUDE_MARKETPLACES="branchout-marketplace=Branchout/branchout-marketplace"
BRANCHOUT_CLAUDE_PLUGINS="branchout-skills@branchout-marketplace"
```

- `BRANCHOUT_CLAUDE_MARKETPLACES`: space-separated `name=source`, with source in any form
  `claude plugin marketplace add` accepts (`owner/repo`, a git URL, a path). Marketplaces
  Claude already knows, like `claude-plugins-official`, don't need an entry.
- `BRANCHOUT_CLAUDE_PLUGINS`: space-separated `plugin@marketplace` ids.

In `branchoutrc`, per user and never shared:

```
BRANCHOUT_CONFIG_CLAUDE_PLUGIN_DIRS="skills/branchout-skills"
```

Paths relative to the projection, each passed to claude as `--plugin-dir`. It's for working on
a plugin: the clone may be on a feature branch, so it is never the default.

### Reading what's installed

`CLAUDE_CONFIG_DIR=<projection config> claude plugin list --json`, read with `jq`. That's
the CLI's output, not a file inside the config folder, so it doesn't depend on Claude's
internal layout. If the command fails or the JSON doesn't parse, every plugin is reported as
"unknown" and nothing is called missing.

### `branchout claude where`

Adds one line per declared plugin:

```
plugin branchout-skills@branchout-marketplace: installed 1.4.0
plugin superpowers@claude-plugins-official: missing, run branchout claude plugins install
plugin dir skills/branchout-skills: loaded, also installed
```

### Launch check

Before exec, `branchout claude` runs the same check and prints one warning line for any
missing plugin, the way it warns about an uncloned memory project. It still launches. The
check reads only `plugin list`, which is quick, and skips when nothing is declared.

### `branchout claude plugins`

| Command | Does |
|---|---|
| `plugins` / `plugins list` | the `where` plugin lines on their own |
| `plugins install` | for each missing plugin: add its marketplace if unknown, then `claude plugin install <id> --scope user`, all with `CLAUDE_CONFIG_DIR` set to the projection's config |
| `plugins update` | `claude plugin marketplace update` for the declared marketplaces, then update the declared plugins |

`install` shows the plugin list and asks for confirmation, unless `--yes`. A plugin whose
marketplace declares an install command makes Claude prompt again, and that prompt is passed
through untouched: branchout never answers it.

### Module requirements

A module that needs plugins calls a helper from `branchout-claude`:

```
branchoutClaudeRequire branchout-skills@branchout-marketplace
```

It fails with `branchout-skills@branchout-marketplace is not installed for <projection>,
run: branchout claude plugins install` when the plugin is missing (and isn't loaded from a
plugin dir). The module's required plugins must also be in `BRANCHOUT_CLAUDE_PLUGINS`, so
`plugins install` knows the marketplace.

## The config folder must be the same everywhere

Today two layouts are in use for the same projection:

| Tool | Config folder |
|---|---|
| `branchout claude` (spec 001) | `<state>/claude` |
| review orchestrator and wrapper, claude-workers | `<state>/claude/config` |

A plugin installed from one is invisible to the other, and so is the login. This spec makes
`branchout claude env` the single source of the folder. The review tooling and
`branchout-todo` take `CLAUDE_CONFIG_DIR` from `branchout claude env` instead of building
the path themselves. Which layout wins, and how existing logins move, is decided in the 001
spec before this ships.

## Open questions

- When the same plugin is both installed and loaded with `--plugin-dir`, which copy's skills
  does Claude use? Check before relying on plugin dirs for development; if both load,
  `where` should recommend disabling the installed one for that projection.

## Error handling

| Case | Behaviour |
|---|---|
| declared plugin's marketplace not declared and not known to Claude | `where` and `install` name the plugin and ask for a `BRANCHOUT_CLAUDE_MARKETPLACES` entry |
| `claude` not on the PATH | the existing `branchout claude` error |
| `plugin list --json` fails | plugins reported "unknown", no launch warning, `install` stops |
| install fails for one plugin | the others still install, and the command exits non-zero naming the failures |
| plugin dir doesn't exist | `where` reports it, and it is left off the launch flags |

## Testing

bats in `bats/branchout-claude.bats`, with a fake `claude` that records its arguments and
`CLAUDE_CONFIG_DIR` and serves canned `plugin list --json`:

- nothing declared: no output, no `plugin list` call;
- installed, disabled, missing, unknown (bad JSON) in `where`;
- launch warning for missing, none when installed;
- `install`: adds only unknown marketplaces, installs only missing plugins, always
  `--scope user`, always with the projection's `CLAUDE_CONFIG_DIR`, refuses without
  confirmation;
- `branchoutClaudeRequire` pass and fail;
- plugin dirs become `--plugin-dir` flags, and a missing one is dropped.

## Migration

1. Settle the config folder layout (see above) in the 001 spec.
2. Ship the check, `where`, `plugins` and `branchoutClaudeRequire` in branchout.
3. The branchout projection declares `branchout-skills`, and the "Required skills" section of
   its `AGENTS.md` points at `branchout claude plugins install` for Claude.

## Future work

- An agent-neutral list that Codex and Gemini installers can read too.
- Version pins per plugin.
- `plugins prune` to uninstall what the projection no longer declares.
