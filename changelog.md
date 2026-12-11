# Changelog

Chunk-level record of what landed and why. `git log` has the file-level detail.

## 2026-12-11 — Re-render for `agentkit up` and the installed kit

- Re-rendered `.devcontainer/` at kit `51afd23`, the first repo of
  control's re-render wave. The diff held only the brief's changes:
  the instructions and skills mounts now come from the installed kit
  (`~/.local/share/agent-kit/`), `SHELL=/bin/bash`, the askpass comment
  names the PAT's real scope, and `initializeCommand` refuses a plain
  `devcontainer up`. `agentkit.toml` is unchanged.
- The container now starts with `agentkit up` and is entered with
  `agentkit shell`; `AGENTS.md` says so, and its Branches section records
  that jef works on the host in a separate clone, `~/src/termcanvas`,
  never in this working tree.
- Checked the new container from inside and recorded it in
  `notes/container-check-2026-12-11.md`: bash shell, kit mounts `ro` from
  the installed kit, umask `0022`, the wiki read-only, HTTPS push, Claude
  still signed in, the outbox writable, `cargo test` and `cargo clippy`
  pass. jef confirmed the guard: a plain `devcontainer up` stops with
  "start this container with `agentkit up`".
- Brief: brief-2026-12-11-rerender-wave.md

## 2026-12-07 — agent-kit migration wave 2: rendered container

- Moved termcanvas's container from its hand-written `.devcontainer/` onto
  agent-kit's: `agentkit.toml` is now the source of truth and the
  `.devcontainer/` pair is generated from it, with the base image the only
  intended change. Agents are `pi` and `claude` — the brief kept the agents
  as found and noted claude as a one-line change later; we took it inside
  the migration instead.
- The root `git-askpass.sh` is gone in favour of the generated
  `.devcontainer/git-askpass.sh`, `AGENTS.md` points at the new path and
  says the directory is never hand-edited, and `.pi-sessions/` is ignored
  now that pi's transcripts land in the repo.
- Checked the rebuilt container from inside and recorded it in
  `notes/container-check-2026-12-06.md`: the umask fix landed (`0022`,
  644/755), the wiki is still read-only, nothing it needs came from the
  old Dockerfile, and `ssh`/`rsync` are absent rather than purged. `cargo
  test` and `cargo clippy` pass.
- Brief: brief-2026-12-06-migrate-hand-moved.md

## 2026-12-06 — Pilot-run cleanup

- Removed the stale approved goal left at the repo root after the 11-27 run;
  its record remains in `notes/goal-2026-11-27.md`.
- Removed the run's worktree and its merged local branch, and pruned the
  remote-tracking refs GitHub had already deleted on merge.
- Fixed `ROADMAP.md`, which listed milestone 5 twice; kept the entry with the
  description.
- Brief: brief-2026-11-28-pilot-cleanup.md

## 2026-11-27 — Documentation refresh and chunk close-out

- Rewrote `AGENTS.md` for the post-workspace repo: the four-part project
  summary, a layout tree that matches the workspace, app-crate run commands,
  and the decoder rule stated per crate (`termviewer` only).
- Replaced `notes/goal-2026-11-27.md`, which held a copy of the October goal
  under the October approval, with this run's approved goal.
- Seeded this changelog, cleared `todo.md`, and pointed README's status at
  milestone 5.

## 2026-10-03 — Milestones 1–4: workspace, termviewer, loop, termsnake

- Converted the single-crate repo into a virtual workspace with all crates as
  siblings under `crates/`, so libraries and apps share one lockfile and
  toolchain with no behavior change.
- Promoted the picture viewer to `termviewer`: a pipeable CLI with fit-to-box
  sizing and cropping. `TerminalCanvas::render_unclipped` exists because diff
  rendering otherwise requires a queryable terminal.
- Distilled the terminal lifecycle and render loop into `termcanvas-loop` v0:
  an `App` trait, loop-owned raw mode/alternate screen restored on every exit
  path, event dispatch, tick pacing, and resize re-layout.
- Promoted snake to `termsnake` as lib + bin, so a future arcade shell can
  embed the game without the binary.
- Fixed `TerminalCanvas::resize` copying the previous buffer from column 0
  for every column, which corrupted the diff baseline after a resize.
- Wrote the root `README.md` that `termcanvas`'s `Cargo.toml` already
  referenced.
