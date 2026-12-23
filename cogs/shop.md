# `cogs/shop` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `Shop`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `normalize_items(raw_items)` | Normalize configured shop items into `(ring_ids_1_to_7, buy_weapon_crate_100)`.  Accepts int, numeric str, or iterable of ints/strings. Invalid entries are ignored. |
| `async on_message(self, message)` | — |
| `async register_actions(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`cogs.weapon`](weapon.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
