# 09. Architecture Decisions Index (arc42 §09)

> Standard: **arc42** / **MADR 4.0.0** | Baseline: **Zelda System `Build b421`**

All significant architectural decisions are documented in [`03-decisions/`](../03-decisions/) using **MADR 4.0.0** with YAML RACI metadata and explicit rejected alternatives.

| ADR | Title | Status | Key Impact |
| :--- | :--- | :--- | :--- |
| [ADR-0001](../03-decisions/0001-asyncio-multi-account-orchestration.md) | Single-Process Asyncio Multi-Account Orchestration | Accepted | Enables 2–100 accounts on constrained hardware with wave startup and shared singletons. |
| [ADR-0002](../03-decisions/0002-hybrid-quest-text-and-ocr-pipeline.md) | Hybrid Component V2 Text + Disk-Staged Two-Pass OCR | Accepted | Zero blind misses across both text-card and PNG-card OwO accounts with immediate staging cleanup. |
| [ADR-0003](../03-decisions/0003-two-tier-config-and-sparse-overrides.md) | Two-Tier Configuration & Sparse Per-Account Overrides | Accepted | Stops config bloat, protects internal constants, and enables non-destructive presets. |
| [ADR-0004](../03-decisions/0004-strict-huntbot-and-captcha-isolation.md) | Strict Isolation Between HuntBot Prompts & Security Captchas | Accepted | Eliminates false `WaveShield` storms and keeps cooldown vs recheck timers cleanly decoupled. |
| [ADR-0005](../03-decisions/0005-shared-channel-boss-coordinator.md) | Process-Wide Shared-Channel Guild Boss Coordinator | Accepted | Eliminates races, protects quest holders, adds `pending_turns()`, `404` eviction, and `429` backoff. |
| [ADR-0006](../03-decisions/0006-batched-sqlite-wal-writer-and-money-ledger.md) | Dedicated Batched SQLite WAL Writer & Money Ledger | Accepted | Prevents event-loop blocking and SQLite lock contention across up to 100 accounts. |
| [ADR-0007](../03-decisions/0007-tiered-captcha-solver-and-wave-shield.md) | Tiered Captcha Solver & Fleet-Wide Wave Shield | Accepted | Balances local CPU ONNX speed with 4 fallback web providers and coordinated burst dampening. |
| [ADR-0008](../03-decisions/0008-encrypted-zbak-backup-format.md) | Password-Derived `ZBAK1` (`AES-256-GCM`) Backup Format | Accepted | Provides authenticated, tamper-evident, atomic configuration backup archives. |
