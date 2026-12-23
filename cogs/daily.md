# `cogs/daily` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `Daily`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `trigger_action(self)` | — |
| `async register_actions(self)` | — |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`utils.atomic_io`](../utils/atomic_io.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
