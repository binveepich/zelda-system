# `component_v2_zelda/interactions` — Architecture Specification

> **Subsystem**: Component V2 Adapter | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal component v2 adapter component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `InteractionManager`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async click_button(self, custom_id, message, guild_id, return_detail)` | — |
| `async click_button_raw(self, custom_id, message_id, channel_id, author_id, guild_id, flags, return_detail, ...)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `generate_nonce()` | Return a Discord-compatible snowflake nonce string for interaction requests. |
| `setup_interactions(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `aiohttp`, `uuid`

## 4. Architectural Cross-References
- [Subsystem Index (`component_v2_zelda/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
