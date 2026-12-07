# Brief for the hand-moved repos: migration wave 2

> From control, 2026-12-06. One brief for five repos: termcanvas, blog,
> pixel-world, led-mapper and ha-lights, in that order. The same file
> goes into each repo's `notes/from-control/`, and each repo closes its
> own copy. It is kept under `dispatch/ha-lights/` because ha-lights is
> the hardest of the five. Each repo's session is `/tdd-plan`, then pair
> for the steps that wait on jef. The `agentkit` commands and the
> rebuilds are jef's, on the host.

## Approval

Approved by jef, 2026-12-07, in a control session. Approval covers this
exact text; a changed brief needs approving again, in a new commit.

## Why

Wave 1 put agent-kit, agentd and control on rendered containers. The
audit after it, control `notes/audit-2026-12-06.2.md`, shows the three
`managed` with 0 findings.

These five repos were hand-moved to agent-kit's design before
`agentkit` existed:
- they already use `notify-jef`, not `~/.msmtprc`;
- they already mount the wiki read-only;
- they already drop all capabilities.

So their audit findings are the same small set:
- the unresolved `${localWorkspaceFolderBasename}` in the outbox path
  (all five) and in led-mapper's `~/share` path;
- `openssh-client` in ha-lights, which its `hardware-lights` extra is
  the one allowed exception for.

Rendering clears all of them, and the rebuild brings in the host's
umask fix.

The steps are wave 1's, which worked:

> `import` → review → `render --adopt-existing` → review the diff →
> rebuild → check from inside

## Decided in control (record them; don't reopen)

1. **Kind, agents and extras, per repo** (from each hand-written
   config and the 2026-12-06 audit). `import`'s output is checked
   against this table, not taken as is:

   | Repo | Kind | Agents | `unsupervised` | Extras | Also |
   |---|---|---|---|---|---|
   | termcanvas | `project` | `pi` only | yes | `rust` | |
   | blog | `project` | `pi`, `claude` | yes | none | |
   | pixel-world | `project` | `pi`, `claude` | yes | `python-notebook`, `rust` | `vscode_extensions = ["ms-vscode.live-server", "github.vscode-github-actions"]` |
   | led-mapper | `lab` | `pi`, `claude` | yes | `python-notebook`, `share` | `apt = ["ffmpeg"]`, `vscode_extensions = ["github.vscode-github-actions"]`; its existing toml (part 1) is reviewed, not re-imported |
   | ha-lights | `lab` | `pi`, `claude` | yes | `hardware-lights`, `mqtt`, `python-notebook`, `rust`, `rust-aarch64` | `vscode_extensions = ["github.vscode-github-actions"]` |

   The agents are kept as found: termcanvas has never had Claude Code.
   Adding it later is a one-line toml change.
2. **Limits are common's 8g / 4 CPUs.** blog goes up from 4g / 2.
3. **Credentials follow design-v1:**
   - **Lab repos** mount the bot PAT where the `lab` fragment puts it,
     not at the old `~/.lab-bot-pat` (agent-kit
     `notes/render-vs-hand.md`, "The bot PAT path and askpass").
   - **Projects** keep `~/.config/jef/<name>-pat`.
   - **The shared Claude token is dropped:** led-mapper's
     `claude-oauth-token` mount was withdrawn on 2026-12-04, and it
     blocks remote control.
   - **The login volume** keeps its name, `<name>-claude-config`.
4. **The rendered `git-askpass.sh` replaces any root copy**, which is
   deleted in the same commit, as agent-kit, agentd and control did.
   Push that commit with `GIT_ASKPASS` pointed at
   `.devcontainer/git-askpass.sh`, since the running container still
   uses the old path until the rebuild.
5. **Branches follow each repo's flow.** pixel-world and termcanvas
   work on `dev` and merge by pull request, so their migration lands on
   `dev`. The others land on `main`.
6. **The login shell becomes zsh** (`SHELL` is dropped), as in wave 1.
   If a repo's scripts assume bash as the login shell, say so before
   the commit.
7. **Rollback is git.** Restore `.devcontainer/` (and the root
   `git-askpass.sh`) from before the render commit, then rebuild.

## Outcomes, per repo

1. **`agentkit.toml`** matches decision 1. Every item `import` lists as
   not mapped is explained, with a reason in the commit message:
   - covered by the base image or an extra;
   - added to `apt` or `vscode_extensions`;
   - or dropped.

   A `rustup target` line names its extra (`import` now says which).
2. **The rendered `.devcontainer/`** reviewed with jef before the
   commit.
   - **Expected differences:**
     - the header and `FROM agent-base:<TAG>`;
     - paths with the repo name written out;
     - askpass in `.devcontainer/`;
     - the lab bot PAT's path;
     - common's limits;
     - `PI_CODING_AGENT_SESSION_DIR`;
     - VS Code settings;
     - the comments;
     - led-mapper's token mount gone.
   - **Anything else** (a mount, credential, `runArgs` or `remoteEnv`
     not listed above) is explained in the notes, or it stops that
     repo's migration.
   - **A repo-specific Dockerfile step** that no extra or `apt` entry
     covers goes in `.devcontainer/Dockerfile.local`, and the session
     says why.
3. **Repo-side edits:**
   - `.pi-sessions/` in `.gitignore`;
   - `AGENTS.md`'s layout says `.devcontainer/` is generated from
     `agentkit.toml` and never hand-edited;
   - the root `git-askpass.sh`, if any, is deleted (decision 4);
   - every other reference to it is updated.
4. **The rebuilt container, checked from inside:**
   - **Common to all five:**
     - umask: a new file is 0644 and a new directory 0755;
     - `~/wiki/index.md` reads, and writing under `~/wiki` fails;
     - skills and instruction links resolve;
     - `GIT_SSH_COMMAND` is `/bin/false`, and `git push` works over
       HTTPS;
     - `~/outbox` is writable, `notify-jef --help` runs, and
       `~/tools/spend.py` reads;
     - Claude Code is still signed in (not termcanvas);
     - the repo's own test or build command from its `AGENTS.md`
       passes.
   - **Per repo:**
     - **led-mapper:** `~/share` is the repo's share (run 3's clips are
       visible), and `ffmpeg` and `uv run pytest` work.
     - **pixel-world:** the Python environment builds (postCreate's
       `setup-python.sh`), and so does the Rust side.
     - **ha-lights:** all of these work:
       - `ssh` to `lights-tree` with the lights key, and nowhere else
         (try a host outside `lights-*`, which must fail);
       - `cargo build --target aarch64-unknown-linux-gnu`;
       - `mosquitto_pub --help`;
       - `deploy.sh --help`.

       **No deploy** unless jef asks in that turn.

   The results go in a short note in the repo's `notes/`.
5. **The audit, after all five:** jef runs `agentkit audit --all
   --format markdown` into control's `notes/`. The five are `managed`
   with 0 findings. control records it.

## Steps, in order (per repo)

| # | Who, where | Step |
|---|---|---|
| 1 | jef, host | `agentkit import ~/<tree>/<repo>` (led-mapper: skip; its toml exists and `import` refuses to overwrite it) |
| 2 | repo session (old container) | review `agentkit.toml` against decision 1; edit it |
| 3 | jef, host | `agentkit render ~/<tree>/<repo> --adopt-existing` |
| 4 | repo session | review `git diff` of `.devcontainer/` with jef (Outcome 2); repo-side edits (Outcome 3); commit and push (decision 4) |
| 5 | jef, host | `agentkit audit ~/<tree>/<repo>` reports `managed`, clean; `devcontainer build` first, then rebuild |
| 6 | repo session (new container) | the checks (Outcome 4); note, `close-chunk` naming this brief, push |

**One repo at a time, in the table's order.** Each later repo starts
from a known-good earlier one, and the riskiest repo (ha-lights:
the ssh exception and the Pi deploy path) comes last. If a repo turns
up a renderer problem, stop the wave. The fix goes to agent-kit, as
`rust-musl` did, before the next repo.

## Not in this brief

- The msmtp repos (loom, mdview, or-img-gen, pixel-projector, jefscad,
  jefscad2, devcon-test, runpod-dockerfiles), and flint's new
  devcontainer: the next wave, after agent-kit's `SECURITY.md`.
- devcon-template and lab-structure moving into agent-kit.
- Any change to a repo's code beyond Outcome 3.

## Contracts touched

None.

## Report back

In each repo, on its main line (`main`, or `dev` for pixel-world and
termcanvas), pushed:
- `agentkit.toml` and the rendered `.devcontainer/` are committed;
- the in-container checks are noted in `notes/`;
- `changelog.md` names this brief, and the same commit deletes
  `notes/from-control/`.

In control: the audit report after all five.

## Hand-off (jef, on the host)

```sh
for r in projects/termcanvas projects/blog projects/pixel-world lab/led-mapper lab/ha-lights; do
  mkdir -p ~/$r/notes/from-control
  cp ~/tools/control/dispatch/ha-lights/brief-2026-12-06-migrate-hand-moved.md \
     ~/$r/notes/from-control/
done
agentkit import ~/projects/termcanvas
```

Then start termcanvas's container session and run `/tdd-plan`, pointing
it at `notes/from-control/brief-2026-12-06-migrate-hand-moved.md`. Take
the next repo once the previous one is closed.
