# sshl — resilient ssh for persistent tmux sessions

A ~70-line bash loop around `ssh` that survives laptop sleep and network drops.
Reconnects automatically, and cleans up the terminal every time the link dies —
so a tmux session on the other end feels continuous instead of like something
you keep re-attaching to.

```bash
sshl myhost
```

## Why

Two things go wrong when `ssh` to a tmux session dies mid-sleep:

1. **You have to notice and reconnect by hand.** With the default
   `ssh_config`, that's ~3 minutes before ssh even admits the link is gone.
2. **Your terminal is left corrupted.** tmux turns on mouse tracking and
   bracketed paste (`\e[?1006h`, `\e[?1000h`, …) and never gets the chance to
   turn them off, so the local terminal is stuck emitting escape junk on every
   click and paste.

`sshl` fixes both. It passes `ServerAliveInterval=15 ServerAliveCountMax=3`
(≈45s to notice a dead link), reconnects with 2→10s backoff, and runs a full
terminal reset — mouse modes off, bracketed paste off, leave the alt screen,
restore cursor/keypad/SGR, `stty sane` — after *every* disconnect.

Those `-o` options are passed on the command line, so your `~/.ssh/config` is
untouched and other hosts keep their own settings.

## Install

```bash
git clone https://github.com/alex-devdone/sshl.git ~/work/sshl
ln -sf ~/work/sshl/sshl ~/.local/bin/sshl     # anywhere on your PATH
```

Set a default host so bare `sshl` works, in `~/.zshrc` / `~/.bashrc`:

```bash
export SSHL_HOST=myhost
```

The remote side is expected to land in a persistent tmux session — an ssh
config entry with a `RemoteCommand` that runs your attach-or-create function:

```sshconfig
Host myhost
  HostName 192.0.2.10
  RemoteCommand tmux new-session -A -s main
  RequestTTY yes
```

## Quit vs drop

| exit | meaning | wrapper does |
|---|---|---|
| 0 | you detached tmux (`prefix` `d`) or the remote command ended | exits — you're done |
| 130 | Ctrl-C at the remote shell | exits |
| anything else (255 on drop/timeout) | connection lost | resets the terminal, reconnects |

Ctrl-C while it's counting down to reconnect aborts the wrapper.

Quit for good by detaching tmux, not by killing your terminal emulator — a
hard kill can leave a stale tmux client attached, which makes the session
briefly share size with the dead one on reconnect. If that bugs you, use
`tmux attach -d -t` in your remote attach function to force-detach others.

## herdr integration (optional)

If you run inside a [herdr](https://herdr.dev) pane (`HERDR_ENV=1`), `sshl`
registers the remote agent in the herdr sidebar via the
[Remote Agent Watch](https://github.com/alex-devdone/herdr-remote-agent-watch)
plugin, and drops it on exit. Point `HERDR_WATCH` at the plugin's `watch.sh`
if you cloned it somewhere other than `~/work/herdr-remote-agent-watch`. Not
installed? The hook is skipped — `sshl` works fine on its own.

See also [herdrl](https://github.com/alex-devdone/herdrl), the same idea for
attaching a remote herdr server.

## License

MIT — see [LICENSE](LICENSE).
