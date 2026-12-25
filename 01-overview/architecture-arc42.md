# Architecture Blueprint (arc42 §01–§12)

> Standard: **arc42 / ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`** | Note: §07 describes conceptual topology only (no live deploy commands).

## Table of Contents

- [01. Introduction and Goals (arc42 §01)](#01-introduction-and-goals)
- [02. Architecture Constraints (arc42 §02)](#02-constraints)
- [03. Context and Scope (arc42 §03)](#03-context-and-scope)
- [04. Solution Strategy (arc42 §04)](#04-solution-strategy)
- [05. Building Block View (arc42 §05)](#05-building-block-view)
- [06. Runtime View (arc42 §06)](#06-runtime-view)
- [07. Conceptual Deployment Topology (arc42 §07)](#07-deployment-topology)
- [08. Cross-Cutting Concepts (arc42 §08)](#08-crosscutting-concepts)
- [09. Architecture Decisions Index (arc42 §09)](#09-architecture-decisions)
- [10. Quality Requirements (arc42 §10)](#10-quality-requirements)
- [11. Risks and Technical Debt (arc42 §11)](#11-risks-and-technical-debt)
- [12. Glossary Index (arc42 §12)](#12-glossary-index)

<a id="01-introduction-and-goals"></a>

## 01. Introduction and Goals (arc42 §01)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### 1. System Overview
Zelda System is a multi-account asynchronous automation orchestrator built for Discord's OwO ecosystem. It manages a coordinated fleet of 2 to 100 accounts inside a single host process while maintaining strict network isolation, low memory footprint, deterministic state machines, and a bilingual (`ENG` / `VNM`) web control plane.

### 2. Primary Architectural Goals

| Priority | Quality Goal | Architectural Mechanism |
| :---: | :--- | :--- |
| **1** | **Account Safety & Anti-Correlation** | Per-account proxy isolation (zero real-IP/token leak), Hunt Risk-Zone pacing, Captcha Wave Shield, human-like jitter, and strict HuntBot/Captcha isolation. |
| **2** | **Fleet Reliability & Self-Healing** | Five recovery watchdogs (`Response Gate`, `Queue Stall`, `Lost Command`, `Loop/Memory`, `Reconnect Governor`), atomic persistence, clean exit-`75` session cycling, and selective restart resume. |
| **3** | **Deterministic Multi-Account Coordination** | Thread-safe process-wide coordinators (`BossCoordinator`, `QuestCoordinator`) enforcing guild boundaries, turn ordering, send-confirmed handshakes, and channel-scoped `429` backoff. |
| **4** | **Maintainable Configuration & Low Footprint** | Two-tier config (`USER_DEFAULTS` vs internal core tuning), sparse per-account overrides, shared CPU ONNX inference session, batched SQLite WAL writer, and dependency-injected web blueprints. |
| **5** | **Cross-Platform Parity** | Identical domain logic across Windows desktop, Linux headless server, and Android Termux ARM64 with graceful degradation when the optional ONNX layer is unavailable. |

### 3. Stakeholders

| Role | Concern |
| :--- | :--- |
| **System Author / Owner** | Publish complete, reviewable, re-implementable architectural specifications while keeping the source code private. |
| **Independent Architects / Engineers / AI Builders** | Understand state machines, invariants, data schemas, HTTP/SSE contracts, and edge cases clearly enough to evaluate or independently re-implement the design. |
| **Fleet Operators** | Predictable lifecycle transitions, safe defaults, transparent telemetry, encrypted backups, and zero accidental secret exposure. |
---

<a id="02-constraints"></a>

## 02. Architecture Constraints (arc42 §02)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### 1. Technical Constraints
- **TC-01 (Single-Process Cooperative Concurrency)**: Managed accounts share a host process; blocking synchronous I/O inside any account's event loop starves heartbeat and message dispatch. Heavy I/O (SQLite commits, webhook HTTP delivery, file stats flushing, ONNX inference) MUST be offloaded to dedicated background workers or executors.
- **TC-02 (Platform Environment Variance)**:
  - Windows imposes transient file-locking semantics requiring bounded atomic-replace retries (`4` attempts, `30ms` spacing).
  - Modern Debian/Linux enforces isolated runtime environments and often lacks display servers.
  - Android Termux ARM64 may lack prebuilt ONNX runtime packages.
- **TC-03 (External Protocol Reality)**: OwO mixes plain text replies, rich embeds, Component V2 interactive cards, ephemeral notices (invisible to other accounts), and, for some accounts, boards that arrive only as an image.
- **TC-04 (Discord Rate Limits & Component Expiry)**: Interactive Component V2 buttons expire/disable roughly `600s` after the last click; outbound webhooks and channel interactions face `HTTP 429` (`Retry-After`) penalties.
- **TC-05 (SQLite Single-Writer Concurrency)**: Concurrent multi-loop writes to one SQLite database risk `database is locked` errors unless serialized through a WAL-mode batched writer thread.

### 2. Organizational & Security Constraints
- **OC-01 (Zero-Secret Specification Boundary)**: Public specifications never include live Discord tokens, webhook URLs, password hashes, captcha keys, proxies, real Discord user/channel/guild IDs, personal handles, internal IPs, or real domains. The only public Discord ID permitted in specs is the global public OwO bot ID (`408785106942164992`).
- **OC-02 (Zero-Executable-Code Repository)**: This repository permits declarative prose, diagrams (`strict`), interface/event contracts, and DBML data models only — no source code, binaries, migrations, or deployment runbooks.
- **OC-03 (Licensing)**: Distributed under GNU General Public License v3.0 (see `LICENSE`).
- **OC-04 (Bilingual UX Contract)**: End-user control-plane UI and webhook notifications support Vietnamese (`vi`) and English (`en`); internal specification artifacts remain English for unambiguous tooling and AI consumption.
---

<a id="03-context-and-scope"></a>

## 03. Context and Scope (arc42 §03)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### 1. Business Context

Zelda System sits between human operators (via a local/tunneled web control plane) and external gaming/verification/notification ecosystems. See diagram [`02-diagrams/01-system-context.mmd`](../02-diagrams/01-system-context.mmd).

| External Actor / System | Protocol / Channel (Conceptual) | Data Exchanged | Security Boundary |
| :--- | :--- | :--- | :--- |
| **Operator Browser (Desktop / Mobile)** | HTTP + SSE (control plane) | Auth session, masked account views, settings patches, presets, fleet actions, manual captcha answers, `.zbak` downloads | Authenticated session + RBAC (`admin`/`operator`); raw tokens never returned. |
| **Discord Gateway** | WebSocket over Account Proxy | `MESSAGE_CREATE`, `MESSAGE_UPDATE`, `INTERACTION_CREATE/SUCCESS/FAILURE`, presence/heartbeats | Strictly isolated per account proxy; mass-drop pacing via `ReconnectGovernor`. |
| **Discord REST & CDN** | HTTPS over Account Proxy | Outbound commands, Component V2 button clicks (nonce-tagged), captcha image downloads | Account token confined solely to Discord origin. |
| **OwO Bot (`408785106942164992`)** | Via Discord Gateway/REST | Game replies, quest/checklist boards, HuntBot prompts, Guild Boss cards, drop/cash confirmations | Treated as untrusted external text/media; parsers fail closed on unrecognized layouts. |
| **Captcha Solver Providers (4)** | HTTPS (direct or configured) | Challenge payloads/sitekeys, solution tokens, balance probes (`Captchaly`, `YesCaptcha`, `NopeCHA`, `AntiCaptcha`) | Never receives Discord account tokens; API keys confined to `captcha.toml`. |
| **Discord Webhook Endpoint** | HTTPS POST / multipart | Coalesced `system_startup` and 6 event embed categories (`#0EA5E9`) | Shared `GlobalRateLimiter` (`3 req/s`), `redact_secrets()`, zero raw `{placeholders}`. |
| **Local Host OS Storage** | Filesystem (atomic replace) | Two-tier configs, sparse overrides, runtime JSON ledgers, SQLite WAL history DB, `.zbak` archives | Sensitive files excluded from public distribution; `.zbak` encrypted via `AES-256-GCM`. |

### 2. Technical Scope Boundaries
- **Inside Zelda System**: Fleet launcher, per-account state machines, priority scheduler, cogs, Component V2 parser/interactor, quest engine, coordinators, watchdogs, captcha tier router, webhook sender, batched SQLite writer, encrypted backup engine, and web control plane.
- **Outside Zelda System**: Discord server infrastructure, OwO bot game state and anti-bot enforcement, third-party captcha provider uptime, voting for the bot on listing sites (done by a person), and host OS process supervision/networking.
---

<a id="04-solution-strategy"></a>

## 04. Solution Strategy (arc42 §04)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### Core Architectural Decisions & Rationale

1. **Cooperative Per-Account Loops + Thread-Safe Process Coordinators**: Each account runs an asynchronous client loop for low-latency gateway processing, while cross-account concerns (`BossCoordinator`, `QuestCoordinator`, `WaveShield`, `ReconnectGovernor`, `GlobalRateLimiter`, `SessionCycle`) sit in lock-guarded process-wide singletons. *(See ADR-0001, ADR-0005, ADR-0007.)*
2. **Dedicated Background Writers Over Shared Locks**: High-frequency telemetry and SQLite persistence avoid holding event loops by delegating to:
   - `BatchedSQLiteWorker` (groups up to `200` writes per transaction using savepoints + `WAL` mode). *(See ADR-0006.)*
   - Debounced stats writer thread (`1.5s` coalescing window) with atomic temp-file replacement.
   - Dedicated `WebhookSender` worker sharing a single HTTP session and `GlobalRateLimiter` (`3.0 req/s`).
3. **Text-First Boards**: Read quest and checklist boards from native Component V2 text. When a board arrives only as an image, mark it unreadable, tell the operator, and never claim or reroll on it. Reading images is an optional extension. *(See ADR-0002 and `06-rebuild/extension-points.yaml`.)*
4. **Strict Failure Domain Isolation**:
   - `HuntBot` password failures back off only HuntBot timers — never pausing farming or firing `WaveShield`. *(See ADR-0004.)*
   - Boss channel `429`/slowmode penalties back off only boss channel refreshes — never pausing `hunt`/`battle`. *(See ADR-0005.)*
5. **Two-Tier Configuration + Sparse Overrides + Non-Destructive Preset Overlays**: Keeps user-editable configs compact and prevents internal tuning drift; allows instant switching between `eco`/`farm` strategies without erasing user defaults. *(See ADR-0003.)*
6. **Defense-in-Depth Security & Redaction**: Password hashing (`scrypt`/PBKDF2), constant-time dummy verification, RBAC (`admin`/`operator`), masked API outputs, strict user-tier config allowlist, `redact_secrets()` logging/webhook filter, and `ZBAK1` (`AES-256-GCM`) encrypted backups. *(See ADR-0008.)*
7. **Acyclic Web Platform Composition**: Control-plane feature routes are packaged as a dependency-injected blueprint (`Deps` contract) decoupled from the host web server module.
---

<a id="05-building-block-view"></a>

## 05. Building Block View (arc42 §05)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### Level 1: Top-Level Subsystem Map

See [`02-diagrams/02-container-components.mmd`](../02-diagrams/02-container-components.mmd) for visual containment.

| Logical Layer | Internal Origin (Conceptual) | Primary Responsibility |
| :--- | :--- | :--- |
| **Bootstrap & Entry Layer** | Entry orchestrator, setup wizard, user CLI, web host | Environment verification, platform detection, wave launch, standby mode, dashboard hosting. |
| **Core Orchestration & State (`core/`)** | Bot runtime, fleet coordinators, watchdogs, eco/rest/cycle managers | Command queue, response gate, defaults/presets, session cycle, standby/resume, backup crypto, state persistence. |
| **Domain Feature Cogs (`cogs/`)** | 24 modular game-automation cogs | Discrete OwO mechanics wired to gateway events and the priority scheduler. |
| **Component V2 Adapter (`component_v2_*`)** | Parser & interaction layer | Decodes Discord Component V2 trees (containers, sections, buttons, text displays) and dispatches nonce-tracked clicks. |
| **External Integration Modules (`modules/`)** | Captcha solvers, HuntBot solver, webhook manager, logger, identity/humanizer | Isolates third-party APIs, ONNX inference, webhook transport, and log rotation. |
| **Engines (`*_engines/`)** | Quest engine, setup engine | High-level quest/checklist workflow execution and environment provisioning logic. |
| **Utilities (`utils/`)** | Atomic I/O, SQLite history tracker, proxy manager, captcha config loader, config migrator, quest phrase classifier | Cross-cutting primitives, one-proxy-per-account assignment, migrations, and blackjack/misspell helpers. |
| **Web Platform (`web_platform/` + `dashboard/`)** | Dependency-injected REST/SSE APIs, RBAC auth, UI presets, bilingual templates/assets | Operator control plane, telemetry streaming, preset editor, bulk control, system inspection, and `.zbak` export. |

### Level 2: Key Module Responsibilities

#### 2.1. Core Layer (`core/`)
| Component | Key Responsibility |
| :--- | :--- |
| **Bot Runtime** | Manages per-account gateway lifecycle, priority command queue, cog registry, pause-reason sets (`captcha`, `manual`, `stopped`, `wave_hold`, `deepsleep`), and response routing. |
| **State Store** | Thread-safe in-memory `account_stats` (`cash`/`current_cash`/`balance` resolution), debounced background JSON writer (`1.5s`), graceful flush on exit. |
| **Defaults & Presets** | Two-tier schema separation (`USER_DEFAULTS` vs internal advanced tuning); read-only built-in preset overlays of three kinds: farm, eco, and automatic eco/farm switching. |
| **BossCoordinator** | Thread-safe shared boss channel turn planner: `fight_order()`, `pending_turns()`, confirm-button picker, one stale-card refresh at a time, fleet-wide `404` eviction, and channel-scoped `429` backoff. |
| **QuestCoordinator** | Cross-loop fleet quest helper resolver enforcing same-guild channel visibility, claim reservations, help freshness, and OwO-level cookie prioritization. |
| **QuestReroll** | 6-layer safety evaluator, `ProgressTracker` (stalled/blocked detection), row-shift protection, daily `quest_rerolls.json` persistence, and post-reroll board resweep. |
| **EcoAutomation & EcoDay** | Persisted `eco <-> farm` phase tracker (`anti-flap 1800s`), gem counting, box threshold transitions. |
| **DropQuota & GemDormancy** | Daily `3/3` lootbox & weapon crate quota tracker; suspension of risky commands when primary gems + boxes are depleted. |
| **HuntCounter & ResetGuard** | Daily Pacific hunt count tracker driving 5-tier Risk-Zone slowdown multipliers (`1.5x` to `3.0x`). |
| **BattleFriend** | Send-confirmed (`sent_message_id`) two-account battle handshake state machine. |
| **CaptchaWave / CaptchaRetry / CaptchaStats** | Fleet-wide `WaveShield` (`>=3 / 5m`), retry accounting, and telemetry counters. |
| **DeepSleepManager / RestState** | Synchronized sleep windows keeping gateway connections alive and tracking OwO-day boundaries. |
| **LoopWatchdog / MemoryWatchdog / LostCommand / ReconnectGovernor** | Detects `>5s` loop stalls, tracks RAM + GC freeze, requeues `>300s` dropped commands, and paces fleet IDENTIFY/RESUME (`3s` spacing, mass-drop backoff). |
| **Standby / SessionCycle** | Start-idle gating, `resume_accounts.json` filtering (`is_flagged`), clean shutdown + WAL checkpoint + exit code `75`. |
| **Backup (`crypto`, `snapshot`)** | `ZBAK1` `PBKDF2-HMAC-SHA256` + `AES-256-GCM` atomic archive encryption/decryption and config/data snapshot assembly. |
| **GlobalRateLimiter** | Process-wide thread-safe single-token bucket (`3.0 req/s`). |
| **TargetFilter / ReplyFallback / GatewayOptions** | Strict message author/guild filtering, reply-reference resolution (including `BEEP BOOP` HuntBot replies), and gateway cache sizing (`max_messages=100`). |

#### 2.2. Domain Cogs (`cogs/`)
`auto_open`, `boss`, `c_p` (pray/curse), `channelswitch`, `control`, `cookie`, `cooldown_manager`, `daily`, `gambling`, `gems`, `giveaway`, `grinding`, `huntbot`, `level_quotes`, `others`, `quest`, `reactionbot`, `response_handler`, `rpp`, `security`, `sell_sac`, `shop`, `team_builder`, `weapon`.

#### 2.3. Integration & Utility Modules (`modules/`, `utils/`)
- **Captcha Stack**: `captcha_solver` (local ONNX shared CPU session), `tiered_solver` (`Captchaly → YesCaptcha → NopeCHA → AntiCaptcha`), `web_solver`, `huntbot_solver` + `huntbot_manager`, and 4 provider adapters (`modules/services/*`).
- **Webhook & Logging Stack**: `webhook_manager` (`WebhookSender`, `GlobalRateLimiter`, template sanitizer), `file_logger` (rotating JSONL/text session logs, asyncio exception handler), `zelda_logs` (redaction).
- **Identity & Humanization**: `identity`, `zelda_human` (typing rhythm, human breaks), `utils/misspell.py`.
- **Persistence & Proxy**: `utils/history_tracker.py` (`BatchedSQLiteWorker`), `utils/atomic_io.py`, `utils/proxy_manager.py` (one proxy per account, fail closed, health data kept separately), `utils/config_migrator.py`, `utils/captcha_config.py`.
- **Quest Text**: `utils/quest_types.py` (phrase normalisation and quest classification).

#### 2.4. Web Control Plane (`web_platform/`, `dashboard/`)
- `auth` (schema v2 `auth.json`, RBAC, login limiter), `security` (CSRF/header/redaction helpers), `config_ops` (validated atomic settings writes + backup snapshots), `ui_presets` + `custom_presets`, `discord_check` (token format & sliding-window probe limiter), `system_inspector` (read-only host diagnostics), `log_rotation`, `backup_job`, `captcha_link`, `runtime` (fleet lifecycle adapter), `web_routes` (dependency-injected Blueprint), `health_rules`, and bilingual responsive SPA assets (`ENG`/`VNM`, dark/light, mobile `<= 900px`).
---

<a id="06-runtime-view"></a>

## 06. Runtime View (arc42 §06)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

This section describes the primary runtime scenarios and interaction flows. Corresponding strict Mermaid diagrams live in [`02-diagrams/`](../02-diagrams/).

### Scenario 1: Fleet Startup & Wave Launch
1. Bootstrap validates environment integrity, initializes the rotating session logger, and installs the global asyncio exception handler.
2. Startup inspects `data/resume_accounts.json` (if present, age `<= 600s` with `60s` clock-skew allowance) or `multi_account.start_idle` to determine standby vs immediate activation.
3. Proxy list loads from `config/proxies.txt` with health state `data/proxy_state.json`; captcha providers load `config/captcha.toml` and run resilient balance probes (`auth`, `network`, `no_credits`).
4. `begin_fleet_startup()` arms the coalesced `system_startup` webhook gate (`all_ready_event`).
5. Accounts launch in waves (default `wave_size: 10`), staggered `1.5–3.5s` per account and `3.0–6.0s` per wave, passing gateway `IDENTIFY`/`RESUME` through `ReconnectGovernor`.
6. Once ready, `mark_fleet_ready()` releases the single coalesced `system_startup` webhook summary.

### Scenario 2: Quest & Checklist Sweep + Smart Reroll
See [`02-diagrams/03-quest-and-reroll-flow.mmd`](../02-diagrams/03-quest-and-reroll-flow.mmd).
1. Account enters sweep across `Quests` → `Daily` → `Weekly` tabs using the configured prefix.
2. The board is read from Component V2 text (descriptions, progress bars `▰`/`▱`, `x/y` counts, rewards). A board that has no readable text is marked unreadable: no claim, no reroll, one notice to the operator.
3. Finished slots trigger Component V2 claim actions (`quests:claim`, `checklist:claim`, `weeklychecklist:claim`); board updates re-verify completion before recording done state.
4. Peer-dependent quests register requests in `QuestCoordinator`, which selects a sibling sharing the same guild channel (`cookie` prioritizes highest OwO level; `battle_friend` waits for `sent_message_id` before clicking `Accept`).
5. Unsolvable/blocked/stalled slots pass through the 6-layer Auto-Reroll Guard (`BR-12`) or operator manual slot reroll via the dashboard, followed by a `6s` post-reroll resweep.

### Scenario 3: Shared-Channel Guild Boss Coordination
See [`02-diagrams/04-boss-coordinator-state.mmd`](../02-diagrams/04-boss-coordinator-state.mmd).
1. Upon observing a boss card in a guild passing `guild_mode` (`"all"` or `"specific"`), `BossCoordinator` constructs a `_BossPlan` ordered by `fight_order()` (quest holders first in a tight burst, then the other accounts from highest level, with a longer random gap).
2. Each account inspects `pending_turns(battle_id, now)` (thread-safe across both `"first"` turns and `"extra"` ticket turns, each with a grace window).
3. Non-disabled `Fight!`/`Confirm` buttons are clicked with a tracking nonce; success validates against gateway `INTERACTION_CREATE`/`SUCCESS`/`FAILURE` or `MESSAGE_UPDATE`.
4. Ephemeral out-of-ticket notices mark the account cooling down until `no_ticket_cooldown_seconds` / Pacific reset without blocking teammates; `already_fought_reply` calls `turn_done()`.
5. If a card exceeds `600s` without clicks, one account acquires `claim_channel_refresh()` (per-channel cooldown plus an in-flight guard) to refresh it. HTTP `404`/`10008` evicts the message fleet-wide; `429` imposes a backoff on that channel only.

### Scenario 4: HuntBot Cycle (`ah` / `huntbot`)
See [`02-diagrams/05-huntbot-state-machine.mmd`](../02-diagrams/05-huntbot-state-machine.mmd).
1. Scheduler triggers HuntBot; `trigger_action()` checks `cooldown_until` first, then `_next_run_at`, falling back to `DEFAULT_CHECK_INTERVAL (900s)` only when both have expired.
2. OwO replies either:
   - `"I AM BACK WITH..."` → schedules short restart (`20s`).
   - Remaining time / `<t:...:R>` → parses exact seconds and sets `cooldown_until` + `is_busy = False`.
   - Password prompt (`BEEP BOOP`, including Discord reply messages) → routes strictly to `huntbot_solver`, submits answer, schedules `CONFIRM_RECHECK_DELAY (120s)`.
   - Missing duration → schedules `STATUS_PROBE_DELAY (60s)`.
   - Insufficient cowoncy / invalid amount → backs off HuntBot schedule only.
3. At no point does HuntBot invoke security captcha pause or `WaveShield`.

### Scenario 5: Security Captcha & Wave Shield
See [`02-diagrams/06-captcha-and-wave-shield.mmd`](../02-diagrams/06-captcha-and-wave-shield.mmd).
1. Bot-suspicion captcha triggers `bot.pause("captcha")`, fires a `CRITICAL` webhook alert (redacted), and invokes `WaveShield.note_captcha(account_id)`.
2. Local shared-session ONNX attempts letterword captchas first; web hCaptcha challenges iterate `Captchaly → YesCaptcha → NopeCHA → AntiCaptcha` with resilient balance gating. Unresolved challenges remain queued for manual operator resolution in the control plane (`/api/captcha/current`, `/api/captcha/submit`).
3. If `>= 3` distinct accounts record captcha within `300s`, `WaveShield` places non-flagged active siblings into `wave_hold` for randomized `20–40m`, releasing each staggered across an additional `10m`.

### Scenario 6: Eco Automation & Gem Dormancy
See [`02-diagrams/07-eco-gem-dormancy-state.mmd`](../02-diagrams/07-eco-gem-dormancy-state.mmd).
1. Accounts running `eco_farm_auto*` evaluate `decide()` outside the `1800s` anti-flap window.
2. Dropping `lootboxes >= threshold` flips `eco -> farm`; exhausting any primary gem AND reaching `0` boxes flips `farm -> eco`.
3. Independently, when `gem_dormancy_enabled` is true and primary gems + boxes are empty, `GemDormancy` pauses risky farm/gamble commands until restock or next `America/Los_Angeles` midnight while keeping safe maintenance commands running.

### Scenario 7: Session Cycle & Clean Exit-`75` Restart
See [`02-diagrams/08-session-cycle-and-restart.mmd`](../02-diagrams/08-session-cycle-and-restart.mmd).
1. After `after_minutes` of runtime, `SessionCycle` transitions `armed -> resting` for randomized `rest_minutes`.
2. When rest completes (and `restart_after_rest == true`), `standby.persist_for_restart()` writes non-flagged UIDs to `data/resume_accounts.json`.
3. Graceful shutdown closes bot HTTP/gateway sessions, stops `BatchedSQLiteWorker`, executes `PRAGMA wal_checkpoint(TRUNCATE)`, flushes debounced stats/eco/rest/hunt/log writers, and exits with code **`75`** so the external supervisor restarts a fresh process.

### Scenario 8: Manual Vote (optional)
See [`02-diagrams/09-manual-vote-flow.mmd`](../02-diagrams/09-manual-vote-flow.mmd).
1. When an account's vote is due, the control plane shows a reminder.
2. The operator opens the vote page in their own browser, signs in, votes, and marks the vote as done.
3. The system stores the time and plans the next reminder. It never votes by itself.
---

<a id="07-deployment-topology"></a>

## 07. Conceptual Deployment Topology (arc42 §07)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**
>
> **Strict `3-NO` Notice**: This section describes **conceptual execution nodes and trust boundaries only**. Operational setup steps, CLI commands, service manifests, and network addresses are intentionally excluded.

### 1. Execution Node Archetypes

| Node Class | Hardware / OS Profile | Capability Envelope |
| :--- | :--- | :--- |
| **Desktop Workstation** | Windows 10/11 (GUI present) | Full runtime: shared CPU ONNX inference, desktop alerts. |
| **Headless Server / VPS** | Linux / Debian 13 (no GUI) | Full background fleet orchestration, supervisor-managed restart-on-exit-`75`. |
| **Mobile ARM64 Node** | Android Termux (battery & memory constrained) | Isolated virtual runtime inheriting prebuilt native image/crypto/numpy libraries, system wake-lock retention, desktop alerts disabled, optional ONNX runtime (falls back cleanly to external/manual captcha resolution). |

### 2. Conceptual Trust Zones & Outbound Traffic Separation

1. **Operator Access Zone**:
   - The web control plane binds privately to the host loopback or an encrypted private administrative tunnel (never exposed unauthenticated to the public internet).
   - Two conceptual operating modes exist:
     - **Integrated Fleet Mode**: Runs fleet orchestrator and control plane together (conceptual port class: primary control port).
     - **Configuration-Only Mode**: Hosts the control plane without opening Discord gateway sessions (conceptual port class: standalone setup port).
2. **Account Traffic Zone (Isolated Per Identity)**:
   - Each managed account uses its own assigned proxy from `proxies.txt` (one account, at most one proxy). If that proxy is unavailable the account stays stopped.
   - Gateway WebSockets, REST commands, captcha image fetches, and Component V2 clicks traverse exclusively that account's proxy path.
3. **Auxiliary Traffic Zone (Decoupled Services)**:
   - **Captcha Providers**: Invoked strictly with challenge metadata and provider keys — never Discord account tokens.
   - **Discord Webhook Sink**: Single outbound transport worker protected by the process-wide `3 req/s` token bucket.
4. **Local Persistence Zone**:
   - All runtime configs, sparse overrides, JSON state ledgers, SQLite WAL database, rotating session logs, and encrypted `.zbak` backup snapshots reside on local storage under atomic-write discipline.

### 3. Process Supervision Contract (Conceptual)
- The host supervisor distinguishes normal shutdown (`0`), fatal configuration/runtime errors (non-zero, halt for inspection), and intentional **session-cycle clean restart (`75`)**, which triggers a short cooldown (`3–5s`) followed by a fresh process launch that consumes the filtered `resume_accounts.json` snapshot.
---

<a id="08-crosscutting-concepts"></a>

## 08. Cross-Cutting Concepts (arc42 §08)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### 1. Two-Tier Configuration & Sparse Override Model
- **Tier 1 — User Defaults (`global_settings.json`)**: Contains only operator-relevant controls (`core`, `multi_account`, `stealth`, `security`, `webhook`, `reactionBot`, `level_grind`, `utilities`, `gambling`, `eco_automation`, `commands`).
- **Tier 2 — Internal Core Tuning**: Holds non-user-facing thresholds, backoff envelopes, and protocol constants inside core defaults, shielding operators from accidental misconfiguration.
- **Per-Account Sparse Overrides (`<uid>_settings.json`)**: Stores ONLY keys differing from Tier 1 globals. Deleting an override key cleanly reverts that field to global inheritance.
- **API Guard**: Control-plane writes enforce `assert_user_tier`, rejecting unknown or internal keys and storing pre-write snapshots under `config_backups/`.

### 2. Atomic Persistence & File-Lock Resilience
- Every JSON, TOML, and encrypted backup write uses temp-file creation in the destination directory, flush/fsync (where critical), and atomic rename (`os.replace`).
- On platforms with transient open-handle locks (Windows), replacements retry up to `4` times with `30ms` backoff.
- High-frequency telemetry (`account_stats`) coalesces onto a dedicated daemon thread (`STATS_DEBOUNCE_SECONDS = 1.5s`); SQLite mutations serialize through `BatchedSQLiteWorker` (`BATCH_LIMIT = 200`, `POLL_SECONDS = 0.05s`, per-statement `SAVEPOINT`, `WAL` mode, `synchronous=NORMAL`, `busy_timeout=10000ms`).

### 3. Proxy Isolation
- The proxy list holds one `scheme://host:port` entry per line (user name and password optional), with `#` comments.
- One account uses at most one proxy, and all of its traffic goes through it. A configured proxy that is missing or invalid stops the account instead of falling back to the host address.
- Runtime health data is separated into `proxy_state.json` so the operator's `proxies.txt` remains cleanly editable.

### 4. Rate Limiting & Backoff Discipline
- **Global Webhook Limiter**: Thread-safe single-token bucket (`3.0 req/s`, `capacity = 1.0`), respecting Discord `429 Retry-After` and exponential `5xx` backoff.
- **Token Probe Limiter**: Sliding-window rate limiter guarding `/api/accounts/check-token`.
- **Login Limiter**: Per-identifier/IP brute-force protection on authentication endpoints.
- **Boss Channel Backoff**: Scoped strictly per channel; it grows with repeated penalties up to a cap.

### 5. Logging, Redaction & Observability
- Session logs capture structured events categorized by account and subsystem with rotation and an installed global asyncio exception handler.
- All logs, downloadable log bundles (`/api/system/log-bundle`), webhook embeds, and API error payloads pass through secret redaction removing tokens, API keys, webhook paths, and proxy credentials.
- Webhook templates undergo post-render placeholder scanning stripping any unresolved `{token}` substrings.

### 6. Authentication, RBAC & Session Security
- `auth.json` (`schema_version = 2`) stores operator accounts with role `admin` or `operator`, login ID (username `3–64` chars or email `<= 254` chars, case-insensitive), and password hashes (`scrypt` preferred, `pbkdf2:sha256:600000` fallback).
- Unknown-account checks evaluate a cached random `_DUMMY_HASH` to equalize verification latency.
- Placeholder secret keys are rejected or rotated at bootstrap.

### 7. Encrypted Backup Format (`ZBAK1`)
- Fixed binary header (`33` bytes): `MAGIC ("ZBAK1", 5B) | SALT (16B CSPRNG) | NONCE (12B CSPRNG)`.
- Key derivation: `PBKDF2-HMAC-SHA256`, `200,000` iterations, `32`-byte AES key.
- Authenticated encryption: `AES-256-GCM` with `associated_data = header` and `16`-byte appended auth tag.
- Wrong password or tampered byte anywhere in header/ciphertext triggers fail-closed `DecryptError` without writing partial plaintext.

### 8. Localization (i18n) & Theme System
- Web UI ships synchronized `en` and `vi` dictionaries across overview, accounts, config, preset editor, proxies, security, users, history, and system inspection views.
- Supports dark/light themes and responsive mobile adaptation (`<= 900px`).

### 9. Dependency-Injected Web Blueprint Architecture
- Feature routes live inside a factory (`create_blueprint(deps)`) accepting callable adapters for auth, config dirs, accounts read/write/mask, fleet manager, settings operations, recent events, live bots, and injectable HTTP client (for deterministic testing), eliminating circular imports with the host server.
---

<a id="09-architecture-decisions"></a>

## 09. Architecture Decisions Index (arc42 §09)

> Standard: **arc42** / **MADR 4.0.0** | Baseline: **Zelda System `Build b421`**

All significant architectural decisions are documented in [`01-overview/decisions.md`](decisions.md) using **MADR 4.0.0** with YAML RACI metadata and explicit rejected alternatives.

| ADR | Title | Status | Key Impact |
| :--- | :--- | :--- | :--- |
| [ADR-0001](decisions.md#adr-0001) | Single-Process Asyncio Multi-Account Orchestration | Accepted | Enables 2–100 accounts on constrained hardware with wave startup and shared singletons. |
| [ADR-0002](decisions.md#adr-0002) | Text-First Quest Boards | Accepted | Exact quest data from Component V2 text; image-only boards fail closed instead of being guessed. |
| [ADR-0003](decisions.md#adr-0003) | Two-Tier Configuration & Sparse Per-Account Overrides | Accepted | Stops config bloat, protects internal constants, and enables non-destructive presets. |
| [ADR-0004](decisions.md#adr-0004) | Strict Isolation Between HuntBot Prompts & Security Captchas | Accepted | Eliminates false `WaveShield` storms and keeps cooldown vs recheck timers cleanly decoupled. |
| [ADR-0005](decisions.md#adr-0005) | Process-Wide Shared-Channel Guild Boss Coordinator | Accepted | Eliminates races, protects quest holders, adds `pending_turns()`, `404` eviction, and `429` backoff. |
| [ADR-0006](decisions.md#adr-0006) | Dedicated Batched SQLite WAL Writer | Accepted | Prevents event-loop blocking and SQLite lock contention across up to 100 accounts. |
| [ADR-0007](decisions.md#adr-0007) | Tiered Captcha Solver & Fleet-Wide Wave Shield | Accepted | Balances local CPU ONNX speed with 4 fallback web providers and coordinated burst dampening. |
| [ADR-0008](decisions.md#adr-0008) | Password-Derived `ZBAK1` (`AES-256-GCM`) Backup Format | Accepted | Provides authenticated, tamper-evident, atomic configuration backup archives. |
---

<a id="10-quality-requirements"></a>

## 10. Quality Requirements (arc42 §10)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

### 1. Quality Tree

```text
Zelda System Quality
├── Safety & Privacy
│   ├── Zero real-IP / token leak via proxy isolation
│   ├── Redacted API, log, and webhook boundaries
│   └── Authenticated encrypted backups (ZBAK1)
├── Reliability & Fault Isolation
│   ├── HuntBot failure != Security captcha pause
│   ├── Boss 429 != Hunt/Battle stall
│   └── Clean exit-75 restart + WAL checkpoint + flagged-UID exclusion
├── Correctness & Determinism
│   ├── Guild-bounded cross-account coordination
│   └── 6-layer quest reroll guard against row shifts & blind clicks
├── Efficiency & Portability
│   ├── Shared CPU ONNX session & batched SQLite writer (<= 200 ops/commit)
│   ├── Debounced stats persistence
│   └── Graceful degradation on headless Linux and ARM64 Termux
└── Operability & UX
    ├── Bilingual (ENG/VNM), responsive mobile (<= 900px) control plane
    └── Non-destructive built-in presets + editable custom presets
```

### 2. Key Quality Scenarios

| ID | Quality Attribute | Stimulus | Expected Architectural Response |
| :--- | :--- | :--- | :--- |
| **QS-01** | Fault Isolation | Three distinct accounts trigger bot-suspicion captcha within `4` minutes. | `WaveShield` pauses non-flagged active siblings (`wave_hold`) for `20–40m`, then resumes staggered over `10m`; HuntBot password prompts never contribute to this counter. |
| **QS-02** | Reliability | A boss card is deleted externally and returns HTTP `404` (`10008`). | `BossCoordinator.evict_message()` marks plan `over=True` and remembers the message ID so sibling accounts skip redundant failed clicks. |
| **QS-03** | Correctness | HuntBot returns `"I AM BACK WITH ..."` followed immediately by a scheduler `trigger_action()`. | `_next_run_at` (`20s` restart delay) is preserved instead of resetting to `900s` or locking `is_busy = True`. |
| **QS-04** | Correctness | An account has an unclaimed completed quest above an unsolvable quest slot. | Auto-Reroll Guard layer 5 blocks reroll to prevent button index row-shift errors until the completed slot is claimed. |
| **QS-05** | Security | An `operator` or anonymous client requests `/api/accounts/list` or `/api/system/log-bundle`. | Anonymous requests receive HTTP `401`; authorized responses return masked previews and redacted logs with zero raw tokens, proxy credentials, or API keys. |
| **QS-06** | Durability | Session cycle completes rest and triggers exit `75` while `150` SQLite telemetry writes are queued. | `shutdown_workers()` drains queued batches, executes `PRAGMA wal_checkpoint(TRUNCATE)`, writes non-flagged UIDs to `resume_accounts.json`, and exits `75`. |
| **QS-07** | Tamper Resistance | A single byte in a `.zbak` header or ciphertext is flipped before decryption. | `AES-256-GCM` tag verification fails closed (`DecryptError`); zero plaintext bytes are written to destination. |
---

<a id="11-risks-and-technical-debt"></a>

## 11. Risks and Technical Debt (arc42 §11)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

This register records real architectural risks, external dependencies, and uncalibrated assumptions transparently.

| ID | Risk / Debt | Impact | Mitigation / Status |
| :--- | :--- | :--- | :--- |
| **RD-01** | **Upstream OwO UI / Copy Drift**: OwO regularly changes Component V2 structures, board layouts, ephemeral messages, and button labels. | High | Text extraction that fails closed on unknown layouts, nonce/gateway click confirmation, fail-closed reroll guards, and centralized regex/pattern modules. |
| **RD-02** | **Single-Process Fault Blast Radius**: Running up to 100 accounts in one host process means an unhandled C-extension/ONNX crash or extreme memory spike affects the entire fleet. | High | Shared CPU ONNX session, `MemoryWatchdog` + GC freeze, `LoopWatchdog` (`>5s`), external supervisor restart-on-exit-`75`, and `resume_accounts.json` continuity. |
| **RD-03** | **Monolithic Host Web Module**: A large central web host file handles core dashboard routes while newer routes live in a dependency-injected blueprint (`web_routes`). | Medium | Ongoing modular extraction via `Deps` contract; new endpoints belong in decoupled blueprints. |
| **RD-04** | **Build Label Drift Across Visual Assets**: Showcase artwork embeds `Build b306`, while an internal webhook constant may lag behind the latest packaged release (`b421`). | Low | Explicitly noted in `README.md`; future re-implementations should source the build label from a single generated version metadata file. |
| **RD-05** | **Uncalibrated Heuristics**: `200–400+` Hunt Risk-Zone brackets, `20–40m` WaveShield holds, and `3 req/s` webhook ceiling are practical operational heuristics — not formally guaranteed external SLA bounds. | Medium | Keep all thresholds configurable inside core tuning or user settings and monitor real telemetry when re-implementing. |
| **RD-06** | **Legacy Dual-Key Balance Shape**: `account_stats` retains `cash`, `current_cash`, and `balance` keys simultaneously for backward compatibility (`resolve_account_cash`). | Low | Re-implementations should normalize to a single canonical integer `balance` field with versioned serialization. |
| **RD-07** | **Third-Party Captcha & Platform Availability**: External captcha APIs and Discord gateway policies can change independently of Zelda System. | High | Multi-tier fallback chain, resilient balance probes distinguishing transient network failures from zero credits, and manual operator escalation UI. |
---

<a id="12-glossary-index"></a>

## 12. Glossary Index (arc42 §12)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

The canonical Ubiquitous Language and cross-domain terminology map (covering OwO domain concepts, Zelda System subsystems, storage schemas, and abbreviations) is maintained in:

- [`01-overview/glossary.yaml`](glossary.yaml)

Every term used in this repository follows the definitions established there.
