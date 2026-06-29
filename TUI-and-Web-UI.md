
hopscotch ships two ways to watch what's happening: a terminal dashboard (TUI) and a browser-based admin UI. They show the same data — pick whichever fits your workflow.

---

## TUI vs Web UI — when to use which

| Situation | Use |
|-----------|-----|
| Local dev machine, terminal already open | **TUI** — one command, no browser needed |
| Server over SSH | **Web UI** — forward the admin port, watch in browser |
| Multiple people monitoring the same instance | **Web UI** — share a URL, no SSH access needed |
| Embedded in a tmux layout | **TUI** — sits in a pane alongside other terminals |
| Debugging a routing issue | **Either** — both have the URL tester |
| Watching logs alongside tunnel status | **TUI** — side-by-side tabs without switching windows |
| Mobile or tablet | **Web UI** — responsive layout |

---

## TUI

```bash
hopscotch status
```

Opens a live four-tab dashboard. Quits with `q` or `Ctrl+C`.

### Status tab

The main view. Shows tunnel cards and VPN cards (if configured).

**Each tunnel card shows:**
- Status dot (green = connected, amber = warning/connecting, red = disconnected)
- Tunnel name and remote host
- Local SOCKS5 port (`:1080`)
- Uptime since last connect
- Reconnect counter — how many times this tunnel has reconnected since start
- Traffic totals: `↓ 1.4 MB  ↑ 382 KB` (cumulative bytes since process start); live bps rate appears in the graph area below each card
- Active connection count
- Reason line — shown when something's wrong:
  - `waiting for VPN: corp-vpn` — tunnel is blocked until VPN comes up
  - `dial tcp: connection refused` — last connection error
  - `keepalive failure` — dead connection detected, reconnecting

**Traffic graphs** sit below each card. Press `f` to toggle them on/off (off = compact mode, shows more tunnels at once). Press `g` to toggle between dual-channel mode (↓ fills up, ↑ fills down) and single-channel mode (download only).

**Version badge:** if a newer release is available, `⚡v0.5.2` appears next to the current version in the header.

### Logs tab

Press `l` to switch. Streams structured log output from the daemon in real time — same output as `hopscotch logs`. ANSI colors are preserved. Auto-scrolls to the bottom; scroll up with `↑`/`j` to pause.

**Log level filter:** press `f` to cycle through levels — `ALL` → `INFO+` → `WARN+` → `ERR`. The current level is shown in the tab header. Filtering happens client-side from the full buffered log, so switching levels is instant.

Useful for:
- Watching reconnect events as they happen
- Seeing why a tunnel is failing (error message appears in the log before it shows in the reason line)
- Debugging VPN handshake or keepalive timing
- Cutting through DEBUG noise with `INFO+` or `WARN+`

### Patterns tab

Press `p` to switch. This tab is the window into hopscotch's core feature: **one proxy port, pattern-based routing**. It shows every routing rule — which pattern maps to which tunnel — along with that tunnel's current connection status.

If you have `*.prod.internal → prod-jump` and `*.staging.internal → staging-jump`, this tab shows both rules, and whether each tunnel is actually up. You don't need to remember port numbers or manually switch proxies — hopscotch handles it per-request, automatically.

**URL tester:** press `/` to focus the input field. Type any hostname or URL — hopscotch highlights the matching rule in real time and shows exactly where that traffic would go. Press `Esc` to unfocus.

This is the fastest way to answer "why is my request not going through the tunnel?" — type the hostname and see immediately which rule matched (or didn't), and what the tunnel status is right now.

**How a single connection is routed:**

![Connection flow](docs/flow-connection.svg)

### Docs tab

Press `d` to switch. Renders the project README inline. Useful for quickly checking config field names or command syntax without leaving the terminal.

### Key bindings reference

| Key | Action |
|-----|--------|
| `Tab` | Cycle tabs forward |
| `s` | Jump to Status tab |
| `l` | Jump to Logs tab |
| `p` | Jump to Patterns tab |
| `d` | Jump to Docs tab |
| `↑` `↓` / `j` `k` | **Status tab:** move cursor between tunnels (no wrap) · **other tabs:** scroll |
| `r` | Force reconnect selected tunnel (Status tab) |
| `/` | Focus URL tester (Patterns tab) |
| `Esc` | Unfocus URL tester |
| `f` | **Status tab:** toggle traffic graphs on/off · **Logs tab:** cycle log level filter (ALL → INFO+ → WARN+ → ERR) |
| `g` | Toggle mirror graph (dual-channel ↔ download only) |
| `q` / `Ctrl+C` | Quit |

### TUI in tmux

A common setup: hopscotch TUI in one pane, work terminal in another.

```bash
# Create a new tmux window with the TUI on the left
tmux split-window -h "hopscotch status"

# Or add it to a tmux session you already have
tmux new-window -n hopscotch "hopscotch status"
```

Compact mode (`f` to toggle off graphs) works well in narrow panes.

---

## Web UI

```
http://localhost:9090
```

Opens automatically if you run `hopscotch start` with `admin.port: 9090` (the default). Same four tabs as the TUI, updated in real time via Server-Sent Events — no page refresh, no polling.

The active tab and selected log level are saved in `localStorage` and restored on reload, so your preferred view persists across browser sessions.

### Status tab

Identical information to the TUI: tunnel and VPN status, uptime, reconnect counters, reason lines, and live traffic graphs. VPN cards appear above the tunnel list if configured.

The version badge (`⚡v0.5.2`) appears in the header when an update is available.

### Patterns tab

Same routing rules table with URL tester. Type in the input field — matching rule highlights immediately.

### Logs tab

Live log stream, same as `hopscotch logs` or the TUI Logs tab. ANSI colors are converted to HTML. Auto-scrolls; scroll up to pause.

**Log level filter:** four buttons at the top of the log panel — `ALL`, `INFO`, `WARN`, `ERR`. Switching level reconnects the SSE stream so the server sends only matching lines (including the backlog). The selected level is saved in `localStorage`.

### Docs tab

Renders the project README as HTML, including screenshots and diagrams.

### Reaching the web UI on a remote server

If hopscotch runs on a remote machine, forward the admin port:

```bash
ssh -L 9090:localhost:9090 user@remote-server
# Now open http://localhost:9090 in your browser
```

Or set `admin.bind: "0.0.0.0"` in the config to expose it on all interfaces.

### Password-protecting the admin UI

Set `admin.username` and `admin.password` in the config:

```yaml
admin:
  port: 9090
  username: alice
  password: secret
```

The web UI shows a login page. Sessions persist via a browser cookie until you click **Logout** in the top-right corner.

The TUI (`hopscotch status`) prompts interactively when auth is required:

```bash
hopscotch status
# Admin authentication required.
# Username: alice
# Password: ••••••

# Or pass credentials directly:
hopscotch status --username alice --password secret

# Or pipe the password (useful in scripts):
echo "secret" | hopscotch status --username alice
```

### Sharing with teammates

If hopscotch runs on a shared jump server or in a container, point people at `http://server:9090` and protect it with `admin.username` / `admin.password` in the config.

---

## Plain text output for scripts

Neither the TUI nor web UI, just a static snapshot:

```bash
hopscotch status --plain
```

Prints tunnel states and exits. Safe for scripts, `watch`, cron, or piping into grep. When piped (no TTY), `hopscotch status` automatically switches to plain text output.


---

**Wiki:** [[Home]] · [[Tutorials]] · [[Configuration Examples]] · [[Integrations]] · [[TUI and Web UI]] · [[Tips and Tricks]] · [[Troubleshooting]]

**Project:** [GitHub](https://github.com/pottom/hopscotch) · [Releases](https://github.com/pottom/hopscotch/releases) · [Issues](https://github.com/pottom/hopscotch/issues)
