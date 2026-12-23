# 10. Quality Requirements (arc42 §10)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## 1. Quality Tree

```text
Zelda System Quality
├── Safety & Privacy
│   ├── Zero real-IP / token leak via proxy isolation
│   ├── Redacted API, log, and webhook boundaries
│   └── Authenticated encrypted backups (ZBAK1)
├── Reliability & Fault Isolation
│   ├── HuntBot failure != Security captcha pause
│   ├── Boss 429 != Hunt/Battle stall
│   ├── AutoVote failure != Farm queue stall
│   └── Clean exit-75 restart + WAL checkpoint + flagged-UID exclusion
├── Correctness & Determinism
│   ├── Guild-bounded cross-account coordination
│   ├── 6-layer quest reroll guard against row shifts & blind clicks
│   └── Level 1..99 daily money limits + SQLite UNIQUE ledger
├── Efficiency & Portability
│   ├── Shared CPU ONNX session & batched SQLite writer (<= 200 ops/commit)
│   ├── Disk-staged OCR cleanup & debounced stats persistence
│   └── Graceful degradation on headless Linux and ARM64 Termux
└── Operability & UX
    ├── Bilingual (ENG/VNM), responsive mobile (<= 900px) control plane
    └── Non-destructive built-in presets + editable custom presets
```

## 2. Key Quality Scenarios

| ID | Quality Attribute | Stimulus | Expected Architectural Response |
| :--- | :--- | :--- | :--- |
| **QS-01** | Fault Isolation | Three distinct accounts trigger bot-suspicion captcha within `4` minutes. | `WaveShield` pauses non-flagged active siblings (`wave_hold`) for `20–40m`, then resumes staggered over `10m`; HuntBot password prompts never contribute to this counter. |
| **QS-02** | Reliability | A boss card is deleted externally and returns HTTP `404` (`10008`). | `BossCoordinator.evict_message()` marks plan `over=True` and caches message ID for `3600s` so sibling accounts skip redundant failed clicks. |
| **QS-03** | Correctness | HuntBot returns `"I AM BACK WITH ..."` followed immediately by a scheduler `trigger_action()`. | `_next_run_at` (`20s` restart delay) is preserved instead of resetting to `900s` or locking `is_busy = True`. |
| **QS-04** | Correctness | An account has an unclaimed completed quest above an unsolvable quest slot. | Auto-Reroll Guard layer 5 blocks reroll to prevent button index row-shift errors until the completed slot is claimed. |
| **QS-05** | Security | An `operator` or anonymous client requests `/api/accounts/list` or `/api/system/log-bundle`. | Anonymous requests receive HTTP `401`; authorized responses return masked previews and redacted logs with zero raw tokens, proxy credentials, or API keys. |
| **QS-06** | Durability | Session cycle completes rest and triggers exit `75` while `150` SQLite telemetry writes are queued. | `shutdown_workers()` drains queued batches, executes `PRAGMA wal_checkpoint(TRUNCATE)`, writes non-flagged UIDs to `resume_accounts.json`, and exits `75`. |
| **QS-07** | Tamper Resistance | A single byte in a `.zbak` header or ciphertext is flipped before decryption. | `AES-256-GCM` tag verification fails closed (`DecryptError`); zero plaintext bytes are written to destination. |
