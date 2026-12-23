# Requirements Specification (ISO/IEC/IEEE 29148:2018)

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`** | Mode: `PURE-ARCHITECTURE` (0 executable code)

## Table of Contents

- [01. Software Requirements Specification (SRS) Overview](#01-srs-overview)
- [02. Functional Requirements](#02-functional-requirements)
- [03. Non-Functional Requirements (NFR)](#03-non-functional-requirements)
- [04. Business Rules and Domain Invariants](#04-business-rules-and-invariants)

<a id="01-srs-overview"></a>

## 01. Software Requirements Specification (SRS) Overview

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`** | Track: `PURE-ARCHITECTURE`

### 1. Purpose and Scope

Zelda System is a non-blocking, asynchronous multi-account automation orchestrator for Discord's OwO game ecosystem. It coordinates a fleet of 2 to 100 Discord accounts with isolated network identities, automated game-loop scheduling, cross-account quest and boss coordination, OCR-assisted checklist extraction, tiered captcha resolution, SQLite-backed economic ledgers, encrypted backup archiving, and a bilingual (`ENG` / `VNM`) web control plane.

#### In Scope
- Multi-account fleet lifecycle: wave startup, standby gating, selective restart recovery, and session cycling.
- Core game automation modules: hunting, battling, prayer/curse, cookies, dailies, checklists, quests, HuntBot, guild boss fights, gambling, weapon economy, shop purchases, team optimization, lootbox/crate opening, giveaways, and group level chat.
- Cross-account coordination without violating guild boundaries or spamming shared channels.
- Hybrid Component V2 text parsing and disk-staged two-pass OCR for quest and checklist boards.
- Layered anti-detection, Hunt Risk-Zone pacing, Captcha Wave Shield, and five automated recovery watchdogs.
- Zero-leak per-account proxy isolation and randomized proxy-pool routing for Top.gg AutoVote.
- Multi-user web control plane with RBAC, live SSE telemetry, preset management, and encrypted backup export.

#### Out of Scope (for this public specification repository)
- Commercial implementation source code, runtime binaries, trained ONNX weights, and test suites.
- Deployment scripts, service manifests, tunnel configurations, live endpoints, and operational runbooks.
- Live credentials, tokens, proxy lists, captcha provider keys, and real Discord identifiers.

### 2. Stakeholders and Actors

| Actor | Type | Responsibilities / Interactions |
| :--- | :--- | :--- |
| **Fleet Operator (`admin` / `operator`)** | Human | Configures accounts, proxies, presets, and captcha providers; monitors telemetry; manually rerolls quests or resolves escalated captchas; exports encrypted backups (`admin`). |
| **Primary Bot Account** | Managed Identity | Executes scheduled OwO commands, participates in quests/bosses, reports balances and events, maintains an isolated proxy path. |
| **Peer / Alt Account** | Managed Identity | Assists sibling accounts in shared channels for `action_receive`, `pray`, `curse`, `cookie`, and `battle_friend` handshakes; participates in Guild Boss turn bursts. |
| **Warehouse Account** | Target Identity | Receives scheduled surplus Cowoncy transfers subject to OwO daily level-tiered limits and SQLite ledger reconciliation. |
| **Discord Gateway & REST** | External System | Delivers real-time message/interaction events (`MESSAGE_CREATE`, `MESSAGE_UPDATE`, `INTERACTION_*`) and executes outbound messages and Component V2 clicks. |
| **OwO Bot (`408785106942164992`)** | External System | Public game engine emitting text replies, embeds, Component V2 interactive cards, ephemeral ticket notices, and PNG quest/checklist boards. |
| **Captcha Solving Providers** | External Systems | Third-party APIs (`Captchaly`, `YesCaptcha`, `NopeCHA`, `AntiCaptcha`, `CapSolver`) invoked strictly in tiered fallback order after or alongside local ONNX evaluation. |
| **Top.gg Voting Surface** | External System | External voting platform targeted asynchronously via lightweight HTTP or headless browser backends outside the main farm command queue. |
| **Discord Webhook Sink** | External System | Receives rate-limited, redacted, sky-blue (`#0EA5E9`) alert embeds and startup summaries. |

### 3. Operating Environments

The specification targets three distinct runtime environment classes without altering domain logic:
1. **Desktop Workstation (`Windows 10/11`)**: Full local capabilities including portable OCR engine provisioning, optional headless browser voting, and local desktop notifications.
2. **Headless Server (`Linux / Debian 13 CLI`)**: Long-running non-GUI execution with strict virtual-environment isolation, system OCR packages, and memory-gated optional browser voting (`>= 1800 MB` RAM heuristic).
3. **Mobile ARM64 (`Android Termux`)**: Constrained-memory execution requiring wake-lock lifecycle management, pure-HTTP voting mode, disabled desktop notifications, and optional prebuilt ONNX runtime availability.

### 4. Assumptions and Dependencies

- Each managed account holds a valid Discord credential provisioned privately outside version control.
- Shared-channel coordination features (`quest`, `cookie`, `boss`, `group_chat`) assume participating accounts share visibility of the configured guild channel.
- OwO daily resets follow the `America/Los_Angeles` timezone boundary (`00:00` Pacific Time).
- All outbound traffic to Discord, OwO image CDN, or Top.gg respects the configured proxy routing policy.
- External services may enforce rate limits (`HTTP 429`), ephemeral rejections, or format migrations; all parsers and schedulers fail closed rather than issuing blind destructive actions.

### 5. Provenance and Confidence Notation

Specifications in this repository label key details using:
- **Observed**: Directly verified against the internal `Build b421` implementation.
- **Derived**: Formally abstracted from observed constants, schemas, and state transitions.
- **Unknown / Uncalibrated**: Environment-dependent thresholds or live external parameters that an independent re-implementation must calibrate experimentally.
---

<a id="02-functional-requirements"></a>

## 02. Functional Requirements

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`**

### FR-01: Fleet Lifecycle & Session Management
- **FR-01.1 (Wave Launch)**: Launch managed accounts in bounded waves (default `wave_size: 10`), staggering per-account startups (`1.5–3.5s`) and inter-wave pauses (`3.0–6.0s`).
- **FR-01.2 (Standby / Start-Idle)**: Support booting the control plane and gateway connections without dispatching farm commands until an operator activates accounts individually or in bulk.
- **FR-01.3 (Session Cycling)**: When `multi_account.session_cycle.enabled` is active, schedule fleet rest intervals (`rest_minutes: [min, max]`) after `after_minutes` of runtime, persist eligible UIDs to the resume store while excluding captcha-flagged, banned, or fatally stopped accounts, flush all storage workers cleanly, and terminate with restart signal exit code **`75`**.
- **FR-01.4 (Resume Store Freshness)**: Treat persisted restart-resume snapshots as valid only within `MAX_AGE_SECONDS = 600s` (with `CLOCK_SKEW_SECONDS = 60s` tolerance).

### FR-02: Command Scheduling, Farming & Pacing
- **FR-02.1 (Core Prefix Fidelity)**: Preserve configured `core.prefix` verbatim across full and shortform command variants (`oh`, `ob`, `ocl`, `owohunt`, `owobattle`, `owoweapon`, `oboss`, `ah`).
- **FR-02.2 (Non-Blocking Priority Queue)**: Route outbound commands through a per-account priority scheduler with cooldown tracking, jittered typing delays, and human-break intervals (`stealth.human_break`).
- **FR-02.3 (DeepSleep Synchronization)**: Support fleet/account sleep windows (`run_duration_minutes`, `sleep_duration_minutes`, `wake_up_jitter_seconds`) that hold farm dispatches while keeping gateway sessions alive.
- **FR-02.4 (Gambling & Auto-Channel)**: Support bounded `coinflip`, `slots`, and `blackjack` policies (`min_balance`, `max_balance`, `bet_strategy`, `max_bet`) and periodic channel rotation (`utilities.autochannel`).

### FR-03: HuntBot Subsystem (`ah` / `huntbot`)
- **FR-03.1 (Strict Isolation)**: Operate HuntBot completely independently from bot-suspicion security captchas. HuntBot password prompts MUST NOT pause the bot for security captcha or trigger `WaveShield`.
- **FR-03.2 (Schedule Separation)**: Track real OwO cooldown (`cooldown_until`) separately from short recheck/backoff timers (`_next_run_at`) using `DEFAULT_CHECK_INTERVAL = 900s`, `RETURN_RESTART_DELAY = 20s`, `CONFIRM_RECHECK_DELAY = 120s`, and `STATUS_PROBE_DELAY = 60s`.
- **FR-03.3 (Duration Parsing)**: Extract remaining durations from Discord relative timestamps (`<t:UNIX:R>`) or anchored text phrases (`I will be back in ...`, `remaining: ...`) after stripping markdown tokens (`*_~` `` ` ``) and emoji/mention tags.
- **FR-03.4 (Trait Upgrades & Cowoncy Handling)**: Support essence trait upgrade priorities (`efficiency`, `duration`, `cost`, `gain`, `exp`, `radar`) up to `target_duration_lvl`, and back off only HuntBot when cowoncy is insufficient.
- **FR-03.5 (Telemetry Summary)**: Expose `{enabled, running, ready, ready_in_seconds, cooldown_until, next_run_at}` to the control plane without overwriting preserved cooldowns on config reload.

### FR-04: Hybrid Quest, Checklist (`owo cl`) & Smart Auto-Reroll
- **FR-04.1 (Three-Tab Coverage)**: Sweep `Quests`, `Daily`, and `Weekly` tabs sequentially and trigger Component V2 claim actions (`quests:claim`, `checklist:claim`, `weeklychecklist:claim`).
- **FR-04.2 (Hybrid Detection)**: Auto-select per account/tab between Component V2 multiline text parsing (`v2_text` using progress bars `▰`/`▱`) and disk-staged two-pass OCR (PNG fetched through the account proxy, upscaled `3x`, Pass 1 `--psm 4` for descriptions, Pass 2 `--psm 11` for `x/y` progress).
- **FR-04.3 (Cross-Account Quest Coordination)**: Resolve accessible shared help channels strictly within the same Discord guild for `action_send`/`action_receive`, `pray`/`pray_by`, `curse`/`curse_by`, `cookie`/`cookie_by`, and `battle_friend` handshakes.
- **FR-04.4 (Send-Confirmed Battle Handshake)**: Confirm message delivery (`sent_message_id`) before instructing peer accounts to click `Accept` on `battle_friend` challenges.
- **FR-04.5 (Cookie Prioritization)**: Align daily cookie resets to `00:00 America/Los_Angeles`, hold initial post-reset buffer (`10m` design policy), and prioritize eligible recipients by highest known OwO level.
- **FR-04.6 (Smart Auto-Reroll & Manual Slot Reroll)**: Classify quests (`unknown`, `unsolvable`, `config_disabled`, `peer_dependent`, self-solvable, passive drops), enforce 6 safety guards (see `04-business-rules-and-invariants.md`), persist daily reroll traces (`quest_rerolls.json`), and expose per-slot manual reroll via the web control plane with confirmation modals.

### FR-05: Guild Boss Fleet Coordinator
- **FR-05.1 (Deterministic Turn Ordering)**: Order accounts holding an active Boss Quest first (spacing `0.3–1.0s`, plus extra ticket prompt confirmation), followed by non-quest accounts sorted by OwO level descending (spacing `1.0–3.0s`).
- **FR-05.2 (Pending Turn Tracking)**: Maintain thread-safe `pending_turns(battle_id, now)` covering both `"first"` turns and `"extra"` ticket grace windows (`TURN_GRACE_SECONDS = 30s`, `EXTRA_AFTER_FIRST_SECONDS = 5s`).
- **FR-05.3 (Card Verification & Ephemeral Ticket Handling)**: Identify `Fight!` / `Confirm` buttons via explicit label/style rules (never clicking `Inspect` or `Leaderboard`), confirm clicks via nonce and gateway events, detect ephemeral out-of-tickets messages, and apply per-guild filtering (`guild_mode: "all" | "specific"`).
- **FR-05.4 (Stale Card Refresh & 429 Backoff)**: Detect cards older than `STALE_CARD_SECONDS = 600s`, coordinate at most one refresh per channel per `CHANNEL_REFRESH_COOLDOWN_SECONDS = 300s` with an in-flight lock (`30s`), evict deleted/HTTP `404` (`10008`) messages fleet-wide (`TTL 3600s`), and apply scaled per-channel `429`/slowmode backoff (`60–600s`) without blocking `hunt`/`battle`.

### FR-06: Eco Automation, Drop Quota & Gem Dormancy
- **FR-06.1 (Non-Destructive Presets)**: Support `custom`, `farm`, `eco`, `eco_huntbot`, `eco_farm_auto`, and `eco_farm_auto_huntbot` overlays without mutating underlying user preferences irreversibly.
- **FR-06.2 (Auto Phase Switching)**: Switch `eco -> farm` when tracked lootboxes `>= lootbox_threshold` (default `100`), and `farm -> eco` when any primary gem kind (`huntGem`, `empoweredGem`, `luckyGem`) hits `0` AND remaining lootboxes hit `0`, guarded by `ANTI_FLAP_SECONDS = 1800s`.
- **FR-06.3 (Daily Drop Quota)**: Track daily `lootbox` (`050`) and `crate` (`100`) drops per account up to `DAILY_LIMIT = 3` aligned to `America/Los_Angeles` midnight, deduplicated by message ID (`maxlen=500`).
- **FR-06.4 (Gem Dormancy)**: When `eco_automation.gem_dormancy_enabled` is true and primary gems plus boxes are exhausted, suspend risky farm/gamble commands until restock or next OwO reset while keeping allowlisted safe commands active (`daily`, `captcha`, `quest`, `checklist`, `cookie`, `inv`, `check_balance`, `auto_vote`, `boss`, `bf_*`, `level_quotes`).

### FR-07: Security, Captcha Solving & Recovery Watchdogs
- **FR-07.1 (Multi-Tier Captcha Resolution)**: Attempt configured web solver tiers in deterministic order (`Captchaly` → `YesCaptcha` → `NopeCHA` → `AntiCaptcha`) with resilient balance probes (`auth`, `network`, `no_credits`) alongside a shared-session local ONNX solver for letterword image captchas.
- **FR-07.2 (Captcha Wave Shield)**: Record distinct captcha-hit accounts within `WAVE_WINDOW_SECONDS = 300s`. Once `>= WAVE_ACCOUNTS (3)` distinct accounts hit captcha, place non-flagged active siblings in `wave_hold` for randomized `20–40m`, then stagger releases over `10m`.
- **FR-07.3 (Hunt Risk-Zone Pacing)**: Track daily OwO hunt count with graduated slowdown multipliers (`200+` → `1.5x`, `250+` → `2.0x`, `300+` → `2.25x`, `350+` → `2.5x`, `400+` → `3.0x`) and rest windows that preserve essential quest/daily lanes.
- **FR-07.4 (Watchdog Suite)**: Provide five automated recovery guards: Response Gate (`12s` wait, bounded retry), Queue Stall Recovery (`>90s` pending clear), Lost Command Detector (`>300s` missed cycle requeue), Async Loop / Memory Watchdog (`>5s` event-loop block detection & GC freeze), and Reconnect Governor (`3s` fleet spacing, mass-drop `>=10 / 5s` backoff `30–120s`).

### FR-08: Economy, Warehouse Money Flow & AutoVote
- **FR-08.1 (Weapon Economy & Team Builder B2)**: Guard favorited and team-assigned weapons against accidental sell/dismantle; support purchasing Weapon Crate (`#100`) using `40` Weapon Shards independently of Cowoncy checks; rank pets and weapons for Team Builder templates.
- **FR-08.2 (Warehouse Money Flow)**: Schedule randomized surplus Cowoncy transfers inside the OwO Pacific day window (`window_after_minutes` to `window_before_minutes`), enforce level `1..99` send/receive daily limits, keep a configured `reserve`, record every transfer in SQLite (`money_transfers`, `money_receiver_state`), and suspend a receiver after `DEAD_AFTER_FAILURES = 2` streak failures.
- **FR-08.3 (Decoupled AutoVote Top.gg)**: Run Top.gg voting outside the farm queue using either lightweight `http` mode or headless `browser` mode (`Turnstile` routed through `Captchaly` / `YesCaptcha` / `CapSolver`), with exponential retry backoff (`10m → 20m → 40m → 60m`) and randomized selection from the proxy pool (falling back to direct egress if the pool is empty).

### FR-09: Social Utilities & Webhook Notifications
- **FR-09.1 (Giveaways & Group Level Chat)**: Join eligible giveaways with `join_delay` deduplicated in SQLite (`joined_giveaways`); coordinate natural non-repeating level-grind conversations across configured channels with hourly caps and night slowdown (`00:00–06:00`).
- **FR-09.2 (Unified Webhook Transport)**: Emit 1 mandatory coalesced `system_startup` summary plus 7 configurable event categories (`rare_pet`, `captcha`, `captcha_solved`, `daily`, `boss`, `rare_boxes`, `vote`) with priority lanes (`CRITICAL`, `HIGH`, `LOW`), shared `GlobalRateLimiter` (`3 req/s`), `429 Retry-After` compliance, exponential `5xx` backoff, post-render `{placeholder}` elimination, and automatic secret redaction.

### FR-10: Web Control Plane, Auth, Presets & Encrypted Backups
- **FR-10.1 (RBAC & Login Hardening)**: Authenticate operators via username/email + password (`scrypt` or `pbkdf2:sha256:600000`), constant-time dummy hash check for unknown users, sliding-window rate limiting, and roles (`admin`, `operator`).
- **FR-10.2 (Control Plane API & SSE)**: Expose account management, bulk actions (`MAX_BULK = 200`), sparse per-account settings editing, built-in and custom preset CRUD, proxy pool bulk import/test/assign, captcha config/balance/manual-solve routes, quest fleet inspection and slot reroll, read-only system inspection, redacted log bundles, and live Server-Sent Events (`/api/stream`).
- **FR-10.3 (Encrypted Backups)**: Export password-protected `.zbak` snapshots using `ZBAK1` (`PBKDF2-HMAC-SHA256` 200,000 iterations + `AES-256-GCM`) written atomically.
- **FR-10.4 (Bilingual Responsive UI)**: Render all control-plane surfaces in `ENG` and `VNM` with dark/light theme support and responsive mobile layout (`<= 900px`).
---

<a id="03-non-functional-requirements"></a>

## 03. Non-Functional Requirements (NFR)

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`**

### 1. Concurrency & Performance
- **NFR-P1 (Non-Blocking Event Loops)**: Network I/O, OCR processing, file persistence, SQLite commits, and webhook deliveries MUST NOT block per-account Discord Gateway event loops. SQLite writes run on a dedicated background worker batching up to `BATCH_LIMIT = 200` statements per commit (`POLL_SECONDS = 0.05s`).
- **NFR-P2 (Fleet Scalability)**: Support 2 to 100 concurrent accounts within one host process via wave launch pacing, shared CPU ONNX inference session, single reused webhook HTTP session, and debounced atomic JSON stats persistence (`STATS_DEBOUNCE_SECONDS = 1.5s`).
- **NFR-P3 (Webhook Throughput Ceiling)**: Enforce a process-wide token bucket of `3.0 req/s` (`capacity = 1.0`) across all threads and event loops to prevent Discord webhook storming.
- **NFR-P4 (OCR Isolation)**: Stage temporary PNG files for OCR in an ephemeral staging folder and delete them immediately after parsing to bound disk footprint.

### 2. Security & Privacy
- **NFR-S1 (Zero-Leak Proxy Isolation)**: All account-scoped Gateway, REST, CDN image fetch, and Component V2 interaction requests MUST route exclusively through the assigned account proxy (`SOCKS5`/`SOCKS5H`/`SOCKS4`/`HTTP`/`HTTPS`). Account Discord tokens MUST NEVER be forwarded to third-party domains (`owobot.com`, `top.gg`, captcha APIs).
- **NFR-S2 (Token Redaction at API Boundary)**: Raw Discord tokens, captcha API keys, password hashes, and proxy credentials MUST NEVER be returned by control-plane HTTP responses, SSE streams, log bundles, or webhook payloads.
- **NFR-S3 (Encrypted Backups)**: Backup archives MUST derive encryption keys with `PBKDF2-HMAC-SHA256` (`200,000` iterations, random 16-byte salt) and authenticate the entire header + ciphertext via `AES-256-GCM` with random 12-byte nonces. Decryption fails closed on tag mismatch or truncated input.
- **NFR-S4 (Authentication Hardening)**: Control-plane auth uses `scrypt` (fallback `pbkdf2:sha256:600000`), equalized timing on unknown login identifiers, minimum password length `8` (max `256`), and role enforcement (`admin` vs `operator`).
- **NFR-S5 (Two-Tier Settings Boundary)**: Control-plane settings mutations MUST validate against the user-tier allowlist (`assert_user_tier`), rejecting arbitrary injection into internal runtime parameters.
- **NFR-S6 (Placeholder Sanitization)**: Webhook template rendering strips any unexpanded `{token}` placeholders before transmission to prevent template leakage or malformed payloads.

### 3. Reliability & Resilience
- **NFR-R1 (Atomic Persistence)**: Every JSON/TOML configuration, state file, and encrypted archive write uses temp-file + `fsync` (where applicable) + atomic rename (`os.replace`) with short retry windows on Windows file locks (`REPLACE_TRIES = 4`, `REPLACE_WAIT = 0.03s`).
- **NFR-R2 (Fail-Closed Automation)**: Unknown quest text, unconfirmed message deliveries, stale/deleted boss cards (`404` / `10008`), or corrupted backup headers halt only the affected action instead of issuing blind destructive commands.
- **NFR-R3 (Graceful Shutdown & WAL Checkpointing)**: Before clean exit (`75` or termination), close AutoVote clients and bot HTTP/gateway sessions, flush debounced JSON writers, stop batched SQLite workers, and execute `PRAGMA wal_checkpoint(TRUNCATE)`.
- **NFR-R4 (Cross-Loop & Thread Safety)**: Shared coordinators (`BossCoordinator`, `QuestCoordinator`, `WaveShield`, `ReconnectGovernor`, `GlobalRateLimiter`, `EcoState`, `DropQuotaTracker`, `SessionCycle`) guard mutable state with explicit locks and never assume a single asyncio loop.

### 4. Compatibility & Maintainability
- **NFR-C1 (Cross-Platform Path Discipline)**: All filesystem operations use platform-neutral path abstraction so identical domain logic operates on Windows, Linux/Debian, and Android Termux.
- **NFR-C2 (Graceful Capability Degradation)**: Absence of Tesseract OCR degrades cleanly to Component V2 text mode; absence of ONNX runtime on constrained ARM devices falls back to web/manual captcha resolution; low-RAM hosts skip headless Chromium in favor of pure HTTP voting.
- **NFR-C3 (Cyclic-Import-Free Web Composition)**: Control-plane feature blueprints receive explicit dependency injection contracts rather than importing the monolithic application host module.
- **NFR-C4 (Schema Migration Safety)**: Legacy storage files and configuration schemas migrate non-destructively (atomic rename when destination does not exist; explicit field mapping for deprecated config keys such as boss guild filters).

### 5. Localization & Accessibility
- **NFR-L1 (Bilingual Control Plane)**: UI labels, preset descriptions, and modal confirmations maintain synchronized English (`en`) and Vietnamese (`vi`) dictionaries.
- **NFR-L2 (Responsive Viewport Support)**: Control-plane views remain operable on desktop displays and narrow mobile viewports (`<= 900px`).
---

<a id="04-business-rules-and-invariants"></a>

## 04. Business Rules and Domain Invariants

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`**

These invariants MUST hold in any independent re-implementation to preserve correctness and account safety.

### 1. Temporal Boundary: The OwO Day
- **BR-01**: All daily resets (cookies, lootbox/crate drop quotas, quest reroll ledger, hunt risk counter, warehouse Cowoncy transfer windows) align to **`00:00 America/Los_Angeles`** (Pacific Time, DST-aware via IANA `ZoneInfo("America/Los_Angeles")`, UTC fallback only if zone data is absent).

### 2. Two-Tier Config & Sparse Override Precedence
- **BR-02**: Effective account configuration resolves in strict precedence order:
  1. Internal core defaults (non-user-facing tuning constants).
  2. User global settings (`global_settings.json`).
  3. Per-account sparse override (`<user_id>_settings.json`), storing ONLY keys that diverge from global.
  4. Non-destructive runtime preset overlay (`custom` applies no overlay; `eco`/`farm`/`eco_huntbot`/`eco_farm_auto*` overlay command enable flags, gem order/tiers, box opening, and dormancy).
- **BR-03**: Built-in presets are immutable in content and name (only display accent color may be customized locally). Custom presets (`c_*`) are freely editable, copyable, overwritable, and deletable.

### 3. HuntBot vs Security Captcha Isolation
- **BR-04**: HuntBot (`ah` / `huntbot`) password verification prompts are gameplay mechanics and **MUST NEVER**:
  - set `bot.captcha_flag`,
  - call `bot.pause("captcha")`,
  - emit a security captcha wave event to `WaveShield`.
- **BR-05**: HuntBot timer precedence:
  - Active `cooldown_until > now` (real OwO return duration) always takes priority over `_next_run_at` and `DEFAULT_CHECK_INTERVAL (900s)`.
  - Explicit short scheduled `_next_run_at > now` (e.g., `20s` post-return, `60s` status probe, `120s` confirm recheck, or password/cowoncy backoff) MUST be preserved across `trigger_action()` without forcing `is_busy = True`.
  - Only when both timers are expired does dispatch reset to `900s`.

### 4. Guild Boss Turn Ordering & Channel Protection
- **BR-06**: Turn priority key for `fight_order(accounts)` is `(0 if quest_need > 0 else 1, -level, str(id))`: active Boss Quest holders always attack first, ties broken by highest level, then deterministic string ID order.
- **BR-07**: Boss button selection MUST reject `no`, `cancel`, `inspect`, and `leaderboard` controls; fallback style matching accepts Discord success/green (`style` in `{"success", "green", "3"}`) only among non-disabled clickable components.
- **BR-08**: A `429`/slowmode response on a boss channel scales backoff as `min(600s, max(retry_after, 60s) * (1 + 0.25 * min(strikes - 1, 4)))` and scopes strictly to boss channel refresh — never pausing unrelated `hunt` or `battle` lanes.
- **BR-09**: Once a boss card message returns HTTP `404` / Discord code `10008` (Unknown Message), it is evicted fleet-wide (`EVICTED_MESSAGE_TTL_SECONDS = 3600s`) and its plan is marked `over = True`.

### 5. Quest Resolution, Help Channels & 6-Layer Reroll Safety
- **BR-10**: Cross-account quest assistance MUST resolve a channel visible to both requester and helper within the **same Discord guild**. Canonical help ID aliases normalize `pray_by -> pray`, `curse_by -> curse`, `cookie_by -> cookie`.
- **BR-11**: Quest categories used by reroll evaluation:
  - Self-solvable: `owo`, `hunt`, `battle`, `battle_xp`, `hunt_count`, `battle_count`, `daily_task`, `quest_claim_task`, `pray_self`, `curse_self`, `open_lootbox`, `open_crate`, `sell_animal`, `sacrifice_animal`.
  - Passive drops: `find_rarity`, `find_lootbox`, `find_weapon_crate`.
  - Peer-dependent: `action_send`, `action_receive`, `pray`, `curse`, `cookie`, `battle_friend` (subset requiring alt account: all except `action_send`).
- **BR-12 (6-Layer Auto-Reroll Guard)**: An automated reroll proceeds ONLY when all six guards pass:
  1. Never blind-reroll invalid/blank rows (`0/0`).
  2. Never reroll locked quests (reply tokens like `"locked quest"` disable reroll for that slot).
  3. Current completion percentage `< reroll_max_progress_pct` (default `20%`).
  4. Cowoncy reward `< reroll_protect_reward_cowoncy` (default `1000`).
  5. No unclaimed finished quests sit on the board (prevents row-shift index errors when buttons shift).
  6. Verified clickable Component V2 `Reroll` button and exhausted/blocked daily limit check (default `reroll_blocked_hours = 3h`, `reroll_stuck_hours = 6h`, board staleness `7200s`, post-reroll resweep delay `6s`).

### 6. Eco Automation, Drop Quotas & Gem Dormancy
- **BR-13**: Daily drop limits default to `DAILY_LIMIT = 3` each for `lootbox` (`050`) and `crate` (`100`).
- **BR-14**: `eco <-> farm` transitions obey `ANTI_FLAP_SECONDS = 1800s` (30 minutes).
  - `eco -> farm`: requires `lootboxes >= threshold` (default `100`).
  - `farm -> eco`: requires at least one enabled primary gem kind (`huntGem`, `empoweredGem`, `luckyGem`) at `<= 0` AND `boxes_left <= 0`.
- **BR-15**: While `gem_dormant == True`, only `DORMANCY_ALLOWED_IDS` (or commands explicitly flagged `force_send`) execute. Dormancy automatically clears when gems restock or when `now >= gem_dormant_until` (next OwO reset).

### 7. Captcha Wave Shield & Restart Resume Exclusion
- **BR-16**: `WaveShield` ignores accounts already paused by `captcha`, `manual`, `stopped`, `wave_hold`, or `deepsleep`, and ignores the accounts that triggered the wave.
- **BR-17**: `standby.is_flagged(bot)` MUST exclude any account with `captcha_flag`, `banned`, active `captcha` pause, or stop/fatal reasons matching `ban`, `captcha`, `fatal`, or `kill` from `resume_accounts.json`.

### 8. Warehouse Money Flow Level-Tiered Daily Limits
- **BR-18**: Daily Cowoncy `(send_limit, receive_limit)` scale by OwO level `1..99` (clamped to `[1, 99]`). Sample anchor brackets:

| Level Bracket | Daily Send Limit | Daily Receive Limit |
| :--- | ---: | ---: |
| Level `1` | `64,000` | `64,000` |
| Level `9` | `176,000` | `176,000` |
| Level `10` | `5,190,000` | `7,785,000` |
| Level `20` | `10,330,000` | `20,660,000` |
| Level `30` | `15,470,000` | `38,675,000` |
| Level `50` | `25,750,000` | `90,125,000` |
| Level `70` | `36,030,000` | `162,135,000` |
| Level `90` | `46,310,000` | `254,705,000` |
| Level `99` | `46,436,000` | `255,398,000` |

- **BR-19**: Within each decade `10..99`, each +1 level increments `send_limit` by `+14,000` (with tier jumps of `+5,000,000` at every multiple of `10`); `receive_limit = send_limit * multiplier` where `multiplier` grows from `1.0` (Lv 1–9), `1.5` (Lv 10–19), `2.0` (Lv 20–29), `2.5` (Lv 30–39), `3.0` (Lv 40–49), `3.5` (Lv 50–59), `4.0` (Lv 60–69), `4.5` (Lv 70–79), `5.0` (Lv 80–89), to `5.5` (Lv 90–99). *(Derived directly from the `GIVE_LIMITS` table.)*
- **BR-20**: A sender has at most one ledger row per `(owo_day, sender_uid)` (`UNIQUE` constraint). A receiver reaches `suspended = 1` when `fail_streak >= DEAD_AFTER_FAILURES (2)`.

### 9. Weapon & Shop Guardrails
- **BR-21**: Weapon `sell`/`dismantle` MUST abort immediately if the target item is marked Favorite, equipped by Team Builder, or matches truncated listing notices (`"...and N more"`).
- **BR-22**: Purchasing Weapon Crate (`item 100`) consumes `40` Weapon Shards and MUST NOT be gated by Cowoncy balance checks.
