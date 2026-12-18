# sshm

A terminal tool to manage saved SSH hosts and `authorized_keys`, with a hotkey-driven menu.

- Pick a host and connect in two keystrokes, or connect to any `user@host:port` without saving it
- Add, edit, rename and delete hosts without hand-editing `~/.ssh/config`
- See, add and revoke the keys allowed to log in to your machine, including importing a GitHub user's keys
- Push your public key to any saved host

One file, Python 3.8+ standard library only. Works on macOS and Linux.

It edits your real `~/.ssh/config`, so plain `ssh <alias>`, `scp`, `rsync` and VS Code Remote all see the same hosts.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/elkhayyat/sshm/main/sshm -o /usr/local/bin/sshm && chmod +x /usr/local/bin/sshm
```

Or clone the repo and run `install -m 755 sshm /usr/local/bin/sshm`.

## Interactive menu

Run `sshm` with no arguments. The hotkeys are always shown on the bottom line.

| Hosts tab | | Allowed keys tab | |
|---|---|---|---|
| `enter` | connect | `a` | allow a key (paste it, a `.pub` path, or `github:USER`) |
| `c` | connect to any host, optionally saving it | `d` | revoke key |
| `a` | add host | `tab` | back to hosts |
| `e` | edit host (rename too) | `q` | quit |
| `d` | delete host | | |
| `p` | push your key to the host | | |
| `/` | filter (`esc` clears) | | |
| `tab` | allowed keys tab | | |
| `j`/`k`, arrows, `g`/`G` | move | | |

In the add/edit form: `enter` or `tab` moves to the next field, `enter` on the last field or `ctrl-s` saves, `ctrl-u` clears a field, `esc` cancels. Clearing a field removes that option. HostName also accepts `user@host:port` and fills in User and Port. If a save fails, the error is shown and the form stays open with what you typed. Renaming a host also updates `ProxyJump` lines that point at it.

## Hosts from the command line

```bash
sshm web                               # connect to "web" (extra args go to ssh)
sshm deploy@example.com:2222           # connect to a host that is not saved
sshm ls
sshm add web deploy@example.com:2222 -i ~/.ssh/id_ed25519
sshm add db root@10.0.0.5 -J web -o ForwardAgent=no
sshm add web admin@example.com -f      # update an existing host
sshm show web
sshm rm web
sshm edit                              # open ~/.ssh/config in $EDITOR
```

New hosts are placed before any `Host *` / `Match` block, so they override your defaults. Comments, `Include` lines and blocks the tool did not write are kept as they are.

## Allowed keys from the command line

```bash
sshm keys ls                           # index, type, SHA256 fingerprint, comment, options
sshm keys add ~/Downloads/alice.pub
sshm keys add "ssh-ed25519 AAAA... bob@laptop" -c bob-work
sshm keys add github:octocat           # import a GitHub user's public keys
sshm keys rm 2                         # by index, SHA256:..., or exact comment
sshm keys push web                     # install your own public key on a saved host
```

Keys are checked before they are written; private keys and duplicates are refused. Removing a key asks for confirmation (`-y` skips it).

## Safety

- Every write is atomic, mode `600`, and the previous version is kept as `<file>.sshm-bak`.
- Set `SSHM_DIR=/some/folder` to try it without touching `~/.ssh`.

## License

[MIT](LICENSE)
