# TG — independent Telegram client extension

Public source-only project based on [Telegram Web A](https://github.com/Ajaxy/telegram-tt) (GPL-3.0-or-later). Preserve upstream messaging capabilities; add optional professional tools and configurable self-hosted connectivity. Target iPhone Safari/PWA and desktop browsers, plus the upstream Tauri desktop target.

## Source bootstrap

```sh
git clone --recurse-submodules https://github.com/jaster351/tg.git
cd tg
git submodule update --init --recursive
```

The `upstream/telegram-web-a` gitlink pins the original source. It is not a GitHub-native fork. Do not push modifications into the upstream project. See [development plan](docs/DEVELOPMENT.md) for a reproducible source integration workflow.

Read [AGENTS.md](AGENTS.md) and [SECURITY.md](SECURITY.md) before any work. All deployment configuration is local. No real credentials, addresses, session files or customer information belong here. This is a bootstrap, not a released or tested client.

Independent project; not an official Telegram product. Retain all upstream license, attribution and notices. Use a distinct product identity.
