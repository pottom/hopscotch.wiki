
Real-world config patterns for common setups.

---

## Corporate VPN + single bastion

The most common setup: a VPN that must be up before the bastion is reachable, and internal hosts that route through it.

```yaml
vpn:
  - name: corp-vpn
    type: openconnect
    server: https://vpn.corp.com
    authgroup: "Engineering"
    user: alice
    sudo: true
    ping_host: "10.0.0.1:22"     # a host that's only reachable on VPN
    password_cmd: "pass vpn/corp" # retrieve from pass(1) — no interactive prompt
    reconnect_delay: 15
    reconnect_max_delay: 120

tunnels:
  - name: prod-jump
    host: 10.0.0.10               # internal IP, only reachable via VPN
    port: 22
    user: alice
    local_port: 1080
    requires_vpn: corp-vpn        # wait for VPN before connecting
    keepalive_interval: 5
    keepalive_max_fails: 2
    reconnect_delay: 5
    reconnect_max_delay: 30

proxy:
  port: 8080
  rules:
    - pattern: "*.prod.internal"
      target: prod-jump
    - pattern: "10.0.0.0/8"         # CIDR — covers the entire 10.x.x.x range precisely
      target: prod-jump
    - pattern: "*"
      target: direct

admin:
  port: 9090
```

---

## Shared proxy for the whole network

One hopscotch instance can serve every machine on your local network. Set `bind: 0.0.0.0` on the proxy so it accepts LAN connections instead of only `localhost`. Other machines point their `ALL_PROXY` at it and get access through the same VPN and SSH tunnel — no per-machine VPN client or SSH config needed.

![Shared proxy for the whole network](docs/shared-proxy.svg)

```yaml
proxy:
  port: 1080
  bind: 0.0.0.0   # accept connections from any LAN client, not just localhost
  rules:
    - pattern: "*.corp.internal"
      target: corp-jump
    - pattern: "*"
      target: direct

admin:
  port: 9090
  bind: 0.0.0.0   # expose the web UI to the network too (optional)
```

On every other machine that should use it:

```bash
export ALL_PROXY=socks5h://192.168.1.10:1080
```

Replace `192.168.1.10` with the local IP of the machine running hopscotch. For a permanent setup, add the export to `~/.zshrc` or `~/.bashrc`, or configure it in System Settings (macOS) / system proxy settings (Windows/Linux).

> **Note:** macOS System Proxy and Chrome do not support SOCKS5 credentials. If you set `proxy.username` / `proxy.password`, remote machines should use Firefox or CLI tools (`curl`, `git`) instead of the system proxy setting.

---

## Multiple bastions with CIDR routing

CIDR blocks and glob patterns can be mixed freely. CIDR is useful when your subnets have irregular boundaries that don't map cleanly to octet wildcards (e.g. `/23` covers two `/24` blocks, `/22` covers four).

```yaml
proxy:
  port: 8080
  rules:
    - pattern: "*.prod.internal"
      target: prod-jump
    - pattern: "10.0.1.0/24"        # prod servers
      target: prod-jump
    - pattern: "10.0.3.0/24"        # prod monitoring (non-contiguous — no clean wildcard)
      target: prod-jump
    - pattern: "*.staging.internal"
      target: staging-jump
    - pattern: "10.0.2.0/23"        # staging — covers 10.0.2.* and 10.0.3.* in one rule
      target: staging-jump
    - pattern: "*"
      target: direct
```

Note: CIDR patterns only match IP addresses. Hostname rules (`*.prod.internal`) are still needed for DNS-based routing alongside them.

---

## Multiple bastions (prod + staging)

Two independent jump hosts, each routing its own set of hosts.

```yaml
tunnels:
  - name: prod-jump
    host: bastion.prod.corp
    port: 22
    user: alice
    local_port: 1080
    keepalive_interval: 5
    keepalive_max_fails: 2

  - name: staging-jump
    host: bastion.staging.corp
    port: 22
    user: alice
    identity_file: ~/.ssh/id_rsa_staging
    local_port: 1081
    keepalive_interval: 10
    keepalive_max_fails: 3

proxy:
  port: 8080
  rules:
    - pattern: "*.prod.internal"
      target: prod-jump
    - pattern: "10.0.1.*"
      target: prod-jump
    - pattern: "*.staging.internal"
      target: staging-jump
    - pattern: "10.0.2.*"
      target: staging-jump
    - pattern: "*"
      target: direct

admin:
  port: 9090
```

---

## Enterprise jump host with channel policy enforcement (SPS/SCB)

Some enterprise appliances (Cisco SPS, Balabit SCB) only allow PTY/shell sessions and reject the direct-tcpip channels hopscotch uses by default. Use `force_pty: true` for these.

```yaml
tunnels:
  - name: corp-jump
    host: jump.enterprise.corp
    port: 22
    user: alice
    local_port: 1080
    force_pty: true               # required for SPS/SCB appliances
    keepalive_interval: 5
    keepalive_max_fails: 2
```

---

## Headless Linux server (no keychain, no GUI)

For servers and CI environments where there's no keychain daemon. Use `password_env` or `password_cmd` for VPN credentials.

```yaml
vpn:
  - name: corp-vpn
    type: openconnect
    server: https://vpn.corp.com
    user: svc-account
    sudo: true
    ping_host: "10.0.0.1:443"
    password_env: VPN_PASSWORD    # export VPN_PASSWORD=... before starting
    reconnect_delay: 15
    reconnect_max_delay: 120

tunnels:
  - name: prod-jump
    host: 10.0.0.10
    port: 22
    user: deploy
    identity_file: /etc/hopscotch/keys/id_rsa
    local_port: 1080
    requires_vpn: corp-vpn

proxy:
  port: 8080
  rules:
    - pattern: "*.internal"
      target: prod-jump
    - pattern: "*"
      target: direct

admin:
  port: 9090
  bind: "0.0.0.0"               # expose admin UI to host network
```

Start with the env var set:
```bash
VPN_PASSWORD="$(pass vpn/corp)" hopscotch start
```

---

## Docker Compose

See [`deploy/docker-compose.yml`](https://github.com/pottom/hopscotch/blob/main/deploy/docker-compose.yml) for the full file. Key points:

```yaml
services:
  hopscotch:
    image: ghcr.io/pottom/hopscotch:latest
    volumes:
      - ./hopscotch.yaml:/etc/hopscotch/config.yaml:ro
      - ~/.ssh/known_hosts:/home/hopscotch/.ssh/known_hosts:ro
      - ~/.ssh/id_rsa:/etc/hopscotch/keys/id_rsa:ro
    environment:
      - VPN_PASSWORD   # passed through from host environment
    ports:
      - "8080:8080"
      - "9090:9090"
    restart: unless-stopped
```

Config (`hopscotch.yaml`) must set:
```yaml
admin:
  bind: "0.0.0.0"   # otherwise the admin port is only on 127.0.0.1 inside the container
```

---

## systemd user service (Linux)

Run hopscotch as a systemd user service that starts on login and restarts on failure.

Create `~/.config/systemd/user/hopscotch.service`:

```ini
[Unit]
Description=hopscotch tunnel manager
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/hopscotch start --foreground
Restart=on-failure
RestartSec=5
Environment=VPN_PASSWORD_FILE=%h/.config/hopscotch/vpn.pass

[Install]
WantedBy=default.target
```

Enable and start:
```bash
systemctl --user enable hopscotch
systemctl --user start hopscotch
systemctl --user status hopscotch
```

Stream logs:
```bash
journalctl --user -u hopscotch -f
```

To reload config without restarting:
```bash
systemctl --user kill -s HUP hopscotch
```

---

## pre_connect / post_disconnect: hooks around connections

Run arbitrary shell commands before each connection attempt (`pre_connect`) or after each disconnect (`post_disconnect`). These pair naturally — whatever you set up before connecting, you can tear down after.

`post_disconnect` runs on every VPN disconnect, **including clean shutdown** — so it's safe to use for cleanup that must always happen.

```yaml
vpn:
  - name: corp-vpn
    type: openconnect
    server: https://vpn.corp.com
    pre_connect:
      - "sudo networksetup -setdnsservers Wi-Fi Empty"         # flush stale DNS before reconnect
    post_disconnect:
      - "sudo networksetup -setdnsservers Wi-Fi 1.1.1.1 8.8.8.8"  # restore DNS after disconnect

tunnels:
  - name: prod-jump
    host: bastion.corp
    pre_connect:
      - "nc -z -w3 bastion.corp 22 || (echo 'bastion not reachable'; exit 1)"
```

Other practical uses:

```yaml
post_disconnect:
  - "notify-send 'hopscotch' 'VPN disconnected'"          # desktop notification (Linux)
  - "osascript -e 'display notification \"VPN down\" with title \"hopscotch\"'"  # macOS
  - "/usr/local/bin/cleanup-routes.sh"                    # custom route cleanup script
```

If any `pre_connect` command exits non-zero, the connection attempt is aborted and retried after the reconnect backoff. `post_disconnect` failures are logged but do not affect reconnect behavior.

---

## Authentication

### Protect the admin UI with a password

```yaml
admin:
  port: 9090
  username: alice
  password: secret
```

Both fields must be set together. The web UI shows a login page; the TUI prompts interactively or accepts `--username`/`--password` flags.

### Require SOCKS5 credentials from clients

```yaml
proxy:
  port: 8080
  username: alice
  password: secret
```

Clients (curl, Firefox, etc.) must supply credentials when connecting. Note: macOS system proxy settings and Chrome do not support SOCKS5 authentication — Firefox manual proxy settings do.

### Block specific traffic instead of routing it

Use `target: block` to drop connections that match a rule rather than forwarding them:

```yaml
proxy:
  rules:
    - pattern: "ads.example.com"
      target: block                # connection refused immediately
    - pattern: "*.prod.internal"
      target: prod-jump
    - pattern: "*"
      target: direct
```


---

**Wiki:** [[Home]] · [[Tutorials]] · [[Configuration Examples]] · [[Integrations]] · [[TUI and Web UI]] · [[Tips and Tricks]] · [[Troubleshooting]]

**Project:** [GitHub](https://github.com/pottom/hopscotch) · [Releases](https://github.com/pottom/hopscotch/releases) · [Issues](https://github.com/pottom/hopscotch/issues)
