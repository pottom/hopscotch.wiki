
Real-world scenarios — from zero to working.

---

## The setup

You work in an environment where internal infrastructure is behind a VPN and only reachable through jump hosts. The "official" way to do anything is either:

- SSH into a Linux jump host, do your work there with whatever tools are available
- RDP into a Windows jump server, work in a slow remote desktop with someone else's browser and no access to your own tools

hopscotch changes this. You run it on your own machine, and your own tools — browser, VS Code, rsync, Ansible, DBeaver — connect directly to internal hosts as if you were already there.

**The environment used in these tutorials:**

```
VPN:        vpn.corp.com (openconnect)
Jump host:  jump.corp.com (SSH bastion)
Internal hosts:
  *.prod.internal   — production servers (10.0.1.x)
  *.staging.internal — staging servers (10.0.2.x)
  *.infra.internal   — network gear, monitoring, internal tooling
```

---

## Initial setup

### 1. Install

```bash
curl -fsSL https://raw.githubusercontent.com/pottom/hopscotch/main/install.sh | bash
```

### 2. Create config

The default config path is `~/.config/hopscotch/config.yaml`. Create it now:

```bash
mkdir -p ~/.config/hopscotch
cat > ~/.config/hopscotch/config.yaml << 'EOF'
vpn:
  - name: corp-vpn
    type: openconnect
    server: https://vpn.corp.com
    authgroup: "Engineering"
    user: yourname
    sudo: true
    ping_host: "10.0.0.1:22"
    password_cmd: "pass vpn/corp"   # or password_env: VPN_PASSWORD

tunnels:
  - name: jump
    host: jump.corp.com
    port: 22
    user: yourname
    local_port: 1080
    requires_vpn: corp-vpn
    keepalive_interval: 5
    keepalive_max_fails: 2
    reconnect_delay: 5
    reconnect_max_delay: 30

proxy:
  port: 8080
  # This is the core of hopscotch: one proxy port, pattern-based routing.
  # Every outgoing request is matched top-to-bottom against these rules.
  # hopscotch picks the right tunnel automatically — you never touch HTTP_PROXY again.
  rules:
    - pattern: "*.prod.internal"
      target: jump
    - pattern: "*.staging.internal"
      target: jump
    - pattern: "*.infra.internal"
      target: jump
    - pattern: "10.0.*.*"
      target: jump
    - pattern: "*"
      target: direct   # everything else goes directly, no tunnel

admin:
  port: 9090
EOF
```

### 3. Trust the jump host

```bash
hopscotch trust all
```

> **If your jump host requires VPN to be reachable:** connect to VPN manually first (e.g. via your VPN client UI), run `hopscotch trust all`, then disconnect. After that, hopscotch will manage the VPN automatically on every start.

### 4. Set up shell integration

Add to `~/.zshrc` or `~/.bashrc`:

```bash
eval "$(hopscotch shell-init)"
```

Reload:

```bash
source ~/.zshrc
```

### 5. Set up SSH ProxyCommand

```bash
hopscotch ssh-config --write
# Answer 'y' to add the Include line to ~/.ssh/config
```

### 6. Start

```bash
hopscotch start
```

If hopscotch is already running from a previous session, use `--restart` to replace it without prompting:

```bash
hopscotch start --restart
```

Check the dashboard — VPN connects, then the tunnel comes up:

```bash
hopscotch status
# or open http://localhost:9090
```

**From here, all the scenarios below just work.**

---

## No VPN? Simpler setup

If your jump host is directly reachable (no VPN required), skip the `vpn:` block entirely:

```bash
mkdir -p ~/.config/hopscotch
cat > ~/.config/hopscotch/config.yaml << 'EOF'
tunnels:
  - name: jump
    host: jump.corp.com
    port: 22
    user: yourname
    local_port: 1080
    keepalive_interval: 5
    keepalive_max_fails: 2
    reconnect_delay: 5
    reconnect_max_delay: 30

proxy:
  port: 8080
  rules:
    - pattern: "*.internal"
      target: jump
    - pattern: "10.*.*.*"
      target: jump
    - pattern: "*"
      target: direct

admin:
  port: 9090
EOF
```

Then:
```bash
hopscotch trust all
hopscotch start
hopscotch enable
```

Done. All scenarios below apply exactly the same way.

---

## Scenario: Copy a file directly to any internal server

**Before hopscotch:**
```bash
# Step 1: copy to the jump host
scp report.csv yourname@jump.corp.com:/tmp/

# Step 2: from the jump host, copy to the destination
ssh yourname@jump.corp.com "scp /tmp/report.csv yourname@app01.prod.internal:/data/reports/"

# Step 3: clean up the temp file
ssh yourname@jump.corp.com "rm /tmp/report.csv"
```
Three commands, two SSH sessions, a temp file that you might forget to clean up.

**With hopscotch:**
```bash
rsync -av report.csv yourname@app01.prod.internal:/data/reports/
```

One command. The SSH connection routes through the jump host automatically via ProxyCommand — no manual steps.

Works the same for directories:
```bash
rsync -av --progress ./dist/ yourname@app01.prod.internal:/srv/app/
```

And for pulling files back:
```bash
rsync -av yourname@app01.prod.internal:/var/log/app/ ./logs/
```

---

## Scenario: Open an internal web UI in your own browser

**Before hopscotch:**

The switch management UI is at `https://core-switch.infra.internal`. Your options:
- RDP into the Windows jump server → open a browser there → work in a slow, laggy remote desktop with no bookmarks, no extensions, no saved passwords
- Ask someone who has access to do it for you

**With hopscotch:**

Browsers don't read the `HTTP_PROXY` environment variable set by `hopscotch enable` — they need to be told about the proxy directly. Two good options:

**Option A — FoxyProxy extension (recommended)**

[FoxyProxy](https://getfoxyproxy.org/) is a Chrome/Firefox extension that routes traffic based on URL patterns — exactly like hopscotch's routing rules, but for your browser.

1. Install FoxyProxy Standard in [Chrome](https://chrome.google.com/webstore/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/)
2. Add a proxy: **SOCKS5**, host `127.0.0.1`, port `8080`
3. Add patterns that match your internal hostnames: `*.prod.internal`, `*.staging.internal`, `*.infra.internal`, `10.0.*.*`
4. Set the proxy to "Use enabled proxies by patterns"

Now open your browser at `https://core-switch.infra.internal` — it routes through hopscotch automatically. Public sites go direct. Your bookmarks, password manager, and extensions all work normally.

**Option B — browser proxy settings (all-or-nothing)**

In your browser's proxy settings, set SOCKS5 → `localhost:8080`. All browser traffic — including public sites — will go through hopscotch. hopscotch will route internal hosts through the tunnel and everything else direct (via the `* → direct` rule), so it still works correctly, just slightly less efficient for public traffic.

- **Chrome/Edge:** Settings → System → Open your computer's proxy settings → SOCKS proxy → `127.0.0.1:8080`
- **Firefox:** Settings → Network Settings → Manual proxy configuration → SOCKS Host: `127.0.0.1`, Port: `8080`, SOCKS v5

Same for any internal URL:
```
http://grafana.infra.internal      # monitoring dashboards
http://jenkins.infra.internal      # CI/CD
https://vault.infra.internal       # secrets management
http://nexus.infra.internal        # artifact repository
http://app01.staging.internal:8080 # staging app directly
```

---

## Scenario: Edit code on a remote server with VS Code

**Before hopscotch:**

- SSH to the jump host
- SSH from there to the target server
- Edit with `vim` or `nano`
- No IntelliSense, no extensions, no file tree, no integrated terminal with your own aliases

**With hopscotch:**

1. Open VS Code
2. Command Palette (`Cmd+Shift+P`) → *Remote-SSH: Connect to Host…*
3. Type `yourname@app01.staging.internal`
4. VS Code connects through the tunnel and opens the remote workspace

You get the full VS Code experience — file explorer, IntelliSense, extensions, integrated terminal — on the remote server, from your own machine, with your own settings.

Works for any host matching a proxy rule. No extra configuration in VS Code needed.

---

## Scenario: Run Ansible against production

**Before hopscotch:**

```bash
# Copy the playbook to the jump host
scp -r ./playbooks/ yourname@jump.corp.com:/tmp/ansible/

# SSH in and run it from there
ssh yourname@jump.corp.com
cd /tmp/ansible
ansible-playbook -i inventory/prod deploy.yml

# Copy the output/logs back if you need them
```

**With hopscotch:**

```bash
ansible-playbook -i inventory/prod deploy.yml
```

Ansible SSHes directly to each prod host through the ProxyCommand — no jump host involved in your workflow. Output is in your terminal, logs stay local, your `ansible.cfg` and vault passwords are on your own machine.

---

## Scenario: Connect a database client to an internal database

**Before hopscotch:**

```bash
# Set up a manual port forward
ssh -L 5432:db01.prod.internal:5432 yourname@jump.corp.com -N &
# Remember the PID. Remember to kill it when done.

# Connect your client to localhost:5432
# ...

# Clean up
kill %1
```

Every session. Manually. And if you forget to kill the tunnel, the port stays bound.

**With hopscotch:**

Database clients use raw TCP, not HTTP — so `HTTP_PROXY` doesn't apply. You have two options:

**Option A — configure SOCKS5 directly in the client (no port-forward needed)**

- **DBeaver:** Connection settings → Network → SSH Tunnel (disable) → instead use the driver-level proxy: Edit Connection → Driver Properties → add `socksProxyHost=127.0.0.1` and `socksProxyPort=8080`
- **TablePlus:** Preferences → Network → SOCKS5 Proxy → `127.0.0.1:8080`

Then connect directly:
```
Host: db01.prod.internal
Port: 5432
```

**Option B — SSH port-forward (works with any client)**

hopscotch's ProxyCommand handles the bastion hop, so this is one command:

```bash
ssh -L 5432:db01.prod.internal:5432 yourname@jump.corp.com -N &
```

Then connect your client to `localhost:5432`. Kill the background process when done (`kill %1`).

Works for any protocol: MySQL, Redis, MongoDB, Elasticsearch — anything TCP.

---

## Scenario: Test an internal API from your own machine

**Before hopscotch:**

```bash
ssh yourname@jump.corp.com
curl -s https://api.prod.internal/health | jq
# Copy the output back to your terminal manually
# Or set up port forwarding first...
```

**With hopscotch:**

```bash
hopscotch enable

# curl
curl -s https://api.prod.internal/health | jq

# httpie
http GET https://api.prod.internal/v1/users Authorization:"Bearer $TOKEN"

# Postman, Insomnia, Bruno — open them, set the URL, hit Send
```

Your full API testing toolkit, against internal services, from your own machine.

---

## Scenario: Keep working when you wake your laptop

**Before hopscotch:**

Wake the laptop → tunnels are dead → rebuild them manually → SSH sessions timed out → start over.

**With hopscotch:**

Wake the laptop → hopscotch detects the dead connection via keepalive → reconnects automatically → tunnels are back in under 10 seconds.

You don't do anything. It just comes back.

---

## What's happening under the hood

### Pattern-based routing — the core idea

hopscotch runs a single SOCKS5 proxy on port 8080. Every outgoing connection goes through it. When a connection arrives, hopscotch reads the destination hostname and matches it against your rules top-to-bottom:

```
curl -x socks5h://localhost:8080 https://api.prod.internal/health
  → destination: api.prod.internal
  → matches: *.prod.internal → target: jump
  → hopscotch sends it through the jump tunnel
```

```
curl -x socks5h://localhost:8080 https://github.com/some/repo
  → destination: github.com
  → matches: * → target: direct
  → hopscotch sends it directly, no tunnel
```

For CLI tools (`curl`, `wget`, `pip`, `npm`, `go get`...) this is handled automatically by `hopscotch enable`, which sets `HTTP_PROXY=socks5h://localhost:8080` in the current shell. You set it once and never touch it again — whether you're hitting prod, staging, infra tooling, or a public API, hopscotch routes it correctly.

Note: browsers and raw TCP clients (database drivers) don't read `HTTP_PROXY` — see the browser and database scenarios above for how to handle those.

You can verify what route any hostname would take in real time using the **URL tester** in the TUI (press `p` then `/`) or in the web UI at `http://localhost:9090`.

### SSH ProxyCommand

When you run `ssh yourname@app01.prod.internal`, SSH reads `~/.ssh/config`, finds the `ProxyCommand hopscotch proxy-connect %h %p` entry, and calls hopscotch as a subprocess. hopscotch opens a SOCKS5 connection through the matching tunnel to `app01.prod.internal:22` and bridges stdin/stdout — SSH thinks it's talking directly to the server.

Everything else — your tools, your workflow — stays exactly the same.


---

**Wiki:** [[Home]] · [[Tutorials]] · [[Configuration Examples]] · [[Integrations]] · [[TUI and Web UI]] · [[Tips and Tricks]] · [[Troubleshooting]]

**Project:** [GitHub](https://github.com/pottom/hopscotch) · [Releases](https://github.com/pottom/hopscotch/releases) · [Issues](https://github.com/pottom/hopscotch/issues)
