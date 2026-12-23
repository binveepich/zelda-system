# `component_v2_zelda/parser` — Architecture Specification

> **Subsystem**: Component V2 Adapter | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal component v2 adapter component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `V2Component`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, data)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `cache_raw_components(message_id, components, owner)` | Cache raw Discord Gateway Components V2 payloads in a strictly bounded LRU dict. |
| `get_raw_components(message, owner)` | Retrieve raw Components V2 data from message attributes or bounded Gateway caches. |
| `walker(components_data)` | Recursively walk all Components V2 node types and return flat list. |
| `parse_v2_message(msg_data)` | Parse a raw message dict and return flat list of V2Component. |
| `get_flattened_text(components)` | Return all readable text from text_display and section nodes, plus button labels. |
| `get_buttons(components, include_disabled)` | Return list of button V2Components. By default only enabled buttons. |
| `get_button_by_custom_id(components, custom_id, include_disabled)` | Find a specific button by custom_id. Returns None if not found or disabled. |
| `find_boss_fight_button(components, include_disabled)` | Strictly select the OwO Guild Boss Fight! button, never inspect/leaderboard/cancel. |
| `find_boss_confirm_button(components)` | Strictly select the clickable confirmation button on OwO's extra-ticket prompt. |
| `has_v2_components(raw_components)` | Return True if raw gateway components contain Components V2 node types (>= 9). |
| `get_boss_battle_id(components)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`component_v2_zelda/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
