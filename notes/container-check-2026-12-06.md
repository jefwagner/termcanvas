# Container check after the agent-kit migration

Run on 2026-12-07 from inside the rebuilt container, on branch
`agent/agentkit-migration` at `85aa1a0`. The image is
`agent-base:2026-12-05` (the generated `Dockerfile` is that one line), so
this checks the rendered `.devcontainer/` from the previous commit rather
than any hand-written setup.

Brief: `notes/from-control/brief-2026-12-06-migrate-hand-moved.md`,
Outcome 4.

## Common checks

| Check | Result |
|---|---|
| umask: new file 0644, new dir 0755 | `umask 0022`; a new file and directory in a fresh temp dir are `644` and `755`. The old container reported `0000`; the rebuild carries the host's fix. |
| `~/wiki/index.md` reads, writing fails | Reads. `touch ~/wiki/.probe` fails with "Read-only file system". |
| Skills and instruction links resolve | `~/.pi/agent/AGENTS.md` resolves to `~/tools/llm-instructions/AGENTS.global.md`; `~/.pi/agent/skills` has all seven skills. |
| Git is HTTPS-only and authenticated | `GIT_SSH_COMMAND=/bin/false`, `GIT_TERMINAL_PROMPT=0`, `GIT_ASKPASS=/workspace/.devcontainer/git-askpass.sh`; `git push --dry-run origin HEAD` succeeds. The PAT is at `~/.config/jef/termcanvas-pat`, mode 600. |
| `~/outbox` writable; `notify-jef` and `spend.py` reachable | `~/outbox` accepts a file; `notify-jef --help` prints usage; `~/tools/spend.py` reads. |
| Repo test/build command | `cargo test` passes (18 unit tests, 10 doctests); `cargo clippy` and `cargo fmt --check` are clean. |

Claude Code is present (`/usr/bin/claude`) because the migration added the
`claude` agent. Its login volume is fresh, so it is not signed in yet; that
is jef's first `claude` run, not a check failure. The brief does not ask
for a Claude sign-in in this repo, which was pi-only before this chunk.

## Claims from the config commit, now verified

- The old Dockerfile's packages all come from agent-base or the `rust`
  extra: `uv`, `ddgr`, `node`, `pi` (1.8.0) and `cargo` are present. No
  `Dockerfile.local` is needed.
- The `openssh-*` purge is unnecessary: `ssh`, `scp`, `sftp`, `rsync` and
  `ssh-agent` are all absent.
- `PI_CODING_AGENT_SESSION_DIR=/workspace/.pi-sessions` takes effect: the
  directory exists and holds this session's transcript, and it is
  git-ignored.
