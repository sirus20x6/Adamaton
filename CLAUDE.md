# Agent instructions — Adamaton umbrella

> ## 🚫 BLOCKING — never commit to `main` directly.
>
> All agent work goes on a feature branch via `bin/adam claim <scope>/<task>`.
> The pre-commit hook **hard-rejects** commits to `main`/`master` from the
> canonical checkout. If you accidentally edited `main`, run `bin/adam rescue`
> to recover (it stashes your changes so you can pop them into a fresh claim).
>
> First 3 commands for any new agent:
> ```bash
> bin/adam doctor                       # verify env (gh, go, hooks, submodules)
> bin/adam sync-hooks                   # install hooks if doctor flagged them
> bin/adam claim <scope>/<task>         # creates worktree + feature branch; cd into it
> ```
>
> The ONLY supported way to land a commit on the umbrella's `main` is
> `bin/adam bump <sub-repo>` (advances submodule pins; sets `ADAM_BUMP=1`
> internally to skip the hook). Everything else needs a PR.

You are working in the Adamaton umbrella repo. The 7 sub-repos (core, frontend, knowledge, deepresearch, platform, delegator, evolve) are submodules pinned by SHA.

## Definition of done

A change is **not done** until it is **committed → PR'd → merged → bumped → deployed → verified running**.
"I wrote the code and it builds" is not done. "The PR is merged" is not done. "Merged + bumped" is not
done either — the change hasn't reached where it runs. **Do not leave work in a half-done state, and do
not report a half-finished change as complete.** Carry every change all the way to the live fleet.

- **Every leg is standing-authorized — do not ask for confirmation.** Committing, pushing, opening PRs,
  merging, `bin/adam bump`, **and deploying** — `bin/adam ship <host> <svc>` / `ship-self` /
  `deploy <host>` / fleet promote to pi5 / pi5-speaker / blackwell, including the disruptive multi-host
  rollouts — are all pre-approved for every change. Just carry the work through. The one hard gate that
  remains: **don't merge red** (build + test/lint must pass; reserve `--admin`/force for cases the user
  explicitly approves).
- After a sub-repo PR merges, **bump the umbrella pin** (`bin/adam bump <sub-repo>`) so `main` reflects
  the merged SHA — code merged in a sub-repo is invisible to everything that builds from the umbrella
  until the pin moves. Umbrella-level changes (docs, this file) land via their own umbrella PR; there is
  no pin to bump.
- **Deploy is a leg of done, not an afterthought — and it is autonomous.** Roll the change out to where
  it runs, then **verify the running artifact carries it**: the right image tag is live, the healthcheck
  is green, and the new symbol/route/string is actually present. "The ship was accepted" is *not*
  verification — the deploy-agent can return success while the OLD image keeps running; converge manually
  when it does (see [docs/PUSH_DEPLOY.md](docs/PUSH_DEPLOY.md) and [docs/DEPLOY.md](docs/DEPLOY.md)).
  Rebuilding a local artifact (e.g. `delegator-mcp`) from the merged SHA and cycling the stale process is
  part of this: the `go.work` build resolves each module from its local submodule checkout, so
  `git -C <sub> checkout <merged-sha>` (or `git submodule update`) **before** building, grep the binary
  for the new symbols, install it to the launch path, and restart the process (a replaced binary shows as
  `…(deleted)` in `/proc/<pid>/exe`). See [docs/CROSS_MODULE.md](docs/CROSS_MODULE.md).
- **Never mark anything "done" while it is merged-but-undeployed** — in your own reporting and in kanban:
  `kanban_complete_card` and the Done column mean *committed + PR'd + merged to main/master +
  deployed + verified*, not merely coded or merged. A merged, not-yet-deployed card stays in Review with
  the remaining deploy step named.
- **Do not move to the next Kanban card until the current card is on trunk.** Work in a feature-branch
  worktree, commit the intended changes, open a PR targeting `main`/`master`, merge that PR into
  `main`/`master` itself, and verify trunk contains the result. Do not merge into an intermediate or stale
  branch and call the card complete.
- If you are **genuinely hard-blocked** from finishing a leg (infra down, a secret only the user holds),
  say so **explicitly** and name the exact step that remains — never let it read as finished.

## The two worktree modes

**Single-component work** (most tasks): create a worktree of the sub-repo, not the umbrella.

```bash
bin/adam claim platform/my-task
# → creates platform/platform-worktrees/<you>-my-task with branch <you>/my-task
```

**Cross-component work** (touches multiple sub-repos): create a worktree of the umbrella.

```bash
bin/adam claim cross/my-task
# → creates worktrees/<you>-my-task with all submodules initialized
```

When code is merged and the umbrella pin/deploy steps are handled:

```bash
bin/adam release platform/my-task        # pushes branch, removes worktree, deletes lockfile
```

## Coordination rules

- **Always `bin/adam claim` before editing.** This writes `.locks/<scope>-<task>.json` so other agents see what you're working on.
- **Check `bin/adam status --conflicts` before starting** if you're touching shared paths (`core/llmclient/`, `core/octen/`, `platform/dashboard/apiserver/`).
- **Never push to main/master directly.** Push to your `<you>/<task>` branch and open a PR on the sub-repo.
- **Never bypass hooks** (`--no-verify`, `--no-gpg-sign`, force-push to main). These exist for the cross-agent contract.
- **Bump the umbrella pin after merging a sub-repo PR.** `bin/adam bump <sub-repo>` updates the umbrella's submodule SHA and commits.

## Hooks

`bin/adam sync-hooks` installs canonical `pre-commit`, `pre-push`, `commit-msg` into every submodule. The hooks:
- Reject `Co-Authored-By:` trailers (commit content stays attributable to one author).
- Reject `@`-mentions in commit message bodies.
- Refuse `--force` to main/master and `--no-verify`.
- Warn when pushing a branch claimed by a different agent.

## Per-component CLAUDE.md

Each sub-repo has its own `CLAUDE.md` with build/test commands, dev DSN, and component-specific gotchas. Read the one for the sub-repo you're working in before making changes.

## Memory

Memory dir at `~/.claude/projects/-thearray-git-Adamaton/memory/`. Pre-Adamaton memories were copied over from `~/.claude/projects/-thearray-git-evo/memory/` during the cutover. Reference relevant ones via `[[name]]` links in new memories.

## Pre-existing constraints (carried from evo)

- **gogents commit style**: `user.name=sirus20x6`, `user.email=sirus20x6@users.noreply.github.com`, **no `Co-Authored-By:` trailers** (hook-enforced).
- **Port 8080 is banned** — pick 9123, 7376, 7378, etc. instead.
- **Pi Caddy bind-mount inode trap**: `mv newfile oldfile` on the host requires `docker compose restart frontend`, not just `caddy reload`.

## Deploy

`bin/adam deploy <host>` is the canonical bring-up:

- `pi5` — main stack (postgres, temporal, knowledge backends, deepresearch, platform, frontend, caddy)
- `pi5-speaker` — replica (nano-research-worker, figure-renderer)
- `blackwell` — GPU node (vLLM, evo-worker, distill trainer)
- `workstation` — local dev (postgres + temporal-dev only)

See `docs/DEPLOY.md` for rollback and per-host troubleshooting.

## Developer docs

- [docs/LOCAL_DEV.md](docs/LOCAL_DEV.md) — full local bring-up: Postgres `:5433`, Temporal `:7233`, ztok build, go.work
- [docs/TESTING.md](docs/TESTING.md) — shared docker-test harness, `GOGENTS_SKIP_DOCKER_TESTS`, integration prereqs
- [docs/CROSS_MODULE.md](docs/CROSS_MODULE.md) — multi-module replace + go.work gotchas, worktree breakage, delegator-mcp build
- [docs/BIN_ADAM_REFERENCE.md](docs/BIN_ADAM_REFERENCE.md) — full reference for `bin/adam` subcommands
- [docs/DASHBOARD_DEV.md](docs/DASHBOARD_DEV.md) — running `platform/dashboard/apiserver` locally + Vite proxy
