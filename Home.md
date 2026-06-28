# hopscotch wiki

![Architecture overview](docs/arch-overview.svg)

hopscotch sits between your tools and your jump hosts. Apps connect to a single local SOCKS5 port; the rule engine walks the pattern list (first match wins) and dispatches each connection to the right SSH tunnel. The tunnel pool stays connected in the background — reconnecting automatically when a link drops.

---

- [[Tutorials]] — real-world scenarios, from zero to working
- [[Configuration Examples]] — ready-to-use configs for common setups
- [[Integrations]] — curl, Git, Docker, Ansible, VSCode, databases, and more
- [[TUI and Web UI]] — how to use the dashboards, when to use which
- [[Tips and Tricks]] — lesser-known features and practical patterns
- [[Troubleshooting]] — common issues and how to fix them


---

**Wiki:** [[Home]] · [[Tutorials]] · [[Configuration Examples]] · [[Integrations]] · [[TUI and Web UI]] · [[Tips and Tricks]] · [[Troubleshooting]]

**Project:** [GitHub](https://github.com/pottom/hopscotch) · [Releases](https://github.com/pottom/hopscotch/releases) · [Issues](https://github.com/pottom/hopscotch/issues)
