# `cogs/c_p` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System - Curse & Pray Cog with Cross-Account Quest Help Hook

## 2. Public Interface Contract (Declarative Signatures)
### Class `ZeldaCursePray`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async refresh_delay(self)` | Apply adaptive slowdown to `cursepray` scheduler entry when enabled. |
| `note_pre_send(self)` | Increment dispatch sequence immediately before channel.send() for pray/curse. |
| `trigger_action(self, _from_response)` | — |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |
| `async register_actions(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`utils.atomic_io`](../utils/atomic_io.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
