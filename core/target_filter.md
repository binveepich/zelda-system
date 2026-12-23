# `core/target_filter` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Pre-dispatch gateway event filter for multi-account efficiency.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `OWO_BOT_ID` | `408785106942164992` |
| `REACTION_BOT_ID` | `519287796549156864` |
| `FEATURE_IDS_CACHE_TTL` | `3.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `parse_raw_gateway_payload(raw_msg)` | Decode raw Discord gateway JSON once per frame across bot and cog listeners. |
| `invalidate_feature_ids_cache(bot)` | Invalidate cached feature-channel IDs globally or for a single bot instance. |
| `lean_on(bot)` | — |
| `wanted(bot, channel_id, in_guild, author_id)` | Return True when an event should be dispatched to cog listeners. |
| `raw_message_wanted(bot, data)` | — |
| `message_wanted(bot, message)` | — |
| `event_wanted(bot, event, args)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](defaults.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
