# `core/session_cycle` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Session cycling: scheduled fleet rest followed by clean exit-75 restart & resume.

## 2. Design Invariants & Contracts
- Transitions `idle -> armed -> resting -> restarted` and terminates with intentional exit code **`75`**.
- Calls `standby.persist_for_restart()` first so flagged (`captcha`, `banned`, `fatal`) accounts are excluded from automatic restart.
- Closes AutoVote clients, bot HTTP/gateway sessions, stops `BatchedSQLiteWorker`, checkpoints SQLite WAL (`TRUNCATE`), and flushes all debounced writers before exiting.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `RESTART_EXIT_CODE` | `75` |
| `TICK_SECONDS` | `1.0` |
| `BACKUP_AFTER_SECONDS` | `120.0` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `SessionCycle`
Manage scheduled idle/rest windows and clean process restarts (exit code 75).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, rest_minutes, restart_after_rest, clock, restart_fn)` | — |
| `configure(self, rest_minutes, restart_after_rest, after_minutes)` | — |
| `arm_after(self, minutes, now)` | Schedule entry into resting mode after `minutes` of active runtime. |
| `arm_from_config(self, sc_cfg, now, start_ticker)` | Configure and start scheduled session cycling from settings when enabled. |
| `begin_rest(self, now, seconds)` | — |
| `is_resting(self, now)` | Return True while the session cycle is actively in the `resting` state. |
| `hold(self, reason)` | Hold session restart when flagged/captcha accounts require operator attention. |
| `settle(self)` | — |
| `run_now(self, manual)` | — |
| `request_restart(self, manual, bots)` | Immediately persist clean accounts and trigger an exit-75 restart. |
| `cancel(self)` | — |
| `tick(self, now)` | — |
| `snapshot(self)` | — |
| `start_ticker(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_resting(now)` | Return True when the global session cycle is actively in rest mode. |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`modules`](../modules/README.md), [`utils`](../utils/README.md)

## 6. Architectural Cross-References
- [Session Cycle State Diagram](../architecture/diagrams/08-session-cycle-and-restart.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
