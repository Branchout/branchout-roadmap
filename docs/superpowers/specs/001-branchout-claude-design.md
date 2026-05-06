# 001 — `branchout-claude` design

A Branchout module that launches Claude Code inside a per-branchout sandboxed
container under a named identity. It is the foundation for `branchout-reviewer`
(spec 002) and any future cross-model siblings.

## Problem

Branchout users want to run Claude Code against the code in a Branchout
projection without:

- mixing the human's GitHub identity with a "bot" identity that signs commits
  and opens PRs,
- exposing the host's `~/.ssh`, `~/.gitconfig`, `~/.claude`, or docker socket
  to the agent session,
- copy-pasting bespoke setup steps every time they onboard a new branchout or
  a new machine,
- writing a separate ad-hoc launcher for each branchout's toolchain.

A working prototype exists as a loose collection of shell scripts and a
`Dockerfile` outside the Branchout source tree. It works for one user, but the
state model leaks host paths into the sandbox, the identity setup is implicit,
and the toolchain image is hard-coded. Sharing it with anyone else means
sharing the scripts and the conventions verbally.

This spec describes a first-class Branchout module — same shape as
`branchout-maven`, `branchout-yarn`, etc. — that captures those concerns in
shippable, testable code.

## Goals

1. **One command to launch a Claude session against the current project**
   under a named bot identity, in a sandbox.
2. **Identities are first-class and named**: multiple per branchout, each with
   independent committer config, GPG signing key, GitHub auth, and Claude
   session state.
3. **Sandbox isolation by default**: no host SSH, no host gitconfig, no host
   `~/.claude`, no docker socket. Identity material crosses into the sandbox
   only via per-file read-only bind mounts.
4. **Toolchain per branchout, by classifier**: the projection root declares
   which sandbox image each project type uses; classifier auto-detected from
   the current project.
5. **No vendor lock on the sandbox runtime**: the same Dockerfile and run flags
   work under docker or podman; the module picks whichever is installed.
6. **Onboarding works first-try**: a fresh user runs `branchout claude setup`
   then `branchout claude` and gets a working sandbox with no Branchoutfile
   edit.
7. **Branchout-style code**: bash 3.2+ compatible, one focused script per
   subcommand, bats tests, shellcheck-clean, ships in the existing `branchout`
   repo alongside the other modules.

## Non-goals (v1)

The following are explicitly deferred. They appear in the design as named hooks
or directory layout decisions so that future work doesn't require breaking
changes, but no v1 code implements them.

- Cross-model support (codex, gemini-cli). Future siblings will be separate
  Branchout modules. v1 names per-tool state directories so `claude-state/`
  doesn't preclude future `codex-state/` etc.
- Live GitHub App token refresh inside long-running sessions. v1 mints a fresh
  token at container start; sessions that exceed the token lifetime hit the
  token expiry as a runtime error.
- Concurrent runs of the same identity. Sharing the per-identity Claude state
  between two simultaneous containers will race. v1 documents this; future
  work introduces per-session state subdirectories.
- Keyring secret storage. Module ships a single `files`-backed secret backend.
  Configuration vocabulary leaves room for a `keyring` backend later.
- Network restriction (allowlists, proxy). Default `--network=host`; future
  Branchoutfile-controllable allowlists.
- `branchout claude list` (running sandboxes) and `branchout claude status`
  (health check) subcommands. Named in this spec but not implemented.
- `--no-sandbox` for the human's own identity. Design noted, implementation
  deferred unless trivial.
- A `branchout claude classifier add` subcommand. v1 expects classifier
  additions to be a manual Branchoutfile edit and commit.

## Architecture

`branchout-claude` is a set of bash scripts on `BRANCHOUT_PATH`, dispatched by
the existing top-level `branchout` script in the same way `branchout maven`
dispatches to `branchout-maven`. The module composes three independent axes at
run time.

### Three axes

1. **Identity** — *who* the session runs as. Named, multiple-per-branchout,
   isolated state. Stored at `~/branchout/$NAME/claude/identities/<name>/`.
   Holds the committer config, GPG signing key, GitHub auth, and per-identity
   Claude session directory.
2. **Classifier** — *what toolchain* the session has. Auto-detected from the
   project (pom.xml → maven, package.json → yarn/npm, build.gradle* → gradle,
   go.mod → go, etc.). Each classifier resolves to an image source, either a
   local Dockerfile or a published registry reference. Built or pulled image
   tags are pinned per-classifier in branchout state.
3. **Backend** — *how the container runs*. Docker or podman, picked
   automatically based on what's installed (podman preferred when both are
   present). Same Dockerfile and run-flag set works under either backend.

A bare `branchout claude` invocation resolves a default identity, auto-detects
classifier from the current working directory, resolves an image, picks a
backend, builds the run argv, and exec's `claude --dangerously-skip-permissions`
inside the container. Closing Claude exits the container; the project directory
on the host reflects whatever the bot did.

### Invariants

- Host `~/.ssh`, `~/.gitconfig`, `~/.claude`, and docker socket are **never**
  mounted into a sandbox by default.
- The bot's git/gh/gpg config is generated at container entrypoint from the
  identity files; no host identity leaks in.
- Secrets pass into the container as RO bind mounts of single files, not whole
  directories.
- The branchout state directory `~/branchout/$NAME/` is mounted RO; the
  writable subdirectories `cache/` and `claude/identities/<active>/claude-state/`
  are overlaid RW on top.
- Two concurrent runs of the same identity get two separate containers. Per-
  identity Claude state is the only writable shared mount and has a documented
  race condition (see Non-goals).

### File layout in the `branchout` repo

```
branchout/
  branchout-claude              # dispatcher (~30 lines, mirrors top-level branchout)
  branchout-claude-run          # default subcommand
  branchout-claude-setup        # identity setup (interactive or flag-driven)
  branchout-claude-build        # build sandbox image for a classifier
  branchout-claude-show         # print resolved config (identities, classifiers, backend)
  branchout-claude-shell        # bash shell in sandbox (no claude exec)
  branchout-claude-environment  # sourceable helper functions
  Dockerfiles/
    Dockerfile.base             # shipped fallback toolchain
  examples/
    Dockerfile.maven.example    # copy-paste starting points; not authoritative defaults
    Dockerfile.yarn.example
    Dockerfile.gradle.example
  bats/
    branchout-claude.bats
    branchout-claude-run.bats
    branchout-claude-setup.bats
    branchout-claude-build.bats
    branchout-claude-show.bats
    branchout-claude-shell.bats
    branchout-claude-environment.bats
    bin/                        # mock binaries: docker, podman, gh, gpg, ncat, claude
```

## Components

### `branchout-claude` (dispatcher)

Mirrors the top-level `branchout` dispatcher. Routes `branchout claude <sub>`
to `branchout-claude-<sub>`. Bare `branchout claude` (no subcommand) defaults
to `run`. Sources `branchout-environment` for branchout state and
`branchout-claude-environment` for module-specific helpers. ~30 lines.

### `branchout-claude-environment` (sourceable helper)

Pure functions, no subcommand. Sourced by every other script. Provides:

- `bcc_detect_backend` — picks `podman` if present and rootless-capable, else
  `docker`, else fails. Honours `BRANCHOUT_CLAUDE_BACKEND=docker|podman`
  override from `branchoutrc`.
- `bcc_detect_classifier <project_dir>` — walks the project for signals
  (`pom.xml`, `package.json` + lockfile, `build.gradle*`, `go.mod`, ...). Falls
  back to `BRANCHOUT_CLAUDE_DEFAULT_CLASSIFIER` from Branchoutfile, then to
  `base`.
- `bcc_resolve_image <classifier>` — runs the image-source cascade (see
  Configuration) and reads the pinned tag from
  `~/branchout/$NAME/claude/images.<classifier>` if the source is a Dockerfile.
- `bcc_resolve_identity [name]` — looks up
  `~/branchout/$NAME/claude/identities/<name>/`, defaulting to
  `BRANCHOUT_CLAUDE_DEFAULT_IDENTITY` from `branchoutrc`. Validates required
  files; fails with a `branchout claude setup` instruction if not.
- `bcc_compose_run_args <identity> <classifier> <image>` — emits the
  docker/podman `run` argv: mount list, env, user, capabilities, network,
  entrypoint. Single function so `run` and `shell` build the same container
  with different entrypoints.
- `bcc_secret_get <identity> <key>` — reads a secret. v1 reads files; v2 hook
  for keyring.
- `bcc_emit_entrypoint_script` — emits the small init script that runs inside
  the container before claude starts: GPG key import, gitconfig synthesis,
  optional sidecar daemon connection, fresh App-token mint.

### `branchout-claude-run`

The default. Parses `--as <identity>`, `--classifier <name>`, `--no-sandbox`
(future). Resolution order: identity → classifier → image → backend → run
argv. Auto-builds the image if the source is a Dockerfile and no built tag
exists yet (see Data flow trace 1). Passes through any extra arguments to
claude. Exits with claude's exit code.

### `branchout-claude-shell`

Same resolution path as `run`, but entrypoint is `bash -l`. For debugging the
sandbox or doing build/test work without claude in the loop.

### `branchout-claude-setup`

Two paths converging on the same on-disk identity directory.

**Guided path** (`branchout claude setup [<name>]` with no auth flags). Runs
`claude` **directly on the host, unsandboxed, with the user's permissions**,
invoking the `setup-claude-identity` skill that ships in module 003. Setup is
unsandboxed because it intentionally needs powers a sandbox would deny:
generating a GPG keypair into the user's keyring, running `gh auth login`
that opens the host's browser, listening on a localhost port for the GitHub
App Manifest callback, and writing host paths under `~/branchout/$NAME/`.
The skill walks the user through committer details, runs the chosen auth
subflow, and writes the identity directory. There is no sandbox, no
bootstrap identity — just `claude` running with the user's normal
filesystem and network access for the duration of setup.

**Direct path** (`branchout claude setup <name>` with auth flags). Fully
non-interactive, no Claude. Reads referenced files from disk by path. Writes
the identity directory atomically (write `<name>.tmp/`, validate, rename to
`<name>/`). Suitable for scripted provisioning on teammate machines or CI.

Either path ends with: validate files, set
`BRANCHOUT_CLAUDE_DEFAULT_IDENTITY` in `branchoutrc` if unset and this is the
first identity, print summary including next steps (build the image, run
`branchout claude --as <name>` once interactively to do the per-identity
Claude OAuth login *inside* the sandbox, since that login is what the
sandboxed bot will then use).

### `branchout-claude-build`

Builds the image for one or more classifiers.

`branchout claude build` (no args) iterates every classifier referenced in
Branchoutfile that resolves to a local Dockerfile path; skips registry-ref
images. `branchout claude build maven` builds just one. Validates the Dockerfile
exists, generates a new tag
`branchout-claude-<branchout>-<classifier>:$(date +%Y%m%d-%H%M%S)`, runs
`<backend> build` with the build context being `.branchout/` or the install
share directory (so Dockerfiles can `COPY` shared assets), and atomically
updates `~/branchout/$NAME/claude/images.<classifier>` (write tmp + rename) so
concurrent runs see a consistent view.

If `branchout claude build` is invoked with no built classifiers and no
classifier argument, it auto-builds the `base` classifier from the shipped
Dockerfile so a brand-new branchout has at least one working sandbox.

### `branchout-claude-show`

Pure read. Prints a table:

```
IDENTITIES (default: bot)
  bot       michael@example.com (App 12345 / installation 99)
  reviewer  reviewer@example.com (PAT, fine-grained)

CLASSIFIERS
  base    <share-dir>/Dockerfiles/Dockerfile.base       → branchout-claude-foo-base:20260506-101122
  maven   .branchout/Dockerfile.maven                   → branchout-claude-foo-maven:20260506-101145
  yarn    ghcr.io/example/yarn:1.4.0                    → (registry)

BACKEND: podman 4.9.3 (preferred), docker 24.0.7 (also installed)
```

No side effects.

## Configuration

Two scopes, deliberately split.

### Project-global (`Branchoutfile`, committed, shared across the team)

Anything that's a project-wide policy — every team member running this
branchout uses the same value.

| Variable | Purpose |
| --- | --- |
| `BRANCHOUT_CLAUDE_DEFAULT_CLASSIFIER` | Project-wide fallback when classifier autodetect fails. Defaults to `base` if unset. |
| `BRANCHOUT_CLAUDE_IMAGE_<CLASSIFIER>` | Image source for classifier `<CLASSIFIER>`. Either a registry ref (`ghcr.io/...:tag`) or a path (`.branchout/Dockerfile.<classifier>`). |
| `BRANCHOUT_CLAUDE_DOCKER` | Whether the sandbox needs docker available. `sidecar` (default), `none`, or `host`. |
| `BRANCHOUT_CLAUDE_DOCKER_<CLASSIFIER>` | Per-classifier override for the above. |

### Per-user (`~/branchout/$NAME/branchoutrc`, gitignored, machine-local)

Anything that depends on what's installed on this machine or which bot account
this human personally has.

| Variable | Purpose |
| --- | --- |
| `BRANCHOUT_CLAUDE_DEFAULT_IDENTITY` | This user's default identity for this branchout. |
| `BRANCHOUT_CLAUDE_BACKEND` | `docker` or `podman` override. Auto-detected if unset. |
| `BRANCHOUT_CLAUDE_SECRETS` | `files` (v1 only) or `keyring` (v2 hook). Defaults to `files`. |

`branchout claude setup` writes `BRANCHOUT_CLAUDE_DEFAULT_IDENTITY` to
`branchoutrc`, never to Branchoutfile. Setup never modifies Branchoutfile —
adding a new classifier mapping is an explicit team-level edit.

### Image source resolution cascade

For a given classifier, the first match wins:

1. `BRANCHOUT_CLAUDE_IMAGE_<CLASSIFIER>` in Branchoutfile.
2. `$PROJECTION_DIRECTORY/.branchout/Dockerfile.<classifier>` — branchout-local
   override file.
3. `$BRANCHOUT_CLAUDE_SHARE_DIR/Dockerfiles/Dockerfile.<classifier>` — shipped
   fallback. v1 only ships `Dockerfile.base`.
4. **Fall back to `base` with a warning**, e.g.:
   ```
   warning: classifier 'maven' detected but no image defined; using 'base'
   (no maven toolchain). Define BRANCHOUT_CLAUDE_IMAGE_MAVEN in Branchoutfile
   or write .branchout/Dockerfile.maven for a maven-capable sandbox.
   ```

This means *every* branchout has a working `branchout claude` after `setup` —
even a maven branchout that hasn't defined a classifier image yet — at the
cost of running without the toolchain. Branchouts that want full bot capability
opt into a custom Dockerfile.

### Default classifier resolution

Project-level autodetect runs first; if it returns nothing,
`BRANCHOUT_CLAUDE_DEFAULT_CLASSIFIER` from Branchoutfile is used; if that's
also unset, the absolute fallback is `base` (which always exists, because
`Dockerfile.base` ships with the module).

## Identity model

Identities live at `~/branchout/$NAME/claude/identities/<name>/` and carry
everything the bot needs to act as a separate GitHub user:

```
~/branchout/$NAME/claude/identities/<name>/
  committer.sh                  # GIT_COMMITTER_NAME, GIT_COMMITTER_EMAIL
  author.sh                     # GIT_AUTHOR_NAME, GIT_AUTHOR_EMAIL (often same as committer for bots)
  github-app.sh                 # APP_ID, INSTALLATION_ID — only when --auth=app[-template]
  github-app.pem                # private key — only when --auth=app[-template], chmod 600
  github-token.txt              # PAT — only when --auth=pat or as cached App installation token
  gpg/
    worker-signing-key.fingerprint
    worker-signing-key.asc      # private key, chmod 600
    worker-signing-key.pub.asc  # public key
  claude-state/                 # mounted to $HOME/.claude inside the container
  claude-state.json             # mounted to $HOME/.claude.json inside the container
```

A user can have any number of identities per branchout. The reviewer in spec
002 expects to be configured with a specific identity name.

## Sandbox composition

### Mounts

For `branchout claude run --as <name>`:

| Host path | Container path | Mode | Notes |
| --- | --- | --- | --- |
| project directory (CWD) | same path | rw | the work area |
| `~/branchout/$NAME/` (excluding `cache/` and other identity dirs) | same path | ro | branchoutrc, image-tag state, this identity's RO files |
| `~/branchout/$NAME/claude/identities/<name>/{committer.sh,author.sh,github-app.*,github-token.txt}` | same paths | ro | one bind per file, not the directory |
| `~/branchout/$NAME/claude/identities/<name>/gpg/` | same path | ro | private key imported once at entrypoint, not persisted in image |
| `~/branchout/$NAME/claude/identities/<name>/claude-state/` | `$HOME/.claude/` | rw | per-identity Claude session |
| `~/branchout/$NAME/claude/identities/<name>/claude-state.json` | `$HOME/.claude.json` | rw | per-identity Claude config |
| `~/branchout/$NAME/cache/` | same path | rw | shared build caches across identities |
| (sidecar daemon) | varies | varies | when docker enabled — see below |

The image bakes everything else: claude binary, git, gh, bash, jq, curl, gpg,
openssh-client, plus toolchain per classifier. **No host binaries are mounted
in.**

### Capabilities and network

- `--cap-drop=NET_RAW --cap-drop=SYS_ADMIN` and any other obviously dangerous
  capability dropped. Otherwise default container caps.
- `--network=host` in v1. Allowlists are future work.
- `--rm` so failed starts leave no stale containers.
- Container hostname pinned to a recognisable string (e.g. `branchout-claude`)
  so claude's session logs are obvious.

### Claude permission mode inside the container

- For bot identities, claude runs with `--dangerously-skip-permissions`. The
  sandbox itself is the gate; the PR review is the next gate.
- For "me"-style identities (the human running their own work in a sandbox),
  the spec leaves the permission mode configurable per identity (file
  `permissions.sh` in the identity directory exporting `CLAUDE_FLAGS=...`).
  Default for non-bot identities: prompts on. v1 may default to bot behaviour
  for everything; this is a small toggle to add later.

### Docker inside the sandbox

`BRANCHOUT_CLAUDE_DOCKER` (project) and `BRANCHOUT_CLAUDE_DOCKER_<CLASSIFIER>`
(project, per-classifier) control whether docker is available inside the
sandbox. Three values:

- `sidecar` (default). When the host backend is podman, the image includes
  `podman` itself and the bot can run rootless `podman` inside the container —
  no daemon, no privileged flag, no socket mount. When the host backend is
  docker, a `docker:dind` sidecar container is started alongside the sandbox
  and exposed via TCP on a private localhost port; sandbox gets
  `DOCKER_HOST=tcp://localhost:2375` (or a Unix socket on a shared volume).
  Sidecar dies with the session.
- `none`. No docker available. Fastest startup, smallest image. Right when the
  branchout never builds containers from inside the bot session.
- `host`. Mount the host docker socket. **Documented escape hatch with a
  warning.** Defeats sandbox isolation; for branchouts that knowingly need it.

## Setup auth methods

`branchout claude setup` supports four auth methods, in order of expected
friction.

| Method | `--auth=` | What setup automates | What user does |
| --- | --- | --- | --- |
| `gh` OAuth as bot | `gh` | runs `gh auth login` for the bot identity | does the browser dance once as the bot user |
| App from manifest | `app-template` | runs a localhost callback listener via ncat; receives the App credentials from the GitHub manifest flow; saves App ID, installation ID, PEM | clicks "Create GitHub App" in their browser at the manifest URL Branchout opened, then "Install" on the new App |
| Classic / fine-grained PAT | `pat` | opens prefilled PAT page in the browser; validates the resulting token via `gh api user` | clicks "Generate token", pastes the token (interactive) or supplies `--token-file` |
| Bring-your-own GitHub App | `app` | nothing — power-user setup | provides App ID, installation ID, PEM file as flags |

### App Manifest flow mechanics

The recommended path for users who want App-style auth without the power-user
setup. Each user ends up with their *own* GitHub App, in *their own* org, with
*their own* identity on bot commits — no Branchout-org-hosted infrastructure.

1. Setup picks a free localhost port and writes a small responder script to a
   temporary location.
2. Setup launches `ncat -lk -p <port> --exec <responder> --send-only` in the
   background. The responder is a stdin-reading HTTP responder following the
   well-known `read REQUEST_LINE; case "$REQUEST_PATH" in ... esac` pattern
   for shell-only HTTP services.
3. Setup opens the user's browser at
   `https://github.com/organizations/<org>/settings/apps/new?manifest=...`
   with a manifest pre-filled (name, scopes
   `contents:write,pull_requests:write,metadata:read`, callback URL
   `http://localhost:<port>/callback`, no webhook subscriptions).
4. The user picks the org and clicks "Create GitHub App". GitHub redirects to
   the localhost callback with a temporary `code` query parameter.
5. The responder script captures the code, exchanges it via
   `gh api -X POST /app-manifests/<code>/conversions`, parses out the App ID,
   PEM, and webhook secret, writes them into the identity directory, and
   prints a final HTML page telling the user to install the new App on the
   repos they want it to access.
6. Setup waits for the responder to signal success (a sentinel file or the
   ncat process exiting) and tears down the listener.
7. The PEM is returned exactly once at App creation. If the user loses the
   identity directory, they regenerate the App. The spec calls this out
   explicitly in setup output.

### Validation

Every auth method runs `gh api user` against the resulting credentials and
verifies the returned login matches what the user configured (or, for PATs,
prints the login and asks the user to confirm). Wrong-account mistakes are
caught at setup time, not on first commit.

## Data flow

Three end-to-end traces.

### Trace 1 — `branchout claude` (default run)

```
$ cd ~/projects/foo/api/api-orders   # inside a branchout 'foo'
$ branchout claude
```

1. Top-level `branchout` dispatcher sees module `claude`, exec's
   `branchout-claude`.
2. `branchout-claude` sees no subcommand, defaults to `run`. Sources
   `branchout-environment` (loads `BRANCHOUT_NAME=foo`, `PROJECTION_DIRECTORY`,
   etc.) and `branchout-claude-environment`.
3. `bcc_resolve_identity` (no `--as`) → reads `BRANCHOUT_CLAUDE_DEFAULT_IDENTITY`
   from `branchoutrc` → checks `~/branchout/foo/claude/identities/<name>/`
   exists → loads paths to committer files, gpg/, github-* files, claude-state.
4. `bcc_detect_classifier $PWD` → finds `pom.xml` → returns `maven`.
5. `bcc_resolve_image maven` → runs cascade → finds
   `BRANCHOUT_CLAUDE_IMAGE_MAVEN=".branchout/Dockerfile.maven"` → it's a path
   → reads `~/branchout/foo/claude/images.maven` → file missing → triggers
   auto-build:
   ```
   no image built yet for classifier 'maven', building from .branchout/Dockerfile.maven...
   [build output]
   built branchout-claude-foo-maven:20260506-143022
   ```
6. `bcc_detect_backend` → podman present → returns `podman`.
7. `bcc_compose_run_args` builds the run argv (mounts, env, caps, network,
   entrypoint script).
8. Container starts. Entrypoint script: imports GPG key into ephemeral
   container gpg-agent; synthesises `~/.gitconfig` from committer/author env
   plus the GPG fingerprint; mints a fresh App installation token (if
   `--auth=app*`) and writes it to a known path; starts/connects sidecar
   docker if configured; then `exec claude --dangerously-skip-permissions`.
9. Claude session runs interactively. Bot makes signed commits, pushes
   branches via `gh` + token, opens PR.
10. User exits Claude → entrypoint returns → container exits → host sees the
    container removed.

### Trace 2 — `branchout claude setup` (first-time guided)

```
$ branchout claude setup
```

1. Dispatcher → `branchout-claude-setup`. No `<name>` and no auth flags →
   guided path.
2. Setup execs `claude` **on the host, unsandboxed**, invoking the
   `/setup-claude-identity` skill (ships in module 003). The session has the
   user's normal filesystem and network access — needed for keypair
   generation, `gh auth login` browser flow, App Manifest localhost
   callback, and writing host paths.
3. The skill walks the user: asks for the new identity's name, committer
   name/email, then asks which auth method. For each method it runs the
   matching subflow on the host:
   - `--auth=gh` → invokes `gh auth login` for the bot account.
   - `--auth=app-template` → starts the ncat localhost callback listener,
     opens the GitHub manifest URL in the user's browser, captures the
     resulting App credentials.
   - `--auth=pat` → opens the prefilled PAT page in the user's browser,
     reads the user-provided token from a file.
   - `--auth=app` → reads App ID / installation ID / PEM path from the
     user.
4. The skill generates the GPG keypair (via `gpg --quick-gen-key`) on the
   host, into the user's keyring, then exports it into the identity
   directory. If `--reuse-key-from <other>` is supplied, copies the key
   from there instead.
5. The skill writes the identity directory atomically (`<name>.tmp/` →
   rename to `<name>/`). If this is the first identity, it writes
   `BRANCHOUT_CLAUDE_DEFAULT_IDENTITY=<name>` to
   `~/branchout/$NAME/branchoutrc`.
6. The skill prints summary and next steps: build images if needed, then
   run `branchout claude --as <name>` once interactively to complete the
   per-identity Claude OAuth login *inside* the sandbox. (That login is
   what the sandboxed bot uses going forward.)
7. The host Claude session ends.

The non-interactive variant skips steps 2–6: `branchout claude setup bot
--auth=app --app-id=N --installation-id=M --pem-file=...` runs as plain bash
(no Claude) and populates the identity directory directly from flags + file
paths.

### Trace 3 — `branchout claude build maven`

1. Dispatcher → `branchout-claude-build maven`.
2. Reads `BRANCHOUT_CLAUDE_IMAGE_MAVEN` from Branchoutfile. If registry ref →
   error "image is registry-managed; nothing to build". If path → continue.
3. Validates `$PROJECTION_DIRECTORY/.branchout/Dockerfile.maven` exists.
4. Generates new tag
   `branchout-claude-foo-maven:$(date +%Y%m%d-%H%M%S)`.
5. Detects backend, runs `<backend> build -t <tag> -f .branchout/Dockerfile.maven .branchout/`.
6. On success, atomically writes the new tag to
   `~/branchout/foo/claude/images.maven` (tmp + rename). Prints the new tag.
7. Bare `branchout claude build` loops over all classifiers in Branchoutfile
   that map to local paths, plus the shipped `base` classifier if no
   classifiers built yet.

## Error handling

Three categories. Pre-flight failures fail fast with a message that names the
exact next command.

### Pre-flight

| Condition | Message shape |
| --- | --- |
| No Branchoutfile in CWD ancestry | `not in a branchout — run from inside a branchout projection or run 'branchout init'` |
| Default identity not set, no `--as` given | `no default identity set — run 'branchout claude setup' or 'branchout claude run --as <name>'` |
| Identity directory missing | `identity '<name>' not found — run 'branchout claude setup <name>'` |
| Identity directory incomplete | `identity '<name>' is incomplete: missing <file> — run 'branchout claude setup <name>' to repair` |
| Registry-ref image not present locally and auto-pull disabled | `image '<ref>' not pulled — run '<backend> pull <ref>'` |
| Neither docker nor podman installed | `no container backend found — install docker or podman, then run 'branchout claude --help'` |

The autodetect-failed and image-not-built cases are *not* errors — they fall
through to the `base` fallback and the auto-build, respectively.

### Container start

`--rm` ensures failed starts leave no stale containers. Common modes:

- Daemon unreachable (docker only) — wrap docker's error with
  `docker daemon not running — start it and retry`.
- Image pull failure (registry-ref) — propagate the backend's error verbatim;
  identity and branchout state are unchanged so retry is safe.
- Sidecar daemon failure (when `BRANCHOUT_CLAUDE_DOCKER=sidecar`) — main
  container exits with a specific code; message:
  `docker sidecar failed to start — debug with 'branchout claude shell', or set BRANCHOUT_CLAUDE_DOCKER=none`.
- GPG key import failure inside container entrypoint — entrypoint exits
  non-zero before claude starts; container is removed; user sees the gpg
  error.

### Runtime

Once claude is exec'd inside the sandbox, failures inside the bot session
(GitHub token expired, build broken, network unreachable) are the bot's to
surface. The launcher exits with whatever claude exited with. Two specific
gaps are documented:

- **GitHub App token rotation.** App tokens are 1 hour; v1 mints fresh at
  container start and does not refresh. Long sessions hit the limit. v2 work.
- **Claude OAuth not done.** First-ever run for an identity needs a browser
  flow; setup explicitly instructs the user to run interactively once before
  any headless reviewer use. Headless attempts fail with claude's own login
  prompt visible in logs — not silently.

### Concurrency

Two `branchout claude run` invocations for the same identity get two
containers. Both bind-mount the same `claude-state/` rw. **Known race** —
documented as v1 limitation, v2 work introduces per-session subdirectories.

### Setup atomicity

Setup writes intermediate files to `identities/<name>.tmp/` and renames to
`identities/<name>/` only after all required files are present. Interrupted
setup leaves the `.tmp` directory; the next setup detects it and offers to
resume or discard. Existing identity directories are never modified in place;
re-run is destructive only after explicit `--force`.

## Testing strategy

bats throughout, matching the existing `branchout` repo convention. Mocks in
`bats/bin/` for `docker`, `podman`, `gh`, `gpg`, `ncat`, `claude` — same
pattern as `bats/bin/mvn` and `bats/bin/yarn` already in the repo.

### Unit tests (fast)

- `bcc_detect_classifier` against curated fixture trees in `target/`.
- `bcc_resolve_image` cascade against fake Branchoutfiles and shipped Dockerfile
  layouts.
- `bcc_resolve_identity` against fake identity directories — happy path,
  missing files, missing default.
- `bcc_compose_run_args` — call directly and assert the emitted argv structure
  by string-matching expected flags.
- Backend detection — mock presence of docker/podman binaries and assert
  selection.

### Setup non-interactive path

`branchout claude setup bot --auth=pat --token-file=...` with mocked `gpg` and
`gh` writes the expected files. Validates atomicity (kill mid-setup, assert
`.tmp` directory exists, re-run completes without orphan files).

### Setup callback parsing

Pre-canned ncat-style stdin (a captured GitHub redirect line) → assert correct
extraction of the `code` parameter and correct API call shape.

### Show

Snapshot tests of `branchout claude show` output formatting against curated
fixtures.

### Integration smoke test (slow lane)

A *single* test that exercises a real podman invocation against a tiny
throwaway image (built on the fly in the test, no claude inside) and asserts
the container saw the expected mounts, env vars, and capability set. Marked
`@integration`, skipped in `make ci` by default, runnable via `make integration`.

### Static checks

Every `branchout-claude*` script is shellcheck-clean (existing branchout
convention). Bash 3.2+ compatibility verified by running the test suite under
the macOS-shipped bash where possible.

## Migration from prototype scripts

A small set of early users have ad-hoc state from prototype scripts (a
free-standing `claude-workers` launcher, free-standing `review-branchout-*.sh`
orchestrator) that pre-date this module. Their on-disk layout is
`~/branchout/$NAME/claude/` containing `committer.sh`, `gpg/`,
`github-app.{sh,pem}` or `github-token.txt`, plus cache dirs at
`~/branchout/$NAME/{maven,npm,yarn}` directly.

`branchout claude setup --migrate <name>` (also auto-offered on first run when
the legacy layout is detected and no `identities/` directory exists yet) moves
the existing files into `identities/<name>/`, moves cache directories under
`cache/`, and validates the result before deleting nothing. Strictly opt-in.
The spec includes the file-by-file mapping table in implementation:

| From | To |
| --- | --- |
| `~/branchout/$NAME/claude/committer.sh` | `~/branchout/$NAME/claude/identities/<name>/committer.sh` |
| `~/branchout/$NAME/claude/gpg/*` | `~/branchout/$NAME/claude/identities/<name>/gpg/*` |
| `~/branchout/$NAME/claude/github-app.sh` | `~/branchout/$NAME/claude/identities/<name>/github-app.sh` |
| `~/branchout/$NAME/claude/github-app.pem` | `~/branchout/$NAME/claude/identities/<name>/github-app.pem` |
| `~/branchout/$NAME/claude/github-token.txt` | `~/branchout/$NAME/claude/identities/<name>/github-token.txt` |
| `~/branchout/$NAME/maven` | `~/branchout/$NAME/cache/maven` |
| `~/branchout/$NAME/npm` | `~/branchout/$NAME/cache/npm` |
| `~/branchout/$NAME/yarn` | `~/branchout/$NAME/cache/yarn` |

The legacy layout had no per-identity Claude session directory; setup creates
an empty `claude-state/` and prints the "run interactively once to login"
note.

Once the prototype scripts are retired upstream, this migration can be removed
in a future release.

## Future work

- Cross-model siblings: `branchout-codex`, `branchout-gemini`. When the second
  arrives, factor shared sandbox primitives out of `branchout-claude-*` into a
  sourceable library; both modules source it.
- Live App token refresh inside long-running sessions.
- Concurrent runs of the same identity via per-session state subdirectories.
- Keyring secret backend (`BRANCHOUT_CLAUDE_SECRETS=keyring`). Either
  shells out to OS-native keyring CLIs (`secret-tool`, `security`) through a
  small abstraction, or exposes `branchout-keyring` via a CLI surface.
- `branchout claude list` — list running sandboxes for this branchout (like
  `<backend> ps --filter "label=branchout=foo"`).
- `branchout claude status` — health check (backend, default identity, default
  classifier image).
- `branchout claude classifier add <name> --image <ref>` — convenience for
  appending a classifier mapping to Branchoutfile.
- Network restriction via Branchoutfile-controlled allowlists.
- `--no-sandbox` for human-owned identities that occasionally want an
  unrestricted shell.

## Setup runs unsandboxed

The guided setup path runs `claude` directly on the host with the user's
permissions, not in a container. This is intentional. Setup needs powers
that a sandbox would deny:

- generating a GPG keypair into the user's keyring,
- running `gh auth login`, which opens the host's browser,
- listening on a localhost port for the GitHub App Manifest callback,
- writing host paths under `~/branchout/$NAME/`.

Once setup completes and a real identity exists, every other `branchout
claude` invocation runs sandboxed under that identity. The unsandboxed
window is exactly the duration of the setup session whose only job is to
produce the identity files — a session the user is driving anyway. This
gets us out of the chicken-and-egg "the sandbox needs an identity to run
in, but setup is the thing creating that identity" without inventing a
reserved-name "bootstrap identity" concept.

The non-interactive direct path (`branchout claude setup <name> --auth=...`)
is plain bash with no Claude involved at all, and likewise unsandboxed —
it's just running on the host filesystem.

## GPG key sharing across identities

The prototype offered to reuse a single GPG signing key across multiple
branchouts and committers. v1 keeps this as an explicit ergonomic shortcut.

`branchout claude setup <name> --reuse-key-from <other-identity>` copies the
key files from the source identity directory into the new identity directory:

```
identities/<other>/gpg/worker-signing-key.fingerprint  →  identities/<name>/gpg/...
identities/<other>/gpg/worker-signing-key.asc          →  identities/<name>/gpg/...
identities/<other>/gpg/worker-signing-key.pub.asc      →  identities/<name>/gpg/...
```

The `<other-identity>` reference can be:

- A bare name (`--reuse-key-from bot`) — looks up the identity in the current
  branchout.
- A qualified path (`--reuse-key-from foo/bot`) — looks up identity `bot` in
  branchout `foo`. The full path resolved is
  `~/branchout/foo/claude/identities/bot/gpg/`.

The committer name and email written to the new identity's `committer.sh` and
`author.sh` are still per-identity — only the cryptographic material is
shared. The new identity needs its own GitHub auth.

When a key is reused, setup prints a reminder that the GPG public key may
already be uploaded to the relevant GitHub account; if it is, no further
action needed. If the new identity uses a different committer email, the
existing public key needs that email added as a UID:

```
gpg --quick-add-uid <fingerprint> '<new-author-name> <new-author-email>'
gpg --armor --export <fingerprint> > identities/<name>/gpg/worker-signing-key.pub.asc
```

Setup runs these commands automatically when `--reuse-key-from` is passed and
the new identity's email differs from the source identity's primary UID.

The guided (skill-driven) setup path offers `--reuse-key-from` as one of the
options when an existing identity is detected.
