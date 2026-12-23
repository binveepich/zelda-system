# `cogs/sell_sac` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `SellSac`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async register_actions(self)` | — |
| `async cog_load(self)` | — |
| `async cog_unload(self)` | — |
| `async main_loop(self)` | — |
| `async on_message(self, message)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
