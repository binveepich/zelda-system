# `core/quest_coordinator` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Fleet-wide multi-account QuestHandler coordinator with cross-loop locking and guild checks.

## 2. Design Invariants & Contracts
- Resolves shared help channels strictly within the requester's and helper's common Discord guild.
- Normalizes aliases `pray_by -> pray`, `curse_by -> curse`, `cookie_by -> cookie`.
- Prioritizes `cookie` recipients by highest known OwO level.
- Applies `HELP_FRESH_S = 600.0` freshness and `CLAIM_TTL_S = 120.0` reservation windows under cross-loop thread locking.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `HELP_FRESH_S` | `600.0` |
| `CLAIM_TTL_S` | `120.0` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `QuestHandler`
Global fleet coordinator synchronizing cross-account helpable quests.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `async register_helpable_quest(self, quest_detail, user_id, channel_id, guild_id)` | — |
| `prune_stale(self, max_age_seconds, max_entries, now)` | Evict completed/stale quests to prevent multi-day unbounded memory growth. |
| `async claim_quest(self, owner_user_id, quest_id, helper_user_id)` | — |
| `async release_claim(self, owner_user_id, quest_id, helper_user_id)` | — |
| `async claim_cookie_slot(self, helper_user_id, allowed_user_ids)` | Reserve one cookie help slot for `helper_user_id`, prioritized by owner's OwO level descending. |
| `release_cookie_slot_sync(self, owner_user_id, helper_user_id)` | Synchronously roll back a reserved cookie slot inside `self.lock`. |
| `async release_cookie_slot(self, owner_user_id, helper_user_id)` | Roll back a previously reserved cookie slot when sending fails or OwO rejects it. |
| `async reserve_help_dispatch(self, owner_user_id, quest_id, helper_user_id, ttl, now)` | Reserve an in-flight help dispatch slot if open capacity remains (prevents 50-100 bot pile-on). |
| `async update_progress(self, helper_user_id, owner_user_id, quest_id, amount)` | — |
| `async sync_progress(self, user_id, quest_id, current, complete)` | — |
| `async remove_quest(self, owner_user_id, quest_id)` | — |
| `get_available_quests(self, exclude_user_id, guild_id)` | — |
| `snapshot(self)` | — |
| `async find_mutual_action_partner(self, sender_bot, claim)` | Pair an `action_send` account with a same-guild sibling needing `action_receive`. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_help_quest_id(quest_id)` | — |
| `channel_guild_id(bot, channel_id)` | — |
| `bot_quest_help_channel(bot)` | — |
| `resolve_help_channel(helper_bot, owner_bot_or_id, owner_channel_id, guild_id)` | Resolve an accessible shared channel for cross-account help without crossing guilds. |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core.state`](state.md), [`utils.quest_ocr.quest_types`](../utils/quest_ocr/quest_types.md)

## 6. Architectural Cross-References
- [Quest / OCR & Reroll Flow](../architecture/diagrams/03-quest-ocr-and-reroll-flow.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
