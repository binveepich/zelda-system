# `core/money_flow` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Scheduled warehouse Cowoncy transfers with OwO-day limits & SQLite ledger.

## 2. Design Invariants & Contracts
- Computes randomized transfer slots inside the Pacific day window (`start + after_m` to `end - before_m`).
- Enforces level `1..99` daily `(send_limit, receive_limit)` table while preserving configured `reserve`.
- Enforces idempotent `UNIQUE(owo_day, sender_uid)` rows inside `money_transfers` and suspends receivers when `fail_streak >= DEAD_AFTER_FAILURES (2)`.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEAD_AFTER_FAILURES` | `2` |
| `CARD_TIMEOUT_SECONDS` | `90.0` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `MoneyFlowCoordinator`
Fleet warehouse Cowoncy transfer coordinator with SQLite ledger & circuit breaker.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, db_path, clock, rng)` | — |
| `is_enabled(self, bot)` | — |
| `can_send_now(self, bot, now)` | Respect every pause, captcha, standby, dormancy, or risk-rest state (never force_send). |
| `scheduled_slot(self, uid, day_iso, cfg, now)` | — |
| `async maybe_schedule_transfer(self, bot, ignore_slot, now)` | Evaluate eligibility and enqueue today's single surplus transfer to the warehouse. |
| `mark_dispatched(self, bot, sent_ok, reason)` | Record actual queue dispatch outcome so local skips never penalize warehouse health. |
| `async handle_owo_message(self, bot, message, text, is_for_me)` | Process OwO give confirmation prompts and confirmed transfer messages. |
| `check_timeout(self, bot, now)` | Detect missing card / receiver failure timeouts and trip circuit breaker at 2 failures. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `send_limit(level)` | — |
| `receive_limit(level)` | — |
| `day_window(day_iso, window_after_minutes, window_before_minutes)` | Return `(start_ts, end_ts)` UTC window inside the given OwO Pacific day. |
| `plan_slot(rng, day_iso, window_after_minutes, window_before_minutes, now)` | Return a natural randomized timestamp inside today's give window, or None if past. |
| `plan_amount(balance, reserve, send_cap, receiver_room, max_give, min_give)` | Compute safe daily transfer amount preserving `reserve` and OwO caps. |
| `parse_give_card(text)` | Parse OwO's give confirm prompt -> `(giver_uid, receiver_uid, amount)` or None. |
| `parse_give_success(text)` | Strictly parse OwO's actual transfer confirmation phrase (`sent **N cowoncy** to`). |
| `find_confirm_button(buttons)` | Return clickable green/Confirm button for an `owo give` prompt (never Cancel). |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md), [`utils`](../utils/README.md)

## 6. Architectural Cross-References
- [Money Flow Sequence Diagram](../architecture/diagrams/09-money-flow-sequence.mmd)
- [SQLite WAL Data Model (DBML)](../data/zelda_history.dbml)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
