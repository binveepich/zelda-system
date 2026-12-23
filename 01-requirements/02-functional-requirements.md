# 02. Functional Requirements

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`**

## FR-01: Fleet Lifecycle & Session Management
- **FR-01.1 (Wave Launch)**: Launch managed accounts in bounded waves (default `wave_size: 10`), staggering per-account startups (`1.5–3.5s`) and inter-wave pauses (`3.0–6.0s`).
- **FR-01.2 (Standby / Start-Idle)**: Support booting the control plane and gateway connections without dispatching farm commands until an operator activates accounts individually or in bulk.
- **FR-01.3 (Session Cycling)**: When `multi_account.session_cycle.enabled` is active, schedule fleet rest intervals (`rest_minutes: [min, max]`) after `after_minutes` of runtime, persist eligible UIDs to the resume store while excluding captcha-flagged, banned, or fatally stopped accounts, flush all storage workers cleanly, and terminate with restart signal exit code **`75`**.
- **FR-01.4 (Resume Store Freshness)**: Treat persisted restart-resume snapshots as valid only within `MAX_AGE_SECONDS = 600s` (with `CLOCK_SKEW_SECONDS = 60s` tolerance).

## FR-02: Command Scheduling, Farming & Pacing
- **FR-02.1 (Core Prefix Fidelity)**: Preserve configured `core.prefix` verbatim across full and shortform command variants (`oh`, `ob`, `ocl`, `owohunt`, `owobattle`, `owoweapon`, `oboss`, `ah`).
- **FR-02.2 (Non-Blocking Priority Queue)**: Route outbound commands through a per-account priority scheduler with cooldown tracking, jittered typing delays, and human-break intervals (`stealth.human_break`).
- **FR-02.3 (DeepSleep Synchronization)**: Support fleet/account sleep windows (`run_duration_minutes`, `sleep_duration_minutes`, `wake_up_jitter_seconds`) that hold farm dispatches while keeping gateway sessions alive.
- **FR-02.4 (Gambling & Auto-Channel)**: Support bounded `coinflip`, `slots`, and `blackjack` policies (`min_balance`, `max_balance`, `bet_strategy`, `max_bet`) and periodic channel rotation (`utilities.autochannel`).

## FR-03: HuntBot Subsystem (`ah` / `huntbot`)
- **FR-03.1 (Strict Isolation)**: Operate HuntBot completely independently from bot-suspicion security captchas. HuntBot password prompts MUST NOT pause the bot for security captcha or trigger `WaveShield`.
- **FR-03.2 (Schedule Separation)**: Track real OwO cooldown (`cooldown_until`) separately from short recheck/backoff timers (`_next_run_at`) using `DEFAULT_CHECK_INTERVAL = 900s`, `RETURN_RESTART_DELAY = 20s`, `CONFIRM_RECHECK_DELAY = 120s`, and `STATUS_PROBE_DELAY = 60s`.
- **FR-03.3 (Duration Parsing)**: Extract remaining durations from Discord relative timestamps (`<t:UNIX:R>`) or anchored text phrases (`I will be back in ...`, `remaining: ...`) after stripping markdown tokens (`*_~` `` ` ``) and emoji/mention tags.
- **FR-03.4 (Trait Upgrades & Cowoncy Handling)**: Support essence trait upgrade priorities (`efficiency`, `duration`, `cost`, `gain`, `exp`, `radar`) up to `target_duration_lvl`, and back off only HuntBot when cowoncy is insufficient.
- **FR-03.5 (Telemetry Summary)**: Expose `{enabled, running, ready, ready_in_seconds, cooldown_until, next_run_at}` to the control plane without overwriting preserved cooldowns on config reload.

## FR-04: Hybrid Quest, Checklist (`owo cl`) & Smart Auto-Reroll
- **FR-04.1 (Three-Tab Coverage)**: Sweep `Quests`, `Daily`, and `Weekly` tabs sequentially and trigger Component V2 claim actions (`quests:claim`, `checklist:claim`, `weeklychecklist:claim`).
- **FR-04.2 (Hybrid Detection)**: Auto-select per account/tab between Component V2 multiline text parsing (`v2_text` using progress bars `▰`/`▱`) and disk-staged two-pass OCR (PNG fetched through the account proxy, upscaled `3x`, Pass 1 `--psm 4` for descriptions, Pass 2 `--psm 11` for `x/y` progress).
- **FR-04.3 (Cross-Account Quest Coordination)**: Resolve accessible shared help channels strictly within the same Discord guild for `action_send`/`action_receive`, `pray`/`pray_by`, `curse`/`curse_by`, `cookie`/`cookie_by`, and `battle_friend` handshakes.
- **FR-04.4 (Send-Confirmed Battle Handshake)**: Confirm message delivery (`sent_message_id`) before instructing peer accounts to click `Accept` on `battle_friend` challenges.
- **FR-04.5 (Cookie Prioritization)**: Align daily cookie resets to `00:00 America/Los_Angeles`, hold initial post-reset buffer (`10m` design policy), and prioritize eligible recipients by highest known OwO level.
- **FR-04.6 (Smart Auto-Reroll & Manual Slot Reroll)**: Classify quests (`unknown`, `unsolvable`, `config_disabled`, `peer_dependent`, self-solvable, passive drops), enforce 6 safety guards (see `04-business-rules-and-invariants.md`), persist daily reroll traces (`quest_rerolls.json`), and expose per-slot manual reroll via the web control plane with confirmation modals.

## FR-05: Guild Boss Fleet Coordinator
- **FR-05.1 (Deterministic Turn Ordering)**: Order accounts holding an active Boss Quest first (spacing `0.3–1.0s`, plus extra ticket prompt confirmation), followed by non-quest accounts sorted by OwO level descending (spacing `1.0–3.0s`).
- **FR-05.2 (Pending Turn Tracking)**: Maintain thread-safe `pending_turns(battle_id, now)` covering both `"first"` turns and `"extra"` ticket grace windows (`TURN_GRACE_SECONDS = 30s`, `EXTRA_AFTER_FIRST_SECONDS = 5s`).
- **FR-05.3 (Card Verification & Ephemeral Ticket Handling)**: Identify `Fight!` / `Confirm` buttons via explicit label/style rules (never clicking `Inspect` or `Leaderboard`), confirm clicks via nonce and gateway events, detect ephemeral out-of-tickets messages, and apply per-guild filtering (`guild_mode: "all" | "specific"`).
- **FR-05.4 (Stale Card Refresh & 429 Backoff)**: Detect cards older than `STALE_CARD_SECONDS = 600s`, coordinate at most one refresh per channel per `CHANNEL_REFRESH_COOLDOWN_SECONDS = 300s` with an in-flight lock (`30s`), evict deleted/HTTP `404` (`10008`) messages fleet-wide (`TTL 3600s`), and apply scaled per-channel `429`/slowmode backoff (`60–600s`) without blocking `hunt`/`battle`.

## FR-06: Eco Automation, Drop Quota & Gem Dormancy
- **FR-06.1 (Non-Destructive Presets)**: Support `custom`, `farm`, `eco`, `eco_huntbot`, `eco_farm_auto`, and `eco_farm_auto_huntbot` overlays without mutating underlying user preferences irreversibly.
- **FR-06.2 (Auto Phase Switching)**: Switch `eco -> farm` when tracked lootboxes `>= lootbox_threshold` (default `100`), and `farm -> eco` when any primary gem kind (`huntGem`, `empoweredGem`, `luckyGem`) hits `0` AND remaining lootboxes hit `0`, guarded by `ANTI_FLAP_SECONDS = 1800s`.
- **FR-06.3 (Daily Drop Quota)**: Track daily `lootbox` (`050`) and `crate` (`100`) drops per account up to `DAILY_LIMIT = 3` aligned to `America/Los_Angeles` midnight, deduplicated by message ID (`maxlen=500`).
- **FR-06.4 (Gem Dormancy)**: When `eco_automation.gem_dormancy_enabled` is true and primary gems plus boxes are exhausted, suspend risky farm/gamble commands until restock or next OwO reset while keeping allowlisted safe commands active (`daily`, `captcha`, `quest`, `checklist`, `cookie`, `inv`, `check_balance`, `auto_vote`, `boss`, `bf_*`, `level_quotes`).

## FR-07: Security, Captcha Solving & Recovery Watchdogs
- **FR-07.1 (Multi-Tier Captcha Resolution)**: Attempt configured web solver tiers in deterministic order (`Captchaly` → `YesCaptcha` → `NopeCHA` → `AntiCaptcha`) with resilient balance probes (`auth`, `network`, `no_credits`) alongside a shared-session local ONNX solver for letterword image captchas.
- **FR-07.2 (Captcha Wave Shield)**: Record distinct captcha-hit accounts within `WAVE_WINDOW_SECONDS = 300s`. Once `>= WAVE_ACCOUNTS (3)` distinct accounts hit captcha, place non-flagged active siblings in `wave_hold` for randomized `20–40m`, then stagger releases over `10m`.
- **FR-07.3 (Hunt Risk-Zone Pacing)**: Track daily OwO hunt count with graduated slowdown multipliers (`200+` → `1.5x`, `250+` → `2.0x`, `300+` → `2.25x`, `350+` → `2.5x`, `400+` → `3.0x`) and rest windows that preserve essential quest/daily lanes.
- **FR-07.4 (Watchdog Suite)**: Provide five automated recovery guards: Response Gate (`12s` wait, bounded retry), Queue Stall Recovery (`>90s` pending clear), Lost Command Detector (`>300s` missed cycle requeue), Async Loop / Memory Watchdog (`>5s` event-loop block detection & GC freeze), and Reconnect Governor (`3s` fleet spacing, mass-drop `>=10 / 5s` backoff `30–120s`).

## FR-08: Economy, Warehouse Money Flow & AutoVote
- **FR-08.1 (Weapon Economy & Team Builder B2)**: Guard favorited and team-assigned weapons against accidental sell/dismantle; support purchasing Weapon Crate (`#100`) using `40` Weapon Shards independently of Cowoncy checks; rank pets and weapons for Team Builder templates.
- **FR-08.2 (Warehouse Money Flow)**: Schedule randomized surplus Cowoncy transfers inside the OwO Pacific day window (`window_after_minutes` to `window_before_minutes`), enforce level `1..99` send/receive daily limits, keep a configured `reserve`, record every transfer in SQLite (`money_transfers`, `money_receiver_state`), and suspend a receiver after `DEAD_AFTER_FAILURES = 2` streak failures.
- **FR-08.3 (Decoupled AutoVote Top.gg)**: Run Top.gg voting outside the farm queue using either lightweight `http` mode or headless `browser` mode (`Turnstile` routed through `Captchaly` / `YesCaptcha` / `CapSolver`), with exponential retry backoff (`10m → 20m → 40m → 60m`) and randomized selection from the proxy pool (falling back to direct egress if the pool is empty).

## FR-09: Social Utilities & Webhook Notifications
- **FR-09.1 (Giveaways & Group Level Chat)**: Join eligible giveaways with `join_delay` deduplicated in SQLite (`joined_giveaways`); coordinate natural non-repeating level-grind conversations across configured channels with hourly caps and night slowdown (`00:00–06:00`).
- **FR-09.2 (Unified Webhook Transport)**: Emit 1 mandatory coalesced `system_startup` summary plus 7 configurable event categories (`rare_pet`, `captcha`, `captcha_solved`, `daily`, `boss`, `rare_boxes`, `vote`) with priority lanes (`CRITICAL`, `HIGH`, `LOW`), shared `GlobalRateLimiter` (`3 req/s`), `429 Retry-After` compliance, exponential `5xx` backoff, post-render `{placeholder}` elimination, and automatic secret redaction.

## FR-10: Web Control Plane, Auth, Presets & Encrypted Backups
- **FR-10.1 (RBAC & Login Hardening)**: Authenticate operators via username/email + password (`scrypt` or `pbkdf2:sha256:600000`), constant-time dummy hash check for unknown users, sliding-window rate limiting, and roles (`admin`, `operator`).
- **FR-10.2 (Control Plane API & SSE)**: Expose account management, bulk actions (`MAX_BULK = 200`), sparse per-account settings editing, built-in and custom preset CRUD, proxy pool bulk import/test/assign, captcha config/balance/manual-solve routes, quest fleet inspection and slot reroll, read-only system inspection, redacted log bundles, and live Server-Sent Events (`/api/stream`).
- **FR-10.3 (Encrypted Backups)**: Export password-protected `.zbak` snapshots using `ZBAK1` (`PBKDF2-HMAC-SHA256` 200,000 iterations + `AES-256-GCM`) written atomically.
- **FR-10.4 (Bilingual Responsive UI)**: Render all control-plane surfaces in `ENG` and `VNM` with dark/light theme support and responsive mobile layout (`<= 900px`).
