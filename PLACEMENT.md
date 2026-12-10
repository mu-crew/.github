# Placement

Where an agent runs, and how to pick. Each tool's docs cover its own flags;
mu's [placement guide](https://github.com/mu-crew/mu/blob/main/docs/guide/placement.md)
has the full CLI reference. [STANCE.md](STANCE.md) lists the limits;
[ZEN.md](ZEN.md) the rules.

## Three ways to run an agent

`mu` itself (its task DB and your crew's multiplexer session) always runs on
this machine, and every agent gets a local pane in tmux or Rex so you can
watch and steer it. Placement only decides where two things run:

- **Agent loop:** the harness process, model calls, extensions, and credentials.
- **Code & shell:** the files the agent edits and where `bash`, `git`, and builds run.

| Placement | Agent loop | Code & shell | What runs in your local pane | Command |
| --- | --- | --- | --- | --- |
| **Local** | here | here | the agent directly | `mu agent spawn` |
| **Remote workspace** | here | remote host | the agent locally (file and shell tools go over mule) | `mu agent spawn --mule <host>` (or `pi --mule host:tree`) |
| **Remote loop** | remote host | remote host | an attachment to the remote agent (SSH, lease, or plugin view) | `mu agent spawn --host <host>` |

Placement is per agent: one crew can mix local, remote-workspace, and
remote-loop agents, as long as all of its local panes live on one multiplexer
(all tmux or all Rex).

A **remote command** (`mu host exec <host> -- cmd`) is not a placement — it
runs one command on the host with no agent and no pane.

## Which one to pick

- **Default:** stay **local** unless the code, hardware, or sleep survival
  forces you onto another machine.
- **Code or hardware is remote, but you want your local harness, extensions,
  and credentials:** use **remote workspace** (`--mule <host>`).
- **The agent must keep working when your laptop sleeps or SSH drops:** use
  **remote loop** (`--host <host>`) over a **lease** or a surviving **plugin
  job**.
- **The host runs the harness and dropping on disconnect is fine:** use
  **remote loop** over a **session** (plain interactive SSH).
- **You need a machine created on demand:** use **remote loop** on a
  **provisioned host** (via a provider plugin).
- **Just one build or test on a host, no agent:** use `mu host exec`.

## Remote loop transports

Only **remote loop** has a choice of transport (how your local pane attaches
to the remote agent) and host origin (your own host vs a provider-provisioned
host):

- **Session:** a stored SSH template attached to its tty. Simple, works in
  tmux and Rex, but dies if the link drops.
- **Lease:** a lease template or mule's plugin lease (`--host <host>`, even
  when backed by mule). Outlives laptop sleep and dropped links; pi only
  (a lease carrier forwards no stdin).
- **Plugin job:** any other registered plugin — either on a host you already
  own (e.g. the SSH example plugin) or on a host the plugin provisions and
  releases.

`--mule <host>` always means **remote workspace**; `--host <host>` always
means **remote loop**, even when mule provides the lease.

## Support matrix

| Placement | Transport | Harnesses | Multiplexer (your pane) |
| --- | --- | --- | --- |
| local | — | all five (pi, claude, codex, grok, muse) | tmux, Rex |
| remote workspace | mule | pi only (today) | tmux, Rex |
| remote loop | session | pi; the other four on tmux via remote hook events, on Rex polled (no hook receipt or hook-based close) | tmux, Rex |
| remote loop | lease (lease template or mule plugin lease) | pi only (no stdin forwarding) | tmux |
| remote loop | other plugin job (your host or provisioned) | what the plugin and host offer | tmux (Rex refused) |
| remote command | host's link | none (no agent) | any (no pane) |

On an `sshd` with `MaxSessions 1`, mu's SSH session starter opens its own
connection per pane so it needs no lease; a template sharing one master needs
a free session on it. mule runs every operation over the single master
connection you opened.

## Which tool provides what

| Tool | Role |
| --- | --- |
| **mu** | Spawns, tracks, and recovers agents in every placement; `mu host exec`; session templates and plugin jobs |
| **murmur** | Cross-machine view of who waits on you in tmux/vtmux and Rex panes, in any placement |
| **mule** | Remote workspace (pi extension), plugin lease (`lease` job kind), and multiplexing over one user-opened SSH master |
| **muzzle** | Queues competing heavy commands across agents on one machine; runs on that machine |

## Limits

- **Remote workspace is pi only.** Claude Code and Codex support are on mu's
  [roadmap](https://github.com/mu-crew/mu/blob/main/docs/ROADMAP.md), not
  shipped.
- **mule requires tmux on the host** for every job (including `exec`) and
  never opens an SSH master itself — you open the master, and mule exits `3`
  when it is missing.
- **A dropped master is not a lost host.** Sends fail without resending; the
  agent's row and worktree stay intact. Reopen the master and retry.
- **Stale remote state is `unknown`, never gone.** Remote facts carry their
  age and are never silently dropped on read failure.
- **mu never opens SSH itself.** Every hop goes through a stored template or
  a registered plugin.

## What we do not build

- **A remote agent runtime.** mule moves commands and files over one
  connection; the loop runs wherever its harness runs. No remote codemode —
  that would require a JS runtime on every host (which needs only tmux today)
  and matching pi's tool semantics. Reopen only on measured chain latency, hit
  twice.
- **A mule daemon.** A persistent process holding the single session needs its
  own lifecycle, discovery, and auth — machinery the SSH transport already
  provides. `mule serve` coalesces bursts to about one round trip per caller.
  Reopen only if several remote-workspace agents on one capped host hit ticket
  waits twice.
- **A second admission counter.** mule admits ops on its own master; mu takes
  no slot for them.
- **A mixed-multiplexer crew.** Placements can mix within one crew; managed
  pane backends (tmux vs Rex) cannot.
