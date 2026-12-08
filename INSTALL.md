# Install

## Multiplexer (recommended: vtmux >= 3.8-rc3)

We recommend installing [**vtmux**](https://github.com/martintrojer/vtmux) as your `tmux` binary and enabling its OSC 7501/7577 options in `~/.tmux.conf`:

```tmux
%if "#{vtmux_version}"
set -s vtmux-program-status on
set -s vtmux-program-resume on
%endif
```

**Why vtmux:** pi, Claude Code, and Codex report their own state over OSC 7501 natively, and vtmux exposes it directly in `#{*_program_state}` formats with in-process focus clearing — so `murmur` 3.x, `mu`, `muster`, and `dotfiles` need zero harness state hooks, zero murmur pi extension, and zero focus-clear shell-outs. Staying on vanilla tmux 3.8? Install `@mu-crew/murmur@2` (branch `release/2.x`) instead of murmur 3.x.

## CLI tools

Install the CLI tools you want (each works alone) via npm or Nix:

**npm:**

```sh
npm i -g \
  @mu-crew/mu \
  @mu-crew/murmur \
  @mu-crew/muster \
  @mu-crew/mule \
  @mu-crew/muzzle \
  @mu-crew/museum
```

**Nix (flakes):** every CLI repo exposes a default package and `overlays.default`:

```sh
nix profile add \
  github:mu-crew/mu \
  github:mu-crew/murmur \
  github:mu-crew/muster \
  github:mu-crew/mule \
  github:mu-crew/muzzle \
  github:mu-crew/museum \
  github:mu-crew/mural
```

Initialize each tool you installed:

```sh
murmur init                      # this node's identity (no harness hooks needed on vtmux/Rex)
mu init                          # mu's Stop hook entry and skill per harness
muzzle init                      # muzzle's hook entries: queues heavy shell calls
museum init devbox:/data/museum  # museum's store, hook entries, skill and sync timer
mule init                        # seeds config and registers mule's plugin with mu
```

Each `init` writes entries for every harness set up on the machine (Claude
Code, Codex, Grok, Muse Code) and touches only its own. `museum init` takes
the store (`host:/path`, or a local `/path`).

## pi extensions

If you use [pi](https://github.com/earendil-works/pi):

- **npm:**

  ```sh
  pi install npm:@mu-crew/mu       # mu's control socket, delegate tool, skill and recipes
  pi install npm:@mu-crew/mule     # remote workspace tools (`pi --mule host:tree`)
  pi install npm:@mu-crew/muzzle   # queues heavy shell calls and skill
  pi install npm:@mu-crew/museum   # session backup and search skill
  ```

- **Nix (offline, no npm):** each flake exposes `$out/share/pi/<tool>`. On NixOS or nix-darwin, add `environment.pathsToLink = [ "/share/pi" ];` (`nix profile` and Home Manager link `share/` automatically). Register each stable path once:

  ```sh
  # Use /run/current-system/sw/share/pi on NixOS/nix-darwin, or ~/.nix-profile/share/pi
  for tool in mu mule muzzle museum; do
    pi install /run/current-system/sw/share/pi/$tool
  done
  ```

  Future Nix upgrades update those symlinks atomically — no `pi update` needed.

## muster (session and agent picker)

`npm i -g @mu-crew/muster` (above) puts `muster` on your PATH, which is all Rex needs: its keys call it. It is one Python 3.11+ script and needs [fzf](https://github.com/junegunn/fzf); zoxide, fd and eza are used when present.

In tmux or vtmux, bind `prefix` + `s` / `a` / `g` / `T` with one line in `~/.tmux.conf`; it binds from the npm install, so `npm update` is the only update step:

```tmux
run-shell "muster bind"
```

The [dotfiles](https://github.com/mu-crew/dotfiles) `mu-crew.conf` runs `muster bind` for you. A TPM plugin (`set -g @plugin 'mu-crew/muster'`) also exists, but it binds from its own checkout, so you would have two copies of muster.

Coming from tsesh (muster's earlier name)? Replace the plugin line with the one above, run `npm i -g @mu-crew/muster`, and see the [upgrade note](https://github.com/mu-crew/muster#upgrading-from-tsesh); your old config is still read.

## mural

With Node 22.14–26 and the `mu` and `murmur` CLIs from above on `PATH`,
install [mural](https://github.com/mu-crew/mural) from npm (or Nix via `github:mu-crew/mural`) and start it in a normal terminal:

```sh
npm install -g @mu-crew/mural
# or: nix profile add github:mu-crew/mural
mural
```

Open [127.0.0.1:4317](http://127.0.0.1:4317). See the [usage guide](https://github.com/mu-crew/mural/blob/main/docs/usage.md)
and [Goal workflow](https://github.com/mu-crew/mural/blob/main/docs/goal-workflow.md).

## Updating

```sh
npm update -g @mu-crew/mu @mu-crew/murmur @mu-crew/muster @mu-crew/mule @mu-crew/muzzle @mu-crew/museum
# or with Nix: nix profile upgrade --all / nixos-rebuild switch
# then rerun inits (or run dotfiles' `scripts/crew-init`):
~/.local/share/mu-crew-dotfiles/scripts/crew-init
```

On NixOS, you can trigger `crew-init` automatically on every `nixos-rebuild switch` via a user systemd service with `restartTriggers = [ pkgs.mu pkgs.murmur pkgs.mule pkgs.muzzle pkgs.museum ]`.
