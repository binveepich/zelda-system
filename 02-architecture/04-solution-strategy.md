# 04. Solution Strategy (arc42 §04)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## Core Architectural Decisions & Rationale

1. **Cooperative Per-Account Loops + Thread-Safe Process Coordinators**: Each account runs an asynchronous client loop for low-latency gateway processing, while cross-account concerns (`BossCoordinator`, `QuestCoordinator`, `WaveShield`, `ReconnectGovernor`, `GlobalRateLimiter`, `SessionCycle`) sit in lock-guarded process-wide singletons. *(See ADR-0001, ADR-0005, ADR-0007.)*
2. **Dedicated Background Writers Over Shared Locks**: High-frequency telemetry and SQLite persistence avoid holding event loops by delegating to:
   - `BatchedSQLiteWorker` (groups up to `200` writes per transaction using savepoints + `WAL` mode). *(See ADR-0006.)*
   - Debounced stats writer thread (`1.5s` coalescing window) with atomic temp-file replacement.
   - Dedicated `WebhookSender` worker sharing a single HTTP session and `GlobalRateLimiter` (`3.0 req/s`).
3. **Hybrid Extraction Strategy (Structured V2 Text → Disk-Staged 2-Pass OCR)**: Always prefer native Component V2 multiline text when present; fall back seamlessly to ephemeral PNG fetch + `3x` upscale + two-pass OCR (`--psm 4` semantics + `--psm 11` `x/y` progress) before deleting staging files. *(See ADR-0002.)*
4. **Strict Failure Domain Isolation**:
   - `HuntBot` password failures back off only HuntBot timers — never pausing farming or firing `WaveShield`. *(See ADR-0004.)*
   - Boss channel `429`/slowmode penalties back off only boss channel refreshes — never pausing `hunt`/`battle`. *(See ADR-0005.)*
   - AutoVote runs completely outside the main farm command queue and selects from the randomized proxy pool independently of the account's dedicated proxy.
5. **Two-Tier Configuration + Sparse Overrides + Non-Destructive Preset Overlays**: Keeps user-editable configs compact and prevents internal tuning drift; allows instant switching between `eco`/`farm` strategies without erasing user defaults. *(See ADR-0003.)*
6. **Defense-in-Depth Security & Redaction**: Password hashing (`scrypt`/PBKDF2), constant-time dummy verification, RBAC (`admin`/`operator`), masked API outputs, strict user-tier config allowlist, `redact_secrets()` logging/webhook filter, and `ZBAK1` (`AES-256-GCM`) encrypted backups. *(See ADR-0008.)*
7. **Acyclic Web Platform Composition**: Control-plane feature routes are packaged as a dependency-injected blueprint (`Deps` contract) decoupled from the host web server module.
