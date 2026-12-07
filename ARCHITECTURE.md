# How the tools fit

Most tools run on their own. They meet at environment variables, terminal
protocols (OSC 7501/7577), tmux options, CLI JSON output, and mu's plugin
protocol (`mu-plugin-mule`). The mural UI reads mu and murmur state through
their SDKs and calls their CLIs to act on it.

## The stack, in order

Start with what you need and add pieces as your workflow grows:

1. **[mu](https://github.com/mu-crew/mu) — orchestrate a crew.** The center of
   the stack. Plans work in a task DAG, spawns and tracks agents across all
   five harnesses (driving pi over a control socket and reading the other
   four's native OSC 7501 status from vtmux or Rex, falling back to murmur 2.x
   hooks on vanilla tmux), and places agents locally, in a remote workspace
   (`--mule`), or in a remote loop (`--host`) — see
   [PLACEMENT.md](PLACEMENT.md).
2. **[murmur](https://github.com/mu-crew/murmur) — see who waits on you.**
   Collects live agent state across tmux/vtmux and Rex panes, local and remote,
   and gives you `murmur dash`, `murmur sidepanel`, status-bar counts, and
   cross-machine `murmur jump`.
3. **[mule](https://github.com/mu-crew/mule) — durable remote SSH jobs and
   remote workspaces.** Start builds, tests, or scripts on a remote host, close
   your laptop, and come back later for the logs and real exit code — no manual
   tmux babysitting, and never holding an SSH session open. Also powers remote
   file ops and `pi --mule host:tree` for a local loop against a remote codebase.
4. **[muzzle](https://github.com/mu-crew/muzzle) — queue heavy builds and
   tests.** Per-host admission control so several agents compiling or testing
   on one machine do not thrash it, while interactive commands you run
   yourself go first.
5. **[museum](https://github.com/mu-crew/museum) — archive and search
   sessions.** Copies pi, Claude Code, Codex, and Grok transcripts from
   every machine into one searchable store over plain rsync.
6. **[muster](https://github.com/mu-crew/muster) — switch sessions
   and jump to agents.** One fzf popup for tmux and Rex sessions, project
   directories, and murmur's agent list — works in both vtmux and Rex.
7. **[mural](https://github.com/mu-crew/mural) — review crew work in a browser.**
   A localhost UI for mu tasks and murmur agent state. Open a Goal to see its
   blockers and linked threads, fork a pi conversation, ask delegates for advice
   in a wave, or assign dependent subtasks. Record what to keep in Join Review.
   See [how to install mural](INSTALL.md#mural).
8. **[dotfiles](https://github.com/mu-crew/dotfiles) — wire them into your
   terminal.** Binds `muster`, `murmur dash`, and `sidepanel` into tmux
   (`prefix`) and Rex (`cmd+b` leader + `cmd+j`), and renders agent glyphs and
   host colours in tabs, borders, and the status pill.

## Composition contracts

- **Crew identity:** mu sets `@mu_agent`, `@mu_workstream`, and `@mu_role`
  pane options (plus `MU_*` env vars) on every pane it spawns. murmur reads
  those pane options in its `list-panes` pass and marks them as crew.
- **Agent state (OSC 7501 + 7577):** pi, Claude Code, Codex, and Grok emit OSC 7501
  natively (Grok's OSC 7577 via a thin TTY bridge); vtmux (`>= 3.8-rc3`) and Rex keep
  per-pane state and resume records. mu reads `#{pane_program_*}` directly via
  `paneStatus()` (pi also keeps `MU_CTL_SOCK` for exact turn counts, abort,
  and steering), and murmur 3 reads local panes in a single pass with no pi
  extension and no harness hooks.
- **UI & switching:** [dotfiles](https://github.com/mu-crew/dotfiles) reads
  vtmux's native `#{window_program_state}` and `#{pane_program_state}`
  directly (zero forks, native focus clearing); murmur 3 publishes only global
  `@murmur_count_*` for the multi-machine pill. muster reads
  `#{session_program_state}` natively for tmux sessions, `rex ls --json` for
  local Rex sessions (when a Rex.app client is connected), and
  `murmur status --json --cached` + `murmur jump` for multi-machine agents.
- **Browser review (mural):** reads mu and murmur through their SDKs and
  reads session transcripts for thread history. Tasks, decisions, and landing
  receipts stay in mu. The web server listens only on loopback.
- **Rex bridge (`murmur rex-feed`):** murmur reads Rex panes directly (one
  `rex do` per collect; local and remote via `peer --rex-host`), but Rex.app
  only shows chrome for programs that report to Rex itself. `murmur rex-feed`
  forwards murmur's view back into Rex tabs as OSC 7501 records — needed for
  tmux-in-Rex tabs, remote vtmux peers, `mu` attention filtering, and the
  `crashed` rollup (`--exclude-rex` bridges only tmux panes in hybrid setups;
  a pure-Rex fleet connected in Rex.app does not need it).
- **Remote jobs & workspaces:** mule names each job `mule-<id>`, so remote
  jobs appear in murmur too. mule's pi extension keeps pi's loop local while
  its workspace tools run on the host over mule's single master connection
  (`mu agent spawn --mule` wires it up).
- **Placement:** an agent's loop, workspace, and shell each run locally or on
  a host; `mu.db` and your pane stay local. Every hop to a host goes through
  your link (a stored template or a registered plugin such as
  `mu-plugin-mule`), never mu's own SSH.
- **Admission:** muzzle needs nothing from mu, but respects what mu sets. A
  build you start in your own shell jumps ahead of builds queued by mu's
  workers, and `muzzle status` shows which agent holds each slot.
- **Session archive:** museum syncs session files over plain rsync, triggered
  by `museum tick`, which a timer or a tmux status line runs.
