# Architecture Decision Records (MADR 4.0.0)

> Standard: **MADR 4.0.0** | Baseline: **Zelda System `Build b421`** | Consolidated decision log with RACI metadata and rejected options.

## Decision Registry

| ID | Decision | Status | Date | Tags |
| :---: | :--- | :---: | :---: | :--- |
| [`0001`](#adr-0001) | Use single-process asyncio multi-account orchestration with thread-safe coordinators | `accepted` | `2026-12-24` | concurrency, fleet, scalability |
| [`0002`](#adr-0002) | Adopt hybrid Component V2 text and disk-staged two-pass OCR for quests and checklists | `accepted` | `2026-12-24` | quest, ocr, component-v2 |
| [`0003`](#adr-0003) | Separate user config from internal defaults with sparse per-account overrides | `accepted` | `2026-12-24` | config, presets, security |
| [`0004`](#adr-0004) | Isolate HuntBot prompts and scheduling strictly from security captcha flows | `accepted` | `2026-12-24` | huntbot, security, state-machine |
| [`0005`](#adr-0005) | Coordinate shared-channel Guild Boss fights with a thread-safe fleet planner | `accepted` | `2026-12-24` | boss, coordination, concurrency |
| [`0006`](#adr-0006) | Use a dedicated batched SQLite WAL writer for telemetry and money-transfer ledgers | `accepted` | `2026-12-24` | sqlite, wal, money-flow, durability |
| [`0007`](#adr-0007) | Combine local ONNX inference, tiered web solvers, and a fleet-wide Wave Shield | `accepted` | `2026-12-24` | captcha, security, resilience |
| [`0008`](#adr-0008) | Define the password-derived ZBAK1 AES-256-GCM encrypted backup format | `accepted` | `2026-12-24` | backup, cryptography, security |

<a id="adr-0001"></a>

## ADR-0001: Use Single-Process Asyncio Multi-Account Orchestration

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `concurrency, fleet, scalability`
> **RACI**: responsible: Core Architecture · accountable: Project Owner · consulted: Fleet Operations · informed: Operators & AI Contributors

### Context and Problem Statement
Zelda System must run 2 to 100 Discord accounts concurrently across Windows desktops, low-RAM Linux servers, and Android Termux ARM64 devices while coordinating shared-channel actions (`boss`, `quest`, `cookie`, `group_chat`) and sharing expensive resources (CPU ONNX model, webhook transport, SQLite database).

### Decision Drivers
- Minimize RAM overhead per managed account on VPS and Termux hardware.
- Enable sub-second cross-account coordination (`0.3–1.0s` boss quest bursts, send-confirmed `battle_friend` handshakes).
- Avoid IPC serialization complexity while preserving thread-safe state transitions.

### Considered Options
1. Single-process asyncio fleet orchestration with wave startup and lock-guarded shared singletons.
2. One OS process per account communicating over local sockets/Redis.
3. Multi-threaded blocking HTTP/WebSocket clients per account.

### Decision Outcome
Chosen option: **Option 1 — Single-process asyncio orchestration with wave startup and thread-safe coordinators**, because it keeps memory overhead minimal, shares one CPU ONNX session and webhook bucket natively, and enables direct in-memory coordination guarded by explicit locks (`BossCoordinator`, `QuestCoordinator`, `WaveShield`, `ReconnectGovernor`, `GlobalRateLimiter`, `SessionCycle`).

### Positive Consequences
- Low memory footprint per account; viable on headless VPS and ARM64 Termux.
- Single shared SQLite WAL writer, ONNX session, and webhook rate limiter (`3 req/s`).
- Deterministic wave launch (`wave_size: 10`) and clean exit-`75` cycle restarts.

### Negative Consequences / Trade-offs
- Larger fault blast radius if a native C/ONNX extension crashes the process.
- Requires strict non-blocking discipline (verified via `LoopWatchdog > 5s`).

### Rejected Options
- **One OS process per account**: High baseline RAM per Python interpreter and external IPC dependency (poor fit for Termux and small VPS).
- **Blocking multi-threaded clients**: Poor scaling near 100 accounts and high lock contention.
---

<a id="adr-0002"></a>

## ADR-0002: Hybrid Component V2 Text and Disk-Staged Two-Pass OCR

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `quest, ocr, component-v2`
> **RACI**: responsible: Quest Engine · accountable: Project Owner · consulted: Core Architecture · informed: Operators & AI Contributors

### Context and Problem Statement
OwO renders `owo quest` and `owo cl` (`Quests`, `Daily`, `Weekly`) boards inconsistently across accounts: some receive structured Component V2 multiline text containing progress bars (`▰`/`▱`), while others receive PNG card images hosted on Discord's expiring CDN. Relying exclusively on one path causes blind sweeps, missed claims, or accidental rerolls.

### Decision Drivers
- Support both text-based and PNG-based boards seamlessly per account/tab.
- Prevent CDN HTTP `404` failures caused by switching tabs before downloading images.
- Keep temporary disk usage bounded and prevent real-IP leaks during image fetches.
- Degrade cleanly when Tesseract OCR is absent.

### Considered Options
1. Hybrid auto-detect (`v2_text` first, disk-staged 2-pass OCR fallback).
2. OCR-only pipeline for all accounts.
3. Text/Component V2 parser only (skip image boards).

### Decision Outcome
Chosen option: **Option 1 — Hybrid auto-detect (`v2_text` ↔ disk-staged two-pass OCR)**, fetching PNG bytes over the account's dedicated proxy *before* switching tabs, upscaling `3x`, running Pass 1 (`--psm 4` for quest descriptions/rewards) and Pass 2 (`--psm 11` for right-aligned `x/y` progress counters), and deleting the staged PNG immediately afterward.

### Positive Consequences
- Accurate extraction of duplicate-kind slots, Cowoncy/Seal rewards, and exact completion counts across both board formats.
- Clean fallback to `v2_text` on nodes without Tesseract.
- Zero persistent image clutter and zero real-IP leak on CDN downloads.

### Negative Consequences / Trade-offs
- Two-pass OCR incurs transient CPU spikes, requiring offloading off the gateway event loop.
- Sensitive to extreme upstream visual redesigns of PNG cards.

### Rejected Options
- **OCR-only**: Wastes CPU on text boards and introduces unnecessary OCR errors when exact structured text exists.
- **Text-only**: Completely blind on PNG-card accounts.
---

<a id="adr-0003"></a>

## ADR-0003: Two-Tier Configuration and Sparse Per-Account Overrides

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `config, presets, security`
> **RACI**: responsible: Config & Web Platform · accountable: Project Owner · consulted: Core Architecture · informed: Operators & AI Contributors

### Context and Problem Statement
A single monolithic config file per account caused severe file bloat across 10–100 accounts, leaked fragile internal thresholds into the UI, and risked overwriting user preferences whenever `eco` or `farm` presets toggled command flags.

### Decision Drivers
- Keep user-facing settings compact, readable, and safe to edit via the web control plane.
- Isolate internal tuning constants and secrets (`captcha.toml`, `proxies.txt`, `auth.json`).
- Allow rapid preset switching (`eco`, `farm`, `eco_huntbot`, `eco_farm_auto*`) without destroying base settings.

### Considered Options
1. Two-tier schema (`USER_DEFAULTS` vs internal core defaults) + sparse per-account override files + non-destructive runtime preset overlays.
2. Full duplicated settings JSON per account.
3. Single global JSON without per-account customization.

### Decision Outcome
Chosen option: **Option 1 — Two-tier schema + sparse overrides + runtime overlays**. Control-plane writes enforce `assert_user_tier`, create pre-write backups under `config_backups/`, and write atomically. Built-in presets stay immutable (local color only); custom presets (`c_*`) are freely editable snapshots.

### Positive Consequences
- Tiny per-account files storing only deltas from global defaults.
- Clean separation of secrets (`captcha.toml` keys, `proxies.txt` credentials, `auth.json` hashes) from gameplay settings.
- Safe preset toggling without losing custom intervals or targets.

### Negative Consequences / Trade-offs
- Reading effective settings requires deterministic 4-layer merge resolution (`internal -> global -> sparse override -> preset overlay`).

### Rejected Options
- **Full duplicated files per account**: Config drift on upgrades and high maintenance burden across large fleets.
- **Global-only config**: Cannot express heterogeneous account roles (`farm`, `eco`, `warehouse`, quest helper).
---

<a id="adr-0004"></a>

## ADR-0004: Strict Isolation Between HuntBot and Security Captchas

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `huntbot, security, state-machine`
> **RACI**: responsible: HuntBot & Security Cogs · accountable: Project Owner · consulted: Core Architecture · informed: Operators & AI Contributors

### Context and Problem Statement
OwO's HuntBot (`ah` / `huntbot`) presents inline password challenges (`BEEP BOOP`) and variable multi-hour return timers. Previously, conflating HuntBot password prompts with bot-suspicion captchas caused false fleet-wide `WaveShield` pauses, while mixing real OwO cooldowns with short recheck delays caused 12–24h delay leakage or `is_busy = True` race conditions (`Build b421` overhaul).

### Decision Drivers
- Never allow a gameplay password prompt to freeze farming or trigger `WaveShield`.
- Preserve freshly synced real OwO cooldowns (`cooldown_until`) and short restart/probe timers (`_next_run_at`) across `trigger_action()` and config reloads.
- Keep HuntBot cowoncy/password failures local to the HuntBot timer.

### Considered Options
1. Dedicated HuntBot state machine with dual timers (`cooldown_until`, `_next_run_at`), anchored duration parser, and zero coupling to `bot.pause("captcha")`.
2. Reuse the security captcha pipeline for all password/image challenges.

### Decision Outcome
Chosen option: **Option 1 — Strictly isolated HuntBot state machine**. Uses `DEFAULT_CHECK_INTERVAL = 900s`, `RETURN_RESTART_DELAY = 20s`, `CONFIRM_RECHECK_DELAY = 120s`, `STATUS_PROBE_DELAY = 60s`, markdown-stripped anchored duration parsing (plus `<t:...:R>`), reply-aware `BEEP BOOP` detection, and isolated HuntBot-only backoff.

### Positive Consequences
- Zero false `WaveShield` triggers from HuntBot challenges.
- Accurate dashboard status summaries (`enabled`, `running`, `ready`, `ready_in_seconds`).
- Eliminates 12–24h stale delay leakage into subsequent cycles.

### Negative Consequences / Trade-offs
- Separate solver interface (`huntbot_solver`) must be maintained alongside `captcha_solver`.

### Rejected Options
- **Unified security captcha path**: Violates fault isolation and causes cascading false-positive fleet holds.
---

<a id="adr-0005"></a>

## ADR-0005: Process-Wide Shared-Channel Guild Boss Coordinator

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `boss, coordination, concurrency`
> **RACI**: responsible: Boss Coordinator · accountable: Project Owner · consulted: Core Architecture · informed: Operators & AI Contributors

### Context and Problem Statement
When multiple managed accounts share a Guild Boss channel, uncoordinated clicks race for the same card, deny Boss Quest holders timely progress, spam refreshes on expired cards (`>600s`), repeatedly poke deleted (`404`/`10008`) messages, or escalate Discord `429`/slowmode penalties into unrelated farm lanes.

### Decision Drivers
- Guarantee Boss Quest holders attack first, followed by highest-level accounts.
- Track both `"first"` turns and `"extra"` ticket grace windows accurately across threads (`pending_turns`).
- Isolate `429`/slowmode penalties strictly to boss channel refreshes.
- Avoid false clicks on `Inspect`/`Leaderboard` or stale/deleted cards.

### Considered Options
1. Thread-safe process-wide `BossCoordinator` managing `_BossPlan`, refresh gates, eviction caches, and per-channel `429` backoff.
2. Independent per-account random delays with no shared state.

### Decision Outcome
Chosen option: **Option 1 — Thread-safe `BossCoordinator`**. Implements deterministic `fight_order()`, thread-safe `pending_turns(battle_id, now)` (`TURN_GRACE_SECONDS = 30s`, `EXTRA_AFTER_FIRST_SECONDS = 5s`), nonce/gateway click confirmation, `claim_channel_refresh()` (`300s` cooldown, `30s` in-flight guard), `evict_message()` (`TTL = 3600s`), and scaled channel `429` backoff (`60–600s`).

### Positive Consequences
- Maximizes quest completion speed and reward tiers across the fleet.
- Eliminates redundant refreshes and `404` retry storms.
- Preserves uninterrupted `hunt`/`battle` execution during boss channel slowmode.

### Negative Consequences / Trade-offs
- Requires consistent clock injection (`now=now_ts`) across callers to avoid timing skew during `already_fought_reply` and grace checks.

### Rejected Options
- **Uncoordinated per-account timers**: High click collision rate, wasted refreshes, and elevated `429` risk.
---

<a id="adr-0006"></a>

## ADR-0006: Dedicated Batched SQLite WAL Writer and Money Ledger

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `sqlite, wal, money-flow, durability`
> **RACI**: responsible: Storage & Economy · accountable: Project Owner · consulted: Core Architecture · informed: Operators & AI Contributors

### Context and Problem Statement
Up to 100 concurrent accounts generate frequent session stats, balance snapshots, command logs, giveaway deduplication records, Top.gg vote states, and warehouse Cowoncy transfer audits. Direct synchronous SQLite writes from account loops block event loops and trigger `database is locked` errors; external database servers add deployment burden unsuitable for Windows desktops and Android Termux.

### Decision Drivers
- Zero external database daemon dependency.
- Non-blocking writes from multiple asyncio loops and Flask threads.
- Atomic per-statement failure isolation inside batched transactions.
- Clean crash/restart durability on exit-`75` cycling.

### Considered Options
1. Single-file SQLite (`WAL` mode) with a dedicated `BatchedSQLiteWorker` thread (`BATCH_LIMIT = 200`, `SAVEPOINT` per statement).
2. Flat JSON files for all historical logs and transfer ledgers.
3. External PostgreSQL server dependency.

### Decision Outcome
Chosen option: **Option 1 — SQLite WAL + `BatchedSQLiteWorker`**, with `PRAGMA journal_mode=WAL`, `synchronous=NORMAL`, `busy_timeout=10000`, `POLL_SECONDS = 0.05s`, per-op `SAVEPOINT` rollback isolation, and explicit `flush_writes()` + `PRAGMA wal_checkpoint(TRUNCATE)` on clean shutdown.

### Positive Consequences
- High write throughput without stalling gateway loops.
- SQL `UNIQUE(owo_day, sender_uid)` and composite primary keys guarantee idempotent money transfers and giveaway joins.
- Zero external infrastructure required on any target platform.

### Negative Consequences / Trade-offs
- Single-host file database limits horizontal multi-host clustering (outside current scope).
- Requires disciplined worker shutdown before process exit.

### Rejected Options
- **Flat JSON logs/ledgers**: Unbounded rewrite amplification and poor transactional guarantees for money transfers.
- **PostgreSQL**: Unacceptable setup/RAM overhead for desktop and Termux operators.
---

<a id="adr-0007"></a>

## ADR-0007: Tiered Captcha Solver and Fleet-Wide Wave Shield

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `captcha, security, resilience`
> **RACI**: responsible: Security Subsystem · accountable: Project Owner · consulted: Core Architecture · informed: Operators & AI Contributors

### Context and Problem Statement
Automated fleets face both individual bot-suspicion challenges (letterword image captchas and web hCaptchas) and correlated fleet-wide detection bursts. Relying on a single external solver creates a single point of failure (zero balance, auth error, downtime), while ignoring concurrent hits risks cascading flags across sibling accounts.

### Decision Drivers
- Keep fast, zero-cost local solving for image captchas via a single shared CPU ONNX session.
- Provide deterministic multi-provider fallback with resilient error classification (`auth`, `network`, `no_credits`).
- Automatically dampen sibling activity when multiple accounts hit captcha in a short window.
- Allow safe manual operator override via the control plane.

### Considered Options
1. Hybrid local ONNX + ordered 4-provider web tier (`Captchaly → YesCaptcha → NopeCHA → AntiCaptcha`) + `CapSolver` for AutoVote Turnstile + `WaveShield`.
2. Single hardcoded captcha API provider.
3. Manual-only operator captcha resolution.

### Decision Outcome
Chosen option: **Option 1 — Hybrid tiered solver + `WaveShield`**. Distinguishes transient network blips from zero credits during startup balance probes, triggers `wave_hold` across non-flagged active siblings when `>= 3` distinct accounts hit captcha within `300s` (hold `20–40m`, staggered release over `10m`), and queues unresolved challenges for manual submission.

### Positive Consequences
- Cost control via local ONNX and resilient automatic failover across web providers.
- Coordinated fleet cool-off mitigates cascading account flags.
- Clean degradation on ARM64 nodes without ONNX runtime.

### Negative Consequences / Trade-offs
- External solver keys must be isolated in `captcha.toml` and excluded from distribution.
- Wave hold thresholds (`3 / 5m`, `20–40m`) remain heuristics requiring operator tuning if fleet size changes dramatically.

### Rejected Options
- **Single provider**: Fails completely on outages or depleted credits.
- **Manual-only**: Unsustainable for unattended 24/7 operation.
---

<a id="adr-0008"></a>

## ADR-0008: Password-Derived `ZBAK1` (`AES-256-GCM`) Backup Format

> **Status**: `accepted` | **Date**: `2026-12-24` | **Tags**: `backup, cryptography, security`
> **RACI**: responsible: Backup & Security · accountable: Project Owner · consulted: Web Platform · informed: Operators & AI Contributors

### Context and Problem Statement
Operators need portable backups of account configs, sparse overrides, and state snapshots without storing plaintext tokens, proxy credentials, or API keys on external drives or cloud storage.

### Decision Drivers
- Strong authenticated encryption using standard, audited cryptographic primitives.
- Password-only ergonomics (no separate keyfile management burden for operators).
- Header integrity protection and fail-closed atomic extraction.

### Considered Options
1. Custom versioned envelope `ZBAK1` (`PBKDF2-HMAC-SHA256` 200,000 iterations + `AES-256-GCM` with header AAD).
2. Plain unencrypted ZIP archives.
3. Legacy symmetric-password ZIP (ZipCrypto).

### Decision Outcome
Chosen option: **Option 1 — `ZBAK1` (`AES-256-GCM`)**. Uses a fixed 33-byte header (`MAGIC "ZBAK1" | 16B salt | 12B nonce`) passed as GCM `associated_data`, appends a 16-byte authentication tag, and writes encrypted/decrypted output via temp-file + `fsync` + `os.replace`. Wrong passwords or single-bit tampering raise `DecryptError` without writing partial files.

### Positive Consequences
- Modern authenticated encryption with header tamper protection.
- Versioned magic prefix enables future format evolution (`ZBAK2`).
- Zero plaintext residue on failed decryption.

### Negative Consequences / Trade-offs
- Lost backup passwords render archives permanently unrecoverable (intentional security property).
- `PBKDF2` iteration count (`200,000`) adds a brief CPU pause during export/import.

### Rejected Options
- **Plain ZIP**: Exposes live secrets immediately if leaked.
- **Legacy ZipCrypto**: Cryptographically broken and unauthenticated.
