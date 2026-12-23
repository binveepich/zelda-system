# `core/boss_coordinator` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Shared-channel Guild Boss Fleet Coordinator.  Coordinates accounts in the same boss channel so they never race blindly: - Accounts holding an active Boss Quest engage first in a tight burst (0.3s-1.0s spacing) plus extra ticket prompts when their quest still needs tickets. - Non-quest accounts yield while any active quest-holder is queued, then engage ordered from highest level to lowest level (maximizing reward tiers). - Tracks stale boss cards (> 10 minutes without interaction) and coordinates a single `owo boss` refresh per cooldown window.

## 2. Design Invariants & Contracts
- Turn priority key is `(0 if quest_need > 0 else 1, -level, str(id))` — active Boss Quest holders always attack before non-quest accounts.
- Thread-safe `pending_turns(battle_id, now)` evaluates both `'first'` turns and `'extra'` ticket grace windows (`TURN_GRACE_SECONDS = 30.0`, `EXTRA_AFTER_FIRST_SECONDS = 5.0`).
- `claim_channel_refresh()` enforces a single fleet-wide refresh per `300s` window with a `30s` in-flight guard.
- `evict_message()` marks deleted/HTTP `404` (`10008`) boss cards `over=True` and caches them for `3600s`.
- `record_channel_429()` scopes backoff (`60–600s`) strictly to boss channel refreshes — never pausing `hunt` or `battle`.
- Button matching excludes `no`, `cancel`, `inspect`, and `leaderboard` controls.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `QUEST_STEP_SECONDS` | `(0.3, 1.0)` |
| `FIGHT_STEP_SECONDS` | `(1.0, 3.0)` |
| `EXTRA_AFTER_FIRST_SECONDS` | `5.0` |
| `RELEASE_LEAD_SECONDS` | `4.0` |
| `TURN_GRACE_SECONDS` | `30.0` |
| `SAFETY_SECONDS` | `120.0` |
| `STALE_CARD_SECONDS` | `600.0` |
| `REFRESH_SECONDS` | `300.0` |
| `CHANNEL_REFRESH_COOLDOWN_SECONDS` | `300.0` |
| `CHANNEL_REFRESH_INFLIGHT_TIMEOUT` | `30.0` |
| `CHANNEL_429_MIN_BACKOFF_SECONDS` | `60.0` |
| `CHANNEL_429_MAX_BACKOFF_SECONDS` | `600.0` |
| `EVICTED_MESSAGE_TTL_SECONDS` | `3600.0` |
| `CONFIRM_LABELS` | `('yes', 'confirm', 'use', 'fight', 'ok', 'sure', 'continue')` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `BossCoordinator`
Process-wide, thread-safe coordinator for shared boss channels.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, rng)` | — |
| `evict_message(self, message_id, plan_key, now)` | Immediately evict a deleted/404 boss card message fleet-wide. |
| `is_message_evicted(self, message_id, now)` | Return True if `message_id` was evicted (e.g. HTTP 404 / 10008 Unknown Message). |
| `record_channel_429(self, channel_id, retry_after, now)` | Record a Discord 429 / slowmode penalty on `channel_id` and return backoff duration. |
| `channel_backoff_remaining(self, channel_id, now)` | Return remaining 429/slowmode backoff seconds for `channel_id`. |
| `is_channel_backed_off(self, channel_id, now)` | — |
| `claim_channel_refresh(self, channel_id, plan_key, now, cooldown)` | Fleet-wide per-channel refresh gate with in-flight guard and 429 backoff. |
| `finish_channel_refresh(self, channel_id, ok, retry_after, now)` | Release the per-channel in-flight guard and update 429/strike tracking. |
| `boss_seen(self, shared, runs_away)` | — |
| `boss_over(self, shared)` | — |
| `plan(self, battle_id, runs_away, accounts, now)` | Create or update the turn plan for `battle_id`. Returns True if newly created. |
| `is_held(self, battle_id, account_id)` | Return True while a non-quest account must yield to quest-holding accounts. |
| `claim_refresh(self, battle_id, now)` | Return True for at most one caller per channel/plan cooldown window to send `owo boss`. |
| `turn_done(self, battle_id, account_id, extra)` | — |
| `mark_over(self, battle_id)` | — |
| `is_over(self, battle_id)` | — |
| `pending_turns(self, battle_id, now)` | Return True while `battle_id` is live and still has unfinished planned fight turns. |
| `in_turn(self, account_id, now)` | Return True while `account_id` has an unfinished fight turn on a live boss. |
| `delay_for(self, battle_id, account_id, extra, now)` | Seconds until `account_id`'s turn, or None when held/outside fight window. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `fight_order(accounts)` | Order participant IDs: Boss Quest holders first, then highest level to lowest. |
| `confirm_button(buttons)` | Return clickable yes/confirm button from OwO's extra boss ticket prompt. |
| `is_card_stale(card_ts, now, stale_after)` | Return True if a boss card is older than `stale_after` seconds (default 600s / 10m). |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 6. Architectural Cross-References
- [ADR-0005: Shared-Channel Boss Coordinator](../architecture/decisions/0005-shared-channel-boss-coordinator.md)
- [Boss Coordinator State Diagram](../architecture/diagrams/04-boss-coordinator-state.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
