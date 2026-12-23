# 03. Non-Functional Requirements (NFR)

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`**

## 1. Concurrency & Performance
- **NFR-P1 (Non-Blocking Event Loops)**: Network I/O, OCR processing, file persistence, SQLite commits, and webhook deliveries MUST NOT block per-account Discord Gateway event loops. SQLite writes run on a dedicated background worker batching up to `BATCH_LIMIT = 200` statements per commit (`POLL_SECONDS = 0.05s`).
- **NFR-P2 (Fleet Scalability)**: Support 2 to 100 concurrent accounts within one host process via wave launch pacing, shared CPU ONNX inference session, single reused webhook HTTP session, and debounced atomic JSON stats persistence (`STATS_DEBOUNCE_SECONDS = 1.5s`).
- **NFR-P3 (Webhook Throughput Ceiling)**: Enforce a process-wide token bucket of `3.0 req/s` (`capacity = 1.0`) across all threads and event loops to prevent Discord webhook storming.
- **NFR-P4 (OCR Isolation)**: Stage temporary PNG files for OCR in an ephemeral staging folder and delete them immediately after parsing to bound disk footprint.

## 2. Security & Privacy
- **NFR-S1 (Zero-Leak Proxy Isolation)**: All account-scoped Gateway, REST, CDN image fetch, and Component V2 interaction requests MUST route exclusively through the assigned account proxy (`SOCKS5`/`SOCKS5H`/`SOCKS4`/`HTTP`/`HTTPS`). Account Discord tokens MUST NEVER be forwarded to third-party domains (`owobot.com`, `top.gg`, captcha APIs).
- **NFR-S2 (Token Redaction at API Boundary)**: Raw Discord tokens, captcha API keys, password hashes, and proxy credentials MUST NEVER be returned by control-plane HTTP responses, SSE streams, log bundles, or webhook payloads.
- **NFR-S3 (Encrypted Backups)**: Backup archives MUST derive encryption keys with `PBKDF2-HMAC-SHA256` (`200,000` iterations, random 16-byte salt) and authenticate the entire header + ciphertext via `AES-256-GCM` with random 12-byte nonces. Decryption fails closed on tag mismatch or truncated input.
- **NFR-S4 (Authentication Hardening)**: Control-plane auth uses `scrypt` (fallback `pbkdf2:sha256:600000`), equalized timing on unknown login identifiers, minimum password length `8` (max `256`), and role enforcement (`admin` vs `operator`).
- **NFR-S5 (Two-Tier Settings Boundary)**: Control-plane settings mutations MUST validate against the user-tier allowlist (`assert_user_tier`), rejecting arbitrary injection into internal runtime parameters.
- **NFR-S6 (Placeholder Sanitization)**: Webhook template rendering strips any unexpanded `{token}` placeholders before transmission to prevent template leakage or malformed payloads.

## 3. Reliability & Resilience
- **NFR-R1 (Atomic Persistence)**: Every JSON/TOML configuration, state file, and encrypted archive write uses temp-file + `fsync` (where applicable) + atomic rename (`os.replace`) with short retry windows on Windows file locks (`REPLACE_TRIES = 4`, `REPLACE_WAIT = 0.03s`).
- **NFR-R2 (Fail-Closed Automation)**: Unknown quest text, unconfirmed message deliveries, stale/deleted boss cards (`404` / `10008`), or corrupted backup headers halt only the affected action instead of issuing blind destructive commands.
- **NFR-R3 (Graceful Shutdown & WAL Checkpointing)**: Before clean exit (`75` or termination), close AutoVote clients and bot HTTP/gateway sessions, flush debounced JSON writers, stop batched SQLite workers, and execute `PRAGMA wal_checkpoint(TRUNCATE)`.
- **NFR-R4 (Cross-Loop & Thread Safety)**: Shared coordinators (`BossCoordinator`, `QuestCoordinator`, `WaveShield`, `ReconnectGovernor`, `GlobalRateLimiter`, `EcoState`, `DropQuotaTracker`, `SessionCycle`) guard mutable state with explicit locks and never assume a single asyncio loop.

## 4. Compatibility & Maintainability
- **NFR-C1 (Cross-Platform Path Discipline)**: All filesystem operations use platform-neutral path abstraction so identical domain logic operates on Windows, Linux/Debian, and Android Termux.
- **NFR-C2 (Graceful Capability Degradation)**: Absence of Tesseract OCR degrades cleanly to Component V2 text mode; absence of ONNX runtime on constrained ARM devices falls back to web/manual captcha resolution; low-RAM hosts skip headless Chromium in favor of pure HTTP voting.
- **NFR-C3 (Cyclic-Import-Free Web Composition)**: Control-plane feature blueprints receive explicit dependency injection contracts rather than importing the monolithic application host module.
- **NFR-C4 (Schema Migration Safety)**: Legacy storage files and configuration schemas migrate non-destructively (atomic rename when destination does not exist; explicit field mapping for deprecated config keys such as boss guild filters).

## 5. Localization & Accessibility
- **NFR-L1 (Bilingual Control Plane)**: UI labels, preset descriptions, and modal confirmations maintain synchronized English (`en`) and Vietnamese (`vi`) dictionaries.
- **NFR-L2 (Responsive Viewport Support)**: Control-plane views remain operable on desktop displays and narrow mobile viewports (`<= 900px`).
