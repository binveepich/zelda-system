# `core/battle_friend` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Kranus-grade send-confirmed mutual pairing for OwO 'Battle with a friend' quests.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `SEND_TIMEOUT` | `120.0` |
| `ACCEPT_DELAY` | `(3.0, 5.0)` |
| `BETWEEN_BATTLES` | `(8.0, 12.0)` |
| `SAME_PARTNER_GAP` | `16.0` |
| `CHALLENGE_WAIT` | `12.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_duel_active(owner_id)` | Return True while `battle_friend.run_session` actively manages accept flow for `owner_id`. |
| `resolve_duel_channel(owner, partner)` | Resolve the shared channel where `partner` and `owner` can exchange friend battles. |
| `classify_reply(content)` | Classify an OwO Bot battle-friend reply. |
| `async wait_challenge(owner, partner, channel_id, timeout)` | Wait for OwO's challenge embed/prompt on `owner` before replying with `owo ab`. |
| `async park_farm_battles(partners, wait_seconds)` | Park partners' normal farm `battle` command while friend-battle duels run. |
| `unpark_farm_battles(partners)` | Clear `bf_reserved` once friend-battle duels complete or abort. |
| `can_partner(bot, owner_id, channel_id)` | True when `bot` is an active, unpaused farm account that can post in `channel_id`. |
| `needs_friend_battle(bot)` | True when `bot` has an unfinished 'Battle with a friend' quest of its own. |
| `reserve_partners(owner, bots, channel_id, count, rng)` | Reserve up to `count` partners, prioritizing peers that also need `battle_friend`. |
| `release(owner, partners)` | — |
| `async send_confirmed(bot, content, channel_id, cmd_id, quest_help, timeout)` | Queue `content` on `bot` and await Discord send confirmation via `sent_event`. |
| `async send_on_other_loop(bot, content, channel_id, cmd_id, quest_help, timeout)` | Execute `send_confirmed` on `bot.loop` if distinct from the running loop, else await directly. |
| `async run_session(owner, partners, needed, channel_id, log, sleep, rng, send_partner, ...)` | Run up to `needed` duels: park farm battles, send challenge, wait for OwO prompt, then send `owo ab`. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
