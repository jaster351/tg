# Development plan

## 0. Source baseline
Upstream: https://github.com/Ajaxy/telegram-tt
Pinned revision: 96f6294763b298709e38d83ddd02874a89fff730 (Web A 13.0.5).
License: GPL-3.0-or-later. Preserve notices. Upstream package.json declares Node ^24.15 or ^26 and npm ^12; verify before building. Read upstream AGENTS.md and README. Build and test the unmodified source first. The pinned submodule is a reproducible starting point, not a native fork. For ongoing development, use a separate writable integration branch with upstream history imported via an explicit reviewed merge or maintained patch series; never attempt to push to the upstream repository. Document upstream updates and regression results.

## 1. Supported clients and feature parity
iPhone Safari responsive web and installable PWA; desktop web (Windows/macOS/Linux) and desktop packages using upstream Tauri where feasible. Preserve all supported upstream features: sign-in/2FA, chats/groups/channels, threads, search, sending/editing/deleting messages as supported, reactions, notifications, attachments, media, calls where upstream and platform support them, settings, accessibility and synchronization. Inventory feature/platform gaps rather than promising unsupported features. Verify mobile Web Push with a real installed PWA. No dummy functions or silent regressions.

## 2. Connectivity
Use owner-configured authenticated self-hosted gateways, HTTPS/WSS and documented protocol-compatible transports. Keep Telegram protocol handling and encryption correct; do not terminate or export personal session keys unnecessarily. Browser JS cannot construct arbitrary TCP/UDP packets; raw networking belongs in an explicitly authorized server or native transport. Inspect upstream networking paths (including media, files, push and calls), implement explicit connection profiles and route checks, test Safari/mobile and desktop, document protocol and platform limitations. No guarantee of network reachability or invisibility to filtering. Never modify production networking or silently route protected traffic directly. Only test on owner-authorized infrastructure.

## 3. Runtime settings

Required menu: Settings -> Connection -> Gateways. A fresh installation must be configurable without editing source files, rebuilding, or providing credentials to the assistant.

Each local connection profile has:
- Human-readable name, enabled state, priority, primary/reserve role.
- IPv4/IPv6 address or hostname, port, optional server name for TLS verification, and connection mode.
- HTTPS/WSS authenticated application gateway for Safari/PWA and desktop web. Allow SOCKS5, HTTP CONNECT and documented Telegram-compatible proxy modes only on platforms or authorized gateway components that actually implement them. Display platform availability honestly. A browser cannot directly use a raw TCP/UDP proxy API.
- Authentication type and applicable local credential reference. Passwords, keys and tokens must not be sent to the assistant, committed to Git, included in public JS bundles, logs or plaintext exports. Native desktop uses OS secure storage where supported; server-only credentials remain in an isolated protected store. Do not treat frontend-visible information as secret.
- Routing scope: Telegram traffic, authorized professional backend and browser/panel access are separate routes. A gateway setting for the messenger does not automatically configure the external Safari browser. Do not expose a generic private-network proxy.
- Connection timeout, explicit test, current connection status, last check and useful redacted error. Tests must verify the actual selected protocol and destination, not merely TCP reachability.
- Manual selection, editing, reordering, enabling/disabling and deleting profiles. Encrypted local export/import if implemented; no secret telemetry.

### Automatic selection and failover
Implement a deterministic connection manager independent of the assistant. The owner enters multiple authorized LAN and WAN endpoints and chooses automatic or manual mode. On startup, network changes, resume and connection failure, check enabled profiles with bounded timeouts and concurrency. Check protocol handshake, TLS identity and authorized end-to-end service health, not just ping. Select a healthy route by user priority and measured latency; prefer an authorized local route when actually reachable, not merely because the device uses Wi-Fi. Keep a working session stable; require repeated failures before switching and a recovery cooldown to avoid flapping. Retain the last known working route as a candidate, not proof of health. Reconnect and synchronize missed messages using upstream semantics; never blindly repeat a write whose result is unknown. All failed: display offline status, retry with bounded exponential backoff; no unconfigured direct fallback for protected routes. Permit manual override. Persist settings locally and expose redacted status, selected profile, latency and last check. On iOS PWA, do not promise continuous background checks while Safari is suspended; recheck on resume. The initial PWA origin must itself be reachable. Separate public source from deployment configuration. Include synthetic tests for LAN/WAN switching, failure of primary, all unavailable, TLS failure, invalid credentials, network changes, and recovery without duplicate sends.

## 4. Optional professional workspace
Generic ticket/asset adapters; complete paginated conversation history, attachments and metadata; safe diagnostics, search by authorized asset identifiers, templates, queues, assignments, routing, private notes, schedules and vacation exceptions. Preserve the normal messaging UI. Offer local preview and explicit sharing of permitted asset fields to selected recipients. Do not expose private business rules or production details in this public project. Operator-specific rules and credentials are configured separately, outside git. External service adapter defaults to read-only. Actions requiring operator rights are executed only by a separately authorized, isolated deterministic module. No destructive service operations. No unrestricted URL/command proxy.

## 5. Optional assistant
Use approved sources, full relevant history and verified diagnostics. Assistant generates drafts only, with source references and freshness checks; must not receive personal credentials or invoke write tools. Keep manual workflow functional when assistant fails. Observe Telegram API terms and company data rules; no chat content AI processing or training unless explicitly permitted. Start with synthetic data. Keep assistant and business knowledge outside the public source tree.

## 6. Tests and delivery
Baseline build, upstream tests, desktop/iPhone responsiveness, sign-in test with owner-controlled test account only, message and attachment round-trip, reconnection, offline behavior, notification checks, security/secret scans, authorization isolation, no production writes, assistant-disabled manual workflows. Document supported/unsupported features and actual results. Do not expose a server or deploy without approval.
