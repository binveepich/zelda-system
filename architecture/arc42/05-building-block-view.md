# 05. Building Block View (arc42 §05)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## Level 1: Top-Level Subsystem Map

See [`architecture/diagrams/02-container-components.mmd`](../diagrams/02-container-components.mmd) for visual containment.

| Logical Layer | Internal Origin (Conceptual) | Primary Responsibility |
| :--- | :--- | :--- |
| **Bootstrap & Entry Layer** | Entry orchestrator, setup wizard, user CLI, web host | Environment verification, platform detection, wave launch, standby mode, dashboard hosting. |
| **Core Orchestration & State (`core/`)** | Bot runtime, fleet coordinators, watchdogs, eco/rest/cycle managers | Command queue, response gate, defaults/presets, session cycle, standby/resume, backup crypto, state persistence. |
| **Domain Feature Cogs (`cogs/`)** | 25 modular game-automation cogs | Discrete OwO mechanics wired to gateway events and the priority scheduler. |
| **Component V2 Adapter (`component_v2_*`)** | Parser & interaction layer | Decodes Discord Component V2 trees (containers, sections, buttons, text displays) and dispatches nonce-tracked clicks. |
| **External Integration Modules (`modules/`)** | Captcha solvers, HuntBot solver, Top.gg voters, webhook manager, logger, identity/humanizer | Isolates third-party APIs, ONNX inference, HTTP/browser voting, webhook transport, and log rotation. |
| **Engines (`*_engines/`)** | Quest engine, setup engine, portable OCR installer | High-level quest/checklist workflow execution and environment provisioning logic. |
| **Utilities (`utils/`)** | Atomic I/O, SQLite history tracker, proxy manager, captcha config loader, config migrator, OCR extractors | Cross-cutting primitives, 6-format proxy parsing/AutoProtocol, migrations, and blackjack/misspell helpers. |
| **Web Platform (`web_platform/` + `dashboard/`)** | Dependency-injected REST/SSE APIs, RBAC auth, UI presets, bilingual templates/assets | Operator control plane, telemetry streaming, preset editor, bulk control, system inspection, and `.zbak` export. |

## Level 2: Key Module Responsibilities

### 2.1. Core Layer (`core/`)
| Component | Key Responsibility |
| :--- | :--- |
| **Bot Runtime** | Manages per-account gateway lifecycle, priority command queue, cog registry, pause-reason sets (`captcha`, `manual`, `stopped`, `wave_hold`, `deepsleep`), and response routing. |
| **State Store** | Thread-safe in-memory `account_stats` (`cash`/`current_cash`/`balance` resolution), debounced background JSON writer (`1.5s`), graceful flush on exit. |
| **Defaults & Presets** | Two-tier schema separation (`USER_DEFAULTS` vs internal advanced tuning); immutable built-in preset overlays (`farm`, `eco`, `eco_huntbot`, `eco_farm_auto`, `eco_farm_auto_huntbot`). |
| **BossCoordinator** | Thread-safe shared boss channel turn planner, `fight_order()`, `pending_turns()`, confirm-button picker, stale card refresh lock (`300s`), `404` eviction (`3600s`), and `429` backoff (`60–600s`). |
| **QuestCoordinator** | Cross-loop fleet quest helper resolver enforcing same-guild channel visibility, claim TTLs (`120s`), help freshness (`600s`), and OwO-level cookie prioritization. |
| **QuestReroll** | 6-layer safety evaluator, `ProgressTracker` (stalled/blocked detection), row-shift protection, daily `quest_rerolls.json` persistence, and post-reroll board resweep. |
| **EcoAutomation & EcoDay** | Persisted `eco <-> farm` phase tracker (`anti-flap 1800s`), gem counting, box threshold transitions. |
| **DropQuota & GemDormancy** | Daily `3/3` lootbox & weapon crate quota tracker; suspension of risky commands when primary gems + boxes are depleted. |
| **HuntCounter & ResetGuard** | Daily Pacific hunt count tracker driving 5-tier Risk-Zone slowdown multipliers (`1.5x` to `3.0x`). |
| **MoneyFlow** | Daily warehouse transfer planner enforcing level `1..99` limits, reserve balance, randomized timing windows, and SQLite ledger reconciliation. |
| **BattleFriend** | Send-confirmed (`sent_message_id`) two-account battle handshake state machine. |
| **CaptchaWave / CaptchaRetry / CaptchaStats** | Fleet-wide `WaveShield` (`>=3 / 5m`), retry accounting, and telemetry counters. |
| **DeepSleepManager / RestState** | Synchronized sleep windows keeping gateway connections alive and tracking OwO-day boundaries. |
| **LoopWatchdog / MemoryWatchdog / LostCommand / ReconnectGovernor** | Detects `>5s` loop stalls, tracks RAM + GC freeze, requeues `>300s` dropped commands, and paces fleet IDENTIFY/RESUME (`3s` spacing, mass-drop backoff). |
| **Standby / SessionCycle** | Start-idle gating, `resume_accounts.json` filtering (`is_flagged`), clean shutdown + WAL checkpoint + exit code `75`. |
| **Backup (`crypto`, `snapshot`)** | `ZBAK1` `PBKDF2-HMAC-SHA256` + `AES-256-GCM` atomic archive encryption/decryption and config/data snapshot assembly. |
| **GlobalRateLimiter** | Process-wide thread-safe single-token bucket (`3.0 req/s`). |
| **TargetFilter / ReplyFallback / GatewayOptions** | Strict message author/guild filtering, reply-reference resolution (including `BEEP BOOP` HuntBot replies), and gateway cache sizing (`max_messages=100`). |

### 2.2. Domain Cogs (`cogs/`)
`auto_open`, `auto_vote`, `boss`, `c_p` (pray/curse), `channelswitch`, `control`, `cookie`, `cooldown_manager`, `daily`, `gambling`, `gems`, `giveaway`, `grinding`, `huntbot`, `level_quotes`, `others`, `quest`, `reactionbot`, `response_handler`, `rpp`, `security`, `sell_sac`, `shop`, `team_builder`, `weapon`.

### 2.3. Integration & Utility Modules (`modules/`, `utils/`)
- **Captcha Stack**: `captcha_solver` (local ONNX shared CPU session), `tiered_solver` (`Captchaly → YesCaptcha → NopeCHA → AntiCaptcha`), `web_solver`, `huntbot_solver` + `huntbot_manager`, and 4 provider adapters (`modules/services/*`).
- **AutoVote Stack**: `topgg_client` (HTTP backend) and `topgg_browser_voter` (headless browser backend) paced by `utils/vote_pacer.py` and `core/vote_timing.py`.
- **Webhook & Logging Stack**: `webhook_manager` (`WebhookSender`, `GlobalRateLimiter`, template sanitizer), `file_logger` (rotating JSONL/text session logs, asyncio exception handler), `zelda_logs` (redaction).
- **Identity & Humanization**: `identity`, `zelda_human` (typing rhythm, human breaks), `utils/misspell.py`.
- **Persistence & Proxy**: `utils/history_tracker.py` (`BatchedSQLiteWorker`), `utils/atomic_io.py`, `utils/proxy_manager.py` (6-format parser + `AutoProtocol`: `socks5 → http → socks4` + health state split), `utils/config_migrator.py`, `utils/captcha_config.py`.
- **OCR Extractors**: `utils/quest_ocr/` (`get_quest_details`, `local_ocr`, `quest_types`).

### 2.4. Web Control Plane (`web_platform/`, `dashboard/`)
- `auth` (schema v2 `auth.json`, RBAC, login limiter), `security` (CSRF/header/redaction helpers), `config_ops` (validated atomic settings writes + backup snapshots), `ui_presets` + `custom_presets` + `seed_presets`, `discord_check` (token format & sliding-window probe limiter), `system_inspector` (read-only host diagnostics), `log_rotation`, `backup_job`, `captcha_link`, `runtime` (fleet lifecycle adapter), `web_routes` (dependency-injected Blueprint), `health_rules`, and bilingual responsive SPA assets (`ENG`/`VNM`, dark/light, mobile `<= 900px`).
