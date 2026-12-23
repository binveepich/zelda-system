# `cogs/grinding` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `Grinding`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async refresh_command_delay(self, cmd_name)` | Re-roll `cmd_name`'s base delay and apply adaptive slowdown when enabled. |
| `async refresh_pacing_delays(self)` | Recompute delays for active hunt, battle, and owo scheduler entries. |
| `async on_command_executed(self, cmd_name)` | Refresh randomized cooldown after execution so commands never repeat as fixed metronomes. |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |
| `async register_actions(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`utils`](../utils/README.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
