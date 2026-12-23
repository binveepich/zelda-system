# 11. Risks and Technical Debt (arc42 §11)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

This register records real architectural risks, external dependencies, and uncalibrated assumptions transparently.

| ID | Risk / Debt | Impact | Mitigation / Status |
| :--- | :--- | :--- | :--- |
| **RD-01** | **Upstream OwO UI / Copy Drift**: OwO regularly changes Component V2 structures, PNG board layouts, ephemeral messages, and button labels. | High | Hybrid `v2_text` + 2-pass OCR extraction, nonce/gateway click confirmation, fail-closed reroll guards, and centralized regex/pattern modules. |
| **RD-02** | **Single-Process Fault Blast Radius**: Running up to 100 accounts in one host process means an unhandled C-extension/ONNX crash or extreme memory spike affects the entire fleet. | High | Shared CPU ONNX session, `MemoryWatchdog` + GC freeze, `LoopWatchdog` (`>5s`), external supervisor restart-on-exit-`75`, and `resume_accounts.json` continuity. |
| **RD-03** | **Monolithic Host Web Module**: A large central web host file handles core dashboard routes while newer routes live in a dependency-injected blueprint (`web_routes`). | Medium | Ongoing modular extraction via `Deps` contract; new endpoints belong in decoupled blueprints. |
| **RD-04** | **Build Label Drift Across Visual Assets**: Showcase artwork embeds `Build b306`, while an internal webhook constant may lag behind the latest packaged release (`b421`). | Low | Explicitly noted in `README.md`; future re-implementations should source the build label from a single generated version metadata file. |
| **RD-05** | **Uncalibrated Heuristics**: `1800 MB` RAM threshold for headless browser voting, `200–400+` Hunt Risk-Zone brackets, `20–40m` WaveShield holds, and `3 req/s` webhook ceiling are practical operational heuristics — not formally guaranteed external SLA bounds. | Medium | Keep all thresholds configurable inside core tuning or user settings and monitor real telemetry when re-implementing. |
| **RD-06** | **AutoVote Direct Egress Fallback**: When `proxies.txt` is empty, AutoVote falls back to the host's primary IP, creating potential IP correlation across rapid votes. | Medium | Documented explicitly; operators requiring strict isolation should populate `proxies.txt` with healthy pool entries. |
| **RD-07** | **Legacy Dual-Key Balance Shape**: `account_stats` retains `cash`, `current_cash`, and `balance` keys simultaneously for backward compatibility (`resolve_account_cash`). | Low | Re-implementations should normalize to a single canonical integer `balance` field with versioned serialization. |
| **RD-08** | **Third-Party Captcha & Platform Availability**: External captcha APIs, Turnstile challenges, and Discord gateway policies can change independently of Zelda System. | High | Multi-tier fallback chain, resilient balance probes distinguishing transient network failures from zero credits, and manual operator escalation UI. |
