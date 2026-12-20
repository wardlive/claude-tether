# claude-tether

*Claude Code tethered to one exit IP, checked before every launch.*

A launcher for [Claude Code](https://code.claude.com) on macOS. Each run opens a
throwaway HTTP proxy on your own server, confirms that the outside world sees
exactly your server's IPv4, and only then starts `claude` behind it. When Claude
exits, the proxy goes away.

- **Fail-closed.** If the tunnel can't be confirmed, Claude doesn't start. If it
  drops mid-session, Claude loses the network rather than going around it.
- **Nothing stays open.** Random port and a one-time password per run. No
  long-lived proxy, no secrets on disk.
- **Your VPN doesn't matter.** SSH is bound to the physical uplink (Wi-Fi,
  Ethernet, USB), so a local VPN client can't reroute the tunnel.
- **IPv4 only.** IPv6 is blocked on the exit.

## How it works

```
claude ──HTTP_PROXY──▶ 127.0.0.1:random ──ssh -L──▶ your node
                                                  └─ docker exec remnanode
                                                     └─ xray (http in, freedom out via server_ip)
```

The xray config is passed over the SSH channel's stdin and lives only in a temp
folder inside the container. Closing the channel kills xray and deletes it.

## Requirements

- macOS, Python 3, Claude Code at `~/.local/bin/claude`.
- A [Remnawave](https://github.com/remnawave/) node: the `remnanode` container with `xray`
  inside.
- An SSH host alias for the node in `~/.ssh/config` with its own key. The
  ssh-agent is not used, and the host key must already be in `known_hosts`.
- The SSH user can run, with no password,
  `sudo -n docker exec -i --user 65534:65534 remnanode sh -c …`.

## Install

```sh
brew install wardlive/tap/claude-tether
```

Or from source:

```sh
git clone https://github.com/wardlive/claude-tether
ln -s "$PWD/claude-tether/claude-tether" ~/.local/bin/claude-tether
```

Then describe your node in `~/.config/claude-tether.json` (`203.0.113.7` is a
documentation address, put your server's IPv4 there):

```json
{"name": "DE01", "server_ip": "203.0.113.7", "ssh_host": "my-node"}
```

## Use

```sh
claude-tether --check      # bring the tunnel up, verify the exit IP, tear it down
claude-tether              # same, then run claude; any arguments go to claude
claude-tether --resume
```

The exit IP is checked through `api64.ipify.org`. Messages are in Russian.

## Limits

Only programs that honour `HTTP_PROXY`/`HTTPS_PROXY` go through the tunnel:
Claude itself, and curl, git, Python, Bun or Node run from its Bash tool (Node
needs `NODE_USE_ENV_PROXY=1`, which claude-tether sets; older Node versions
ignore it). Raw connections such as `ssh`, `nc` or `ping` go out directly from
your Mac. The script routes traffic; it doesn't sandbox anything.

## License

MIT
