# `cogs/gems` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `ZeldaGems`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `convert_small_numbers(self, text)` | — |
| `find_box_items_available(self, content)` | — |
| `find_gems_available(self, content)` | — |
| `find_gems_to_use(self, available, target_types)` | — |
| `async on_message(self, message)` | — |
| `async register_actions(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
