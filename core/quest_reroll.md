# `core/quest_reroll` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Safe Quest Auto-Reroll with row-shift protection and post-reroll board verification.

## 2. Design Invariants & Contracts
- 6-layer safety guard: (1) block blind `0/0` rerolls, (2) block locked quests, (3) enforce `progress < reroll_max_progress_pct (20%)`, (4) protect rewards `>= reroll_protect_reward_cowoncy (1000)`, (5) block when unclaimed finished quests exist (prevents row-shift index errors), (6) verify clickable Component V2 `Reroll` button and exhausted limits.
- Tracks stalled quests (`STUCK_HOURS = 6.0`) and blocked quests (`BLOCKED_REROLL_HOURS = 3.0`) inside `ProgressTracker`.
- Schedules `POST_REROLL_RESWEEP_DELAY = 6.0s` after any executed reroll to verify the fresh board state.
- All daily reroll traces align to `America/Los_Angeles` inside `data/quest_rerolls.json`.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `STUCK_HOURS` | `6.0` |
| `BLOCKED_REROLL_HOURS` | `3.0` |
| `BOARD_STALE_SECONDS` | `7200.0` |
| `POST_REROLL_RESWEEP_DELAY` | `6.0` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `ProgressTracker`
Track per-quest progress timestamps to detect stalled or >3h blocked quests.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `update(self, rows, now)` | — |
| `stuck_for(self, row, now)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `row_key(row)` | Normalize a quest row to a comparable `(description, total)` key. |
| `pick_reroll(rows, tracker, now, stuck_hours, blocked_hours, blocked, claimed_recent)` | Return the 1-based slot to reroll on the Quests board, or None.  Safety rule: never reroll when `claimed_recent` is True or any row is completed, because claiming completed quests shifts remaining row indices.  Priority: 1. Unsupported / unhandled quest (`handled == False`) 2. Blocked quest (explici |
| `verify(before, target_pos, after)` | Verify the post-reroll quest board.  Returns: `"ok"` if target quest left the board, `"wrong"` if target remained AND another row disappeared (row mismatch!), `"unclear"` otherwise. |
| `used_today(user_id, day, path)` | — |
| `note_used(user_id, day, path)` | — |
| `disable_session(user_id, reason)` | Disable auto-reroll for this account in the current process session. |
| `is_session_disabled(user_id)` | — |
| `session_disable_reason(user_id)` | — |
| `reset_session(user_id)` | — |
| `disable(user_id, reason, path)` | Disable auto-reroll both for the session and in optional persisted store. |
| `is_disabled(user_id, path)` | — |
| `current_owo_day(now)` | Return the current OwO Bot reset day (`YYYY-MM-DD` in `America/Los_Angeles`). |
| `get_board_lock(bot)` | Return the shared per-account `asyncio.Lock` serializing quest board mutations. |
| `get_locked_slots(bot, owo_day)` | Return 1-based quest slot numbers marked locked for `owo_day`. |
| `mark_slot_locked(bot, slot, owo_day)` | Mark `slot` as locked for `owo_day` and sync `bot.stats` quest rows. |
| `evaluate_quest_solvability(row, bot, fleet_bots, now)` | Classify quest solvability, live availability, reason, and high-level category. |
| `pick_smart_reroll_decision(rows, bot, fleet_bots, tracker, now, config, owo_day, reroll_available, ...)` | Select the safest quest slot to auto-reroll under all 6 safety guardrails. |
| `pick_smart_reroll(rows)` | Convenience wrapper returning just the 1-based slot selected by :func:`pick_smart_reroll_decision`. |
| `get_reroll_status(bot, owo_day)` | Return structured per-account Quest reroll availability and safety status. |
| `handle_reroll_reply_text(bot, text, message_id, owo_day)` | Process OwO Bot replies to `owo quest rr <slot>` (locked / exhausted). |
| `async request_slot_reroll(bot, slot, force, resweep_delay)` | Validate, enqueue `owo quest rr <slot>`, persist usage, and schedule a +6s re-sweep. |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md)

## 6. Architectural Cross-References
- [ADR-0002: Hybrid Quest & OCR Pipeline](../architecture/decisions/0002-hybrid-quest-text-and-ocr-pipeline.md)
- [Quest / OCR & Reroll Flow](../architecture/diagrams/03-quest-ocr-and-reroll-flow.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
