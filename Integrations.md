
How to use hopscotch with specific tools and workflows.

---

## Browser

Browsers don't read the `HTTP_PROXY` environment variable — they need proxy settings configured directly. `hopscotch enable` won't affect a browser that's already running, even if opened from the same shell.

### FoxyProxy (recommended — pattern-based routing)

[FoxyProxy](https://getfoxyproxy.org/) is a Chrome/Firefox extension that routes requests based on URL patterns, mirroring hopscotch's own routing rules. Internal URLs go through the tunnel; everything else goes direct.

**Install:**
- [Chrome / Edge](https://chrome.google.com/webstore/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp)
- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/)

**Configure:**
1. Add a proxy: type **SOCKS5**, host `127.0.0.1`, port `8080`
2. Add URL patterns matching your internal hostnames:
   - `*.prod.internal`
   - `*.staging.internal`
   - `*.infra.internal`
   - `10.0.*.*`
3. Set mode to "Use enabled proxies by patterns and order"

Now internal URLs route through hopscotch automatically. Public browsing is unaffected.

### Browser proxy settings (all traffic)

If you want all browser traffic to go through hopscotch (hopscotch will still route public traffic direct via the `* → direct` rule):

- **Firefox:** Settings → Network Settings → Manual proxy configuration → SOCKS Host: `127.0.0.1`, Port: `8080`, SOCKS v5 ✓
- **Chrome / Edge:** Settings → System → Open your computer's proxy settings → SOCKS proxy → `127.0.0.1:8080`

### macOS system proxy

Set the SOCKS proxy system-wide so all apps pick it up automatically:

```bash
# Enable (replace Wi-Fi with your interface name if different)
sudo networksetup -setsocksfirewallproxy Wi-Fi 127.0.0.1 8080

# Disable
sudo networksetup -setsocksfirewallproxystate Wi-Fi off
```

---

## curl / wget

The quickest way to test a single request through a tunnel without activating the proxy for the whole shell:

```bash
# SOCKS5 directly
curl -x socks5h://localhost:8080 https://internal.service.corp

# Or use the HTTP CONNECT proxy (same port, hopscotch speaks both)
curl -x http://localhost:8080 https://internal.service.corp

# wget
wget -e "https_proxy=socks5h://localhost:8080" https://internal.service.corp
```

The `h` in `socks5h` tells curl to resolve the hostname through the proxy — this is usually what you want for internal hostnames that don't resolve locally.

---

## Git

For repositories hosted on internal infrastructure:

```bash
# One-off — clone through the proxy
GIT_SSH_COMMAND="ssh -o ProxyCommand='hopscotch proxy-connect %h %p'" \
  git clone git@git.internal.corp:team/repo.git

# Or with hopscotch shell integration active:
hopscotch enable
git clone git@git.internal.corp:team/repo.git
```

If the internal Git server is reachable via SSH and matches a ProxyCommand pattern (see [[Configuration Examples]]), it just works without any flags:

```bash
git clone git@git.internal.corp:team/repo.git   # routes through tunnel automatically
git fetch
git push
```

For HTTPS Git repos through the proxy:

```bash
# Per-repo
git config http.proxy socks5h://localhost:8080

# Or globally for a specific host
git config --global http.https://git.internal.corp.proxy socks5h://localhost:8080
```

---

## Docker build

Route `docker build` through hopscotch so the build can pull from internal package registries:

```bash
docker build \
  --build-arg HTTP_PROXY=socks5h://localhost:8080 \
  --build-arg HTTPS_PROXY=socks5h://localhost:8080 \
  --build-arg NO_PROXY=localhost,127.0.0.1 \
  .
```

Inside the Dockerfile, `apt`, `pip`, `npm`, and `go get` will all pick up the build args automatically.

For pulling images from an internal registry:

```bash
# With shell integration active
hopscotch enable
docker pull registry.internal.corp/team/image:latest
```

---

## npm / pip / go modules

These respect standard proxy environment variables, so `hopscotch enable` is usually enough:

```bash
hopscotch enable

npm install           # picks up HTTP_PROXY
pip install mypackage # picks up HTTPS_PROXY
go get ./...          # picks up HTTPS_PROXY
```

For npm with a private registry on an internal host:

```bash
npm config set proxy socks5h://localhost:8080
npm config set https-proxy socks5h://localhost:8080
npm config set registry https://registry.internal.corp
```

---

## Proxychains

For tools that ignore `HTTP_PROXY` entirely — older binaries, some CLIs, tools that do their own TCP directly:

Install: `brew install proxychains-ng` (macOS) or `apt install proxychains4` (Linux)

`~/.proxychains/proxychains.conf`:
```
strict_chain
proxy_dns
[ProxyList]
socks5 127.0.0.1 8080
```

Then prefix any command:
```bash
proxychains4 some-legacy-tool --host internal.corp
proxychains4 nmap -sT internal.host.corp
proxychains4 psql -h db.internal.corp -U admin mydb
```

hopscotch's routing rules don't apply here — all traffic goes through the single SOCKS5 port (8080), and hopscotch routes it based on the destination hostname as usual.

---

## Database clients

Most GUI database clients support SOCKS5 directly — no port-forwarding or proxychains needed.

**DBeaver:** Connection → Network → SSH Tunnel → disable. Instead: Edit Driver Properties → add `socksProxyHost=127.0.0.1` and `socksProxyPort=8080`. Or use the *Connection settings → Network → SOCKS proxy* tab directly.

**TablePlus:** Preferences → Network → SOCKS5 Proxy → host `127.0.0.1`, port `8080`.

**pgAdmin:** No native SOCKS5 support — use an SSH tunnel via hopscotch ProxyCommand instead:
```bash
ssh -L 5432:db.prod.internal:5432 user@bastion.prod.internal -N &
# then connect pgAdmin to localhost:5432
```

**psql / CLI tools:** These don't natively support SOCKS5, so use proxychains or an SSH port-forward:
```bash
# via proxychains
proxychains4 psql -h db.prod.internal -U admin mydb

# via SSH port-forward (hopscotch ProxyCommand handles the bastion hop)
ssh -L 5432:db.prod.internal:5432 user@bastion.prod.internal -N &
psql -h localhost -p 5432 -U admin mydb
```

---

## Ansible

If your inventory hosts match a ProxyCommand pattern, Ansible works out of the box — no `ansible.cfg` changes needed.

```bash
hopscotch ssh-config --write   # generates the SSH ProxyCommand config
ansible -i inventory/prod all -m ping
ansible-playbook deploy.yml
```

For explicit proxy config in `ansible.cfg`:
```ini
[ssh_connection]
ssh_args = -o ProxyCommand="hopscotch proxy-connect %h %p"
```

Or per-host in the inventory:
```ini
[prod]
app01.prod.internal ansible_ssh_common_args='-o ProxyCommand="hopscotch proxy-connect %h %p"'
```

---

## VSCode Remote SSH

Once `hopscotch ssh-config --write` has been run and the `Include` line is in `~/.ssh/config`, VSCode Remote SSH works without any extra configuration.

1. Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. *Remote-SSH: Connect to Host…*
3. Type `user@app01.prod.internal` (or any host matching a proxy rule)
4. VSCode connects through the tunnel automatically

If the host doesn't auto-complete, it hasn't been added to `~/.ssh/config` explicitly — either add it or just type the hostname directly.

**Tip:** hopscotch must be running before VSCode tries to connect. If the tunnel is down, VSCode will time out. Keep an eye on the TUI or web UI while establishing the connection.

---

## JetBrains Gateway / Fleet

JetBrains remote development tools use SSH under the hood and respect `~/.ssh/config` the same way as VSCode. After `hopscotch ssh-config --write`:

1. Open Gateway → *New Connection*
2. Enter `user@host.internal.corp`
3. Connects through the tunnel automatically

---

## kubectl / Kubernetes

Route `kubectl` through the tunnel to reach an internal Kubernetes API server:

```bash
hopscotch enable
kubectl get pods   # API server at k8s.internal.corp routes through the tunnel
```

Or configure the kubeconfig directly:

```yaml
# ~/.kube/config
clusters:
- cluster:
    proxy-url: socks5://localhost:8080
    server: https://k8s.prod.internal:6443
  name: prod
```

---

## SSH agent forwarding

hopscotch works with standard SSH agent forwarding — keys in `ssh-agent`, `gpg-agent`, or on a YubiKey are used automatically when `identity_file` is omitted from the tunnel config.

```yaml
tunnels:
  - name: prod-jump
    host: bastion.corp
    user: alice
    local_port: 1080
    # no identity_file — uses whatever's in the agent
```

**YubiKey auto-retry:** if a tunnel fails with an SSH auth error (key not available yet), hopscotch watches the agent for new keys and retries immediately when one appears — no need to wait for the full reconnect backoff after inserting the YubiKey. Make sure `SSH_AUTH_SOCK` is set in the environment where hopscotch starts.
