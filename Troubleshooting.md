
Common issues and how to fix them — including ones we actually ran into during development.

---

## macOS: `hopscotch killed` immediately on launch

**Symptom:**
```
$ hopscotch
[1] 57148 killed     hopscotch

$ hopscotch version
[1] 57191 killed     hopscotch version
```

**Cause:** macOS 15+ (Sonoma) and macOS 26 (Tahoe) enforce code signature validation on all executables. Cross-compiled binaries — whether downloaded manually or built on another machine — lack a valid signature and are killed by the OS before they can run. The crash report will say `Code Signature Invalid` / `Taskgated Invalid Signature`.

**Fix:**

Option A — sign after manual copy:
```bash
codesign --force --sign - /usr/local/bin/hopscotch
```

Option B — use the build script's install target, which signs automatically:
```bash
./build.sh install
```

Option C — use `hopscotch update`, which also ad-hoc signs the binary after download:
```bash
hopscotch update
```

---

## SSH alias connects directly instead of going through the tunnel

**Symptom:** `ssh prod-zabbix` times out or connects directly, but `ssh user@10.0.1.7` (the same host by IP) works fine.

**Cause:** The generated `~/.config/hopscotch/ssh_config` uses IP-based patterns like `Host 10.0.1.*`. OpenSSH matches `Host` blocks against the string you typed on the command line — before any `HostName` substitution. So `prod-zabbix` never matches `10.0.1.*`, even though its `HostName` resolves to that range.

**Fix:** Add a `Match originalhost` block at the end of your `config.d` file for that project. `originalhost` matches the pre-substitution name (the alias), and `%h` in `ProxyCommand` expands to the already-resolved `HostName` (the IP), so hopscotch gets the IP and routes correctly:

```
# ~/.ssh/config.d/corp  — add at the end

Match originalhost prod-*,preprod-*
    ProxyCommand hopscotch proxy-connect %h %p
```

**Debugging:**

```bash
# Static check — shows the effective config without connecting
ssh -G prod-zabbix | grep proxycommand
# if this line is missing, the alias is going direct:
#   proxycommand hopscotch proxy-connect %h %p

# Live check — shows exactly which Host/Match blocks were evaluated and why
ssh -vvv prod-zabbix 2>&1 | grep -E "match|proxy|Applying"
```

The verbose output will tell you what's happening:

```
# good — Match originalhost fired
debug2: checking match for 'originalhost prod-*' ...
debug2: match found
debug1: Executing proxy command: hopscotch proxy-connect 10.0.1.7 22

# bad — only IP pattern tried, alias didn't match
debug2: checking match for 'host 10.0.1.*' host 10.0.1.7 originally prod-zabbix
debug3: not matched 'host "10.0.1.7"'
debug1: Connecting to 10.0.1.7 ... port 22.   ← going direct
```

**Verify the fix:**

```bash
ssh -G prod-zabbix | grep proxycommand
# should print: proxycommand hopscotch proxy-connect %h %p
```

If the line is absent, the alias still goes direct.

---

## SSH ProxyCommand not routing a specific host

**Symptom:** `ssh -v user@10.x.x.x` shows `Connecting to 10.x.x.x ... directly` instead of going through the proxy.

**Cause A — wrong config used when generating `ssh_config`:**

If you ran `hopscotch ssh-config --write` with a `--config` flag pointing to a local or different config file, the generated `~/.config/hopscotch/ssh_config` reflects *that* config's rules — not what the running daemon actually uses.

```bash
# This generates ssh_config from ./hopscotch.yaml — may be missing rules
hopscotch ssh-config --write --config ./hopscotch.yaml

# This uses the default config (~/.config/hopscotch/config.yaml) — matches the daemon
hopscotch ssh-config --write
```

**Fix:** Re-run without `--config`:
```bash
hopscotch ssh-config --write
```

**Cause B — the host doesn't match any pattern:**

Check what patterns were generated:
```bash
hopscotch ssh-config   # prints the snippet without writing
```

If your host isn't covered, add a matching rule to your `proxy.rules` and re-run `--write`.

**Cause C — `~/.ssh/config` doesn't include the generated file:**

```bash
grep hopscotch ~/.ssh/config
# Should show: Include ~/.config/hopscotch/ssh_config
```

If it's missing, add it:
```bash
echo 'Include ~/.config/hopscotch/ssh_config' >> ~/.ssh/config
```

---

## `hopscotch enable` / `disable` doesn't affect the current shell

**Symptom:** The command runs without error, but `echo $HTTP_PROXY` is still empty.

**Cause:** `hopscotch enable` and `disable` are shell functions injected by `shell-init`. Without the `eval`, they fall back to printing the export statements — but can't apply them to the current shell process.

**Fix:** Add to `~/.zshrc` or `~/.bashrc`:
```bash
eval "$(hopscotch shell-init)"
```

Then reload:
```bash
source ~/.zshrc
```

For a one-time workaround without modifying your shell config:
```bash
eval "$(hopscotch enable)"
```

---

## VPN password fails on headless Linux (no keychain)

**Symptom:** Logs show:
```
keychain not available, proceeding without password — set password_cmd or password_env if running in a container
```

**Cause:** The default password storage uses the OS keychain (macOS Keychain / Linux Secret Service). Headless Linux servers — including Docker containers and CI environments — have no keychain daemon running.

**Fix:** Use `password_env` or `password_cmd` instead:

```yaml
vpn:
  - name: corp-vpn
    # Option 1: environment variable (ideal for containers, systemd units)
    password_env: VPN_PASSWORD

    # Option 2: shell command — works with any secret store (use only one)
    password_cmd: "pass vpn/corp"
    # password_cmd: "gpg --decrypt /etc/hopscotch/vpn.pass.gpg"
    # password_cmd: "vault kv get -field=password secret/vpn"
    # password_cmd: "cat /run/secrets/vpn_pass"   # Docker / Kubernetes secret mount
```

---

## Admin UI not reachable from the host (Docker)

**Symptom:** `curl http://localhost:9090` from the host fails when hopscotch runs inside a container.

**Cause:** The default `admin.bind` is `127.0.0.1` — the admin port listens only on the container's loopback interface.

**Fix:**
```yaml
admin:
  port: 9090
  bind: "0.0.0.0"   # reachable from the host via -p 9090:9090
```

---

## SSH host key errors on first connect

**Symptom:**
```
dial tcp: ssh: handshake failed: knownhosts: key mismatch
```
or
```
dial tcp: ssh: handshake failed: knownhosts: no entries for host
```

**Cause:** hopscotch uses a strict `known_hosts` check. Hosts you've never connected to through hopscotch are rejected.

**Fix — trust all configured hosts at once:**
```bash
hopscotch trust all
```

**Fix — trust a specific host or tunnel by name:**
```bash
hopscotch trust prod-jump
hopscotch trust bastion.corp
```

---

## Tunnel connects but traffic hangs or times out

**Possible cause A — keepalive settings too loose:**

The tunnel shows `connected` but dead connections aren't detected quickly enough. Tighten the keepalive:
```yaml
keepalive_interval: 5    # probe every 5 seconds
keepalive_max_fails: 2   # reconnect after 2 consecutive failures
```

**Possible cause B — jump host enforces channel policies (SPS/SCB appliances):**

Some enterprise jump hosts (Cisco SPS, Balabit SCB) only allow PTY/shell sessions and reject the direct-tcpip channels that hopscotch uses by default.

**Fix:** Enable PTY mode for that tunnel:
```yaml
tunnels:
  - name: corp-jump
    force_pty: true
```

---

## VPN connects but tunnels still show "waiting for VPN"

**Cause:** hopscotch uses a TCP probe (`ping_host`) to confirm the VPN is actually routing traffic — not just that the openconnect process started. If `ping_host` fails, the VPN is considered not yet up.

**Fix:** Check that `ping_host` points to a `host:port` reachable through the VPN:
```yaml
vpn:
  - name: corp-vpn
    ping_host: "10.0.0.1:22"   # must be reachable once VPN is up
```

Common mistakes:
- The host/port is firewalled, even on the VPN
- The IP is wrong
- `ping_host` is omitted entirely — without it, hopscotch assumes VPN is up as soon as the process starts, which may be before routing is established

---

## "hopscotch is already running" on start

**Symptom:**
```
hopscotch is already running (PID 12345) — use --restart to replace it
```

**Fix — replace the running instance:**
```bash
hopscotch start --restart
```

This stops the running daemon and starts a fresh one. Use it after a binary update, a major config change, or any time you want a clean restart.

If the PID file is stale (e.g. after a hard reboot), `--restart` falls back to finding the process by admin port using `lsof` and stops it automatically — no manual cleanup needed.

**Fix — stop first, then start:**
```bash
hopscotch stop
hopscotch start
```

---

## Stale PID file after a crash

**Symptom:** hopscotch reports "already running" but the process doesn't actually exist (e.g. after a hard reboot or OOM kill).

**Check:**
```bash
hopscotch status --plain
# If it shows "offline" or can't connect — the daemon isn't actually running
```

**Fix:**
```bash
hopscotch stop    # cleans up the PID file even if the process is gone
hopscotch start
```

---

## Config changes don't take effect

**Expected behavior:** hopscotch reloads on `SIGHUP` or when the config file changes on disk. No restart needed.

**Trigger manually:**
```bash
# Linux
kill -HUP $(pidof hopscotch)
# macOS
kill -HUP $(pgrep hopscotch)
```

Or just edit and save the config file — the file watcher picks it up automatically.

To verify the config is valid before reloading:
```bash
hopscotch validate
```


---

**Wiki:** [[Home]] · [[Tutorials]] · [[Configuration Examples]] · [[Integrations]] · [[TUI and Web UI]] · [[Tips and Tricks]] · [[Troubleshooting]]

**Project:** [GitHub](https://github.com/pottom/hopscotch) · [Releases](https://github.com/pottom/hopscotch/releases) · [Issues](https://github.com/pottom/hopscotch/issues)
