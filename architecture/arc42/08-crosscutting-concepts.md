# 08. Cross-Cutting Concepts (arc42 §08)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## 1. Two-Tier Configuration & Sparse Override Model
- **Tier 1 — User Defaults (`global_settings.json`)**: Contains only operator-relevant controls (`core`, `multi_account`, `stealth`, `security`, `webhook`, `auto_vote`, `reactionBot`, `level_grind`, `utilities`, `gambling`, `eco_automation`, `commands`).
- **Tier 2 — Internal Core Tuning**: Holds non-user-facing thresholds, backoff envelopes, and protocol constants inside core defaults, shielding operators from accidental misconfiguration.
- **Per-Account Sparse Overrides (`<uid>_settings.json`)**: Stores ONLY keys differing from Tier 1 globals. Deleting an override key cleanly reverts that field to global inheritance.
- **API Guard**: Control-plane writes enforce `assert_user_tier`, rejecting unknown or internal keys and storing pre-write snapshots under `config_backups/`.

## 2. Atomic Persistence & File-Lock Resilience
- Every JSON, TOML, and encrypted backup write uses temp-file creation in the destination directory, flush/fsync (where critical), and atomic rename (`os.replace`).
- On platforms with transient open-handle locks (Windows), replacements retry up to `4` times with `30ms` backoff.
- High-frequency telemetry (`account_stats`) coalesces onto a dedicated daemon thread (`STATS_DEBOUNCE_SECONDS = 1.5s`); SQLite mutations serialize through `BatchedSQLiteWorker` (`BATCH_LIMIT = 200`, `POLL_SECONDS = 0.05s`, per-statement `SAVEPOINT`, `WAL` mode, `synchronous=NORMAL`, `busy_timeout=10000ms`).

## 3. Proxy Isolation & AutoProtocol Probing
- Proxy pool parses six text formats (`host:port`, `user:pass@host:port`, `host:port@user:pass`, `host:port:user:pass`, `user:pass:host:port`, `protocol://...`) with `#` comments.
- Entries omitting an explicit protocol undergo `AutoProtocol` probing in order: `socks5 → http → socks4`.
- Runtime health counters and latency measurements are separated into `proxy_state.json` so the operator's `proxies.txt` remains cleanly editable.

## 4. Rate Limiting & Backoff Discipline
- **Global Webhook Limiter**: Thread-safe single-token bucket (`3.0 req/s`, `capacity = 1.0`), respecting Discord `429 Retry-After` and exponential `5xx` backoff.
- **Token Probe Limiter**: Sliding-window rate limiter guarding `/api/accounts/check-token`.
- **Login Limiter**: Per-identifier/IP brute-force protection on authentication endpoints.
- **Boss Channel Backoff**: Scoped strictly per channel (`60s` floor, up to `600s` with strike multiplier `1 + 0.25 * min(strikes - 1, 4)`).
- **AutoVote Retry Backoff**: Exponential sequence `10m → 20m → 40m → 60m`.

## 5. Logging, Redaction & Observability
- Session logs capture structured events categorized by account and subsystem with rotation and an installed global asyncio exception handler.
- All logs, downloadable log bundles (`/api/system/log-bundle`), webhook embeds, and API error payloads pass through secret redaction removing tokens, API keys, webhook paths, and proxy credentials.
- Webhook templates undergo post-render placeholder scanning stripping any unresolved `{token}` substrings.

## 6. Authentication, RBAC & Session Security
- `auth.json` (`schema_version = 2`) stores operator accounts with role `admin` or `operator`, login ID (username `3–64` chars or email `<= 254` chars, case-insensitive), and password hashes (`scrypt` preferred, `pbkdf2:sha256:600000` fallback).
- Unknown-account checks evaluate a cached random `_DUMMY_HASH` to equalize verification latency.
- Placeholder secret keys are rejected or rotated at bootstrap.

## 7. Encrypted Backup Format (`ZBAK1`)
- Fixed binary header (`33` bytes): `MAGIC ("ZBAK1", 5B) | SALT (16B CSPRNG) | NONCE (12B CSPRNG)`.
- Key derivation: `PBKDF2-HMAC-SHA256`, `200,000` iterations, `32`-byte AES key.
- Authenticated encryption: `AES-256-GCM` with `associated_data = header` and `16`-byte appended auth tag.
- Wrong password or tampered byte anywhere in header/ciphertext triggers fail-closed `DecryptError` without writing partial plaintext.

## 8. Localization (i18n) & Theme System
- Web UI ships synchronized `en` and `vi` dictionaries across overview, accounts, config, preset editor, proxies, security, users, history, and system inspection views.
- Supports dark/light themes and responsive mobile adaptation (`<= 900px`).

## 9. Dependency-Injected Web Blueprint Architecture
- Feature routes live inside a factory (`create_blueprint(deps)`) accepting callable adapters for auth, config dirs, accounts read/write/mask, fleet manager, settings operations, recent events, live bots, and injectable HTTP client (for deterministic testing), eliminating circular imports with the host server.
