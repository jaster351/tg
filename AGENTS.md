# Mandatory development rules

This repository is PUBLIC. Never commit or publish credentials, API tokens, cookies, session/authentication material, real server addresses, proxy configuration, employee data, customer information, real chats, tickets, screenshots, internal rules, or production logs. This applies to every branch, issue, PR, artifact and commit history. Use synthetic fixtures only. Do not read local secret files for development; the owner configures the installed product. Review staged diffs and secret scanning before every commit/push; .gitignore alone is not protection.

Preserve all supported upstream Telegram Web A functions. Implement additional features in isolated modules; never replace the messenger with a bot-only interface. Maintain an upstream compatibility baseline and regression tests. iPhone Safari/PWA and desktop browser are required, plus desktop packaging based on upstream Tauri if buildable.

A separate runtime settings UI must configure connection profiles, gateways, and integrations without rebuilding; sensitive credentials remain in platform-appropriate secure storage, never in public JS bundles or logs. Do not claim frontend-visible values are confidential. No universal server-side proxy, arbitrary URL fetching or unrestricted command execution. Use authenticated, narrowly scoped interfaces and authorized destinations. Maintain TLS validation; no automatic direct fallback for configured private routes.

The assistant is optional and has read-only scoped access; no user credentials or authority to send messages, change services, or bypass permission checks. Manual operation continues without the assistant. Explicit user confirmation for allowed writes; prohibited destructive service operations are absent from UI and API. Do not send real data to AI systems or use Telegram content for AI processing/training unless applicable terms and permissions allow it.

Never deploy, open network ports, alter firewall/proxy/service configuration or test against production without owner approval. Do not claim working functionality without evidence. Report actual tests, failures, and next steps. Keep the upstream license and attribution.
