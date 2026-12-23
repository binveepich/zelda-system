# 03. Context and Scope (arc42 §03)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## 1. Business Context

Zelda System sits between human operators (via a local/tunneled web control plane) and external gaming/verification/notification ecosystems. See diagram [`architecture/diagrams/01-system-context.mmd`](../diagrams/01-system-context.mmd).

| External Actor / System | Protocol / Channel (Conceptual) | Data Exchanged | Security Boundary |
| :--- | :--- | :--- | :--- |
| **Operator Browser (Desktop / Mobile)** | HTTP + SSE (control plane) | Auth session, masked account views, settings patches, presets, fleet actions, manual captcha answers, `.zbak` downloads | Authenticated session + RBAC (`admin`/`operator`); raw tokens never returned. |
| **Discord Gateway** | WebSocket over Account Proxy | `MESSAGE_CREATE`, `MESSAGE_UPDATE`, `INTERACTION_CREATE/SUCCESS/FAILURE`, presence/heartbeats | Strictly isolated per account proxy; mass-drop pacing via `ReconnectGovernor`. |
| **Discord REST & CDN** | HTTPS over Account Proxy | Outbound commands, Component V2 button clicks (nonce-tagged), PNG quest/checklist downloads | Account token confined solely to Discord origin; CDN PNGs fetched before tab switch. |
| **OwO Bot (`408785106942164992`)** | Via Discord Gateway/REST | Game replies, quest/checklist boards, HuntBot prompts, Guild Boss cards, drop/cash confirmations | Treated as untrusted external text/media; parsers fail closed on unrecognized layouts. |
| **Captcha Solver Providers (4 + 1)** | HTTPS (direct or configured) | Challenge payloads/sitekeys, solution tokens, balance probes (`Captchaly`, `YesCaptcha`, `NopeCHA`, `AntiCaptcha`; `CapSolver` for Turnstile) | Never receives Discord account tokens; API keys confined to `captcha.toml`. |
| **Top.gg Voting Platform** | HTTPS (`curl_cffi`-class HTTP or headless browser) via random proxy pool | Vote session state, Turnstile challenge, vote submission, `next_vote_at` schedule | Decoupled from farm queue and account-dedicated proxy; falls back to direct egress if pool empty. |
| **Discord Webhook Endpoint** | HTTPS POST / multipart | Coalesced `system_startup` and 7 event embed categories (`#0EA5E9`) | Shared `GlobalRateLimiter` (`3 req/s`), `redact_secrets()`, zero raw `{placeholders}`. |
| **Local Host OS Storage** | Filesystem (atomic replace) | Two-tier configs, sparse overrides, runtime JSON ledgers, SQLite WAL history DB, ephemeral OCR staging, `.zbak` archives | Sensitive files excluded from public distribution; `.zbak` encrypted via `AES-256-GCM`. |

## 2. Technical Scope Boundaries
- **Inside Zelda System**: Fleet launcher, per-account state machines, priority scheduler, cogs, Component V2 parser/interactor, OCR pipeline, coordinators, watchdogs, captcha tier router, webhook sender, batched SQLite writer, encrypted backup engine, and web control plane.
- **Outside Zelda System**: Discord server infrastructure, OwO bot game state and anti-bot enforcement, third-party captcha provider uptime, Top.gg anti-abuse changes, and host OS process supervision/networking.
