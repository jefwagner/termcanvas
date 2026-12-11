# Container check after the re-render for `agentkit up`

Run on 2026-12-11 from inside the new container, started on the host with
`agentkit up` and entered with `agentkit shell -- claude`, on branch
`agent/rerender-wave` at `caa1926`. That commit holds the render at kit
`51afd23`.

Brief: `notes/from-control/brief-2026-12-11-rerender-wave.md`, Outcomes
1, 3 and 4. termcanvas is the first repo of the wave.

`agentkit up` ran before the render commit, not after it as the brief's
steps order it. Per the brief's decision 7 that changes nothing: `up`
renders from `agentkit.toml` and the installed kit, not from the
committed `.devcontainer/`.

## The diff review (Outcome 1)

`git diff .devcontainer/` after `agentkit render` showed only the
brief's decision 1 changes:

- the kit hash `538b3b7` → `51afd23` in all three generated headers;
- the instructions mount and both worker-skills mounts
  (`~/.claude/skills`, `~/.pi/agent/skills`) moved from
  `~/tools/agent-kit/` to `~/.local/share/agent-kit/`;
- `containerEnv` gained `SHELL=/bin/bash`;
- the `git-askpass.sh` comment now reads "scoped to jefwagner/termcanvas
  only";
- `initializeCommand` starts with the guard refusing a plain
  `devcontainer up`.

## Checks (Outcome 3)

| Check | Result |
|---|---|
| shell | `$SHELL` is `/bin/bash`; `getent passwd vscode` ends in `/bin/bash`. |
| kit | `findmnt` (one path at a time): `~/tools/llm-instructions` comes from `~/.local/share/agent-kit/instructions`; `~/.claude/skills` and `~/.pi/agent/skills` come from `~/.local/share/agent-kit/skills/worker`. All three are `ro`. `AGENTS.global.md` and the seven worker skills are present. |
| umask | `0022`. |
| wiki | `~/wiki/index.md` reads. Writes are refused because the mount is `ro` (mount evidence, agreed with jef; no write was tried). |
| git over HTTPS | `git push -u origin agent/rerender-wave` succeeded with no prompt. |
| Claude signed in | `~/.claude` is the `termcanvas-claude-config` volume and holds `.credentials.json`; this session runs on it. |
| `~/outbox` writable | Bind mount from agentd's `outbox/termcanvas/new`, `rw`; `test -w` passes (mount evidence, agreed with jef; no file was dropped). |
| `notify-jef --help` | Prints usage. |
| Repo test/build | `cargo test` passes (28 tests, doctests included); `cargo clippy` is clean. |

## The guard (Outcome 4, termcanvas only)

On the host, from `~/projects/termcanvas`, jef ran `devcontainer
--workspace-folder . up` (devcontainers CLI 0.88.0). It stopped in
`initializeCommand`'s first step, before any of the `mkdir`s ran, with:

    agentkit: start this container with `agentkit up`, not devcontainer up

and the CLI reported `"outcome":"error"` ("The initializeCommand in the
devcontainer.json failed."). No container was created or started.
