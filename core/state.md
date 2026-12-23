# `core/state` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal core orchestration layer component for Zelda System.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `STATS_DEBOUNCE_SECONDS` | `1.5` |
| `MAX_ACCOUNT_LOGS` | `250` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `get_empty_stats()` | — |
| `resolve_account_cash(st)` | Resolve account balance across `cash`, `current_cash`, and `balance` keys. |
| `update_account_cash(user_id, amount, record_history, save)` | Update balance fields (`cash`, `current_cash`, `balance`) and optionally persist. |
| `schedule_save_account_stats(delay)` | Coalesce stats persistence requests onto a background writer thread. |
| `flush_account_stats(timeout)` | Immediately persist any pending debounced account stats snapshot. |
| `shutdown_account_stats(timeout)` | Flush pending stats writes and stop the background stats writer thread. |
| `save_account_stats()` | — |
| `load_account_stats()` | — |
| `get_command_logs(limit)` | Return newest-first fleet log entries cleanly under `_log_lock`. |
| `get_account_logs(uid, limit)` | Return newest-first per-account log entries from the dedicated bounded ring buffer. |
| `get_full_session_history(limit, newest_first)` | Return a thread-safe snapshot of `full_session_history`. |
| `get_log_counts()` | Return `(len(command_logs), len(full_session_history))` safely. |
| `log_command(type, message, status, bot_name, bot_id)` | — |
| `record_snapshot(user_id)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](defaults.md), [`utils.atomic_io`](../utils/atomic_io.md), [`utils.history_tracker`](../utils/history_tracker.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
