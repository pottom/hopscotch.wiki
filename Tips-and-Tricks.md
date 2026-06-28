
Lesser-known features and practical patterns for day-to-day use.

---

## Show proxy status in your shell prompt

`HOPSCOTCH_ACTIVE` is exported when the proxy is on. Use it in your prompt so you always know whether traffic is being routed.

**zsh (in `~/.zshrc`):**
```zsh
PROMPT='$([ -n "$HOPSCOTCH_ACTIVE" ] && echo "%F{cyan}⇢ %f")%~ %# '
```

**bash (in `~/.bashrc`):**
```bash
PS1='$([ -n "$HOPSCOTCH_ACTIVE" ] && echo "\[\033[36m\]⇢ \[\033[0m\]")\w \$ '
```

You can also customize the icon in your config:
```yaml
proxy:
  shell_icon: "⇢"   # exported as HOPSCOTCH_ACTIVE when proxy is on
```

---

## Use `status --plain` in scripts and monitoring

`hopscotch status --plain` prints a static summary and exits — no TUI, safe to run in scripts, cron jobs, or `watch`.

```bash
# Live refreshing status in a terminal (no TUI dependency)
watch -n 2 hopscotch status --plain

# Check if all tunnels are up in a script
hopscotch status --plain | grep -q "disconnected" && echo "WARNING: tunnel down"

# Quick health check one-liner
hopscotch status --plain
```

---

## Stream logs with grep

The `hopscotch logs` command streams structured log output from the running daemon. Combine with `grep` to filter for what you care about:

```bash
hopscotch logs | grep "reconnect"        # watch reconnect events
hopscotch logs | grep "prod-jump"        # events for a specific tunnel
hopscotch logs | grep -E "ERROR|WARN"    # only problems
hopscotch logs | grep "keepalive"        # keepalive probe results
```

---

## Validate config before reload

Before sending SIGHUP or modifying a running daemon's config, validate first:

```bash
hopscotch validate
hopscotch validate --config /path/to/other.yaml
```

Exits 0 on success, non-zero with a descriptive error on failure. Safe to run in a pre-save hook or CI check.

---

## Reload without restarting

hopscotch reloads on SIGHUP. Tunnels are reconfigured in place — no disconnect, no restart.

```bash
kill -HUP $(pgrep hopscotch)

# Or if running as a systemd user service
systemctl --user kill -s HUP hopscotch
```

The config file is also watched for changes on disk — just save and hopscotch picks it up automatically.

---

## Keep logs to a file in daemon mode

When running hopscotch as a background service outside of systemd:

```bash
hopscotch start --log-file /var/log/hopscotch.log
```

Logs are written in the same structured format as the live stream. Combine with `tail -f` or forward to your log aggregator.

---

## Test routing rules before applying

The `hopscotch ssh-config` command (without `--write`) prints what the SSH config would look like — useful for sanity-checking rules before writing the file:

```bash
hopscotch ssh-config
```

Similarly, the **URL tester** in both the TUI (press `/` on the Patterns tab) and web UI lets you type any hostname and see which rule matches in real time — before routing real traffic.

---

## One-off proxy activation without shell-init

If you're on a machine where you haven't set up `shell-init`, or you want to activate the proxy in a subshell only:

```bash
eval "$(hopscotch enable)"
# ... do work ...
eval "$(hopscotch disable)"
```

Or for a single command:

```bash
(eval "$(hopscotch enable)" && curl https://internal.service.corp)
```

---

## Check for updates without updating

```bash
hopscotch update --check
```

Prints the latest available version and exits without downloading anything. Useful in CI or monitoring scripts to detect when a new release is available.

---

## Run multiple instances with different configs

Each instance needs its own ports:

```yaml
# hopscotch-work.yaml
proxy:
  port: 8080
admin:
  port: 9090

# hopscotch-personal.yaml
proxy:
  port: 8081
admin:
  port: 9091
```

```bash
hopscotch start --config hopscotch-work.yaml
hopscotch start --config hopscotch-personal.yaml
```

Note: `hopscotch stop` and `hopscotch status` use the default config path — pass `--config` to target a specific instance.

---

## Use `--verbose` for debugging connection issues

```bash
hopscotch start --foreground --verbose
```

Verbose mode logs every keepalive probe, every dial attempt, and detailed SSH handshake info. Useful for diagnosing why a tunnel isn't connecting, or for understanding keepalive timing.


---

**Wiki:** [[Home]] · [[Tutorials]] · [[Configuration Examples]] · [[Integrations]] · [[TUI and Web UI]] · [[Tips and Tricks]] · [[Troubleshooting]]

**Project:** [GitHub](https://github.com/pottom/hopscotch) · [Releases](https://github.com/pottom/hopscotch/releases) · [Issues](https://github.com/pottom/hopscotch/issues)
