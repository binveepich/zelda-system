# `cogs/security` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `Security`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async cog_unload(self)` | — |
| `async record_captcha_solve(self, captcha_kind, solve_method, solved_result, emit_webhook)` | Record solve metadata on the active challenge and optionally emit the deduplicated webhook. |
| `async register_actions(self)` | — |
| `async play_beep(self)` | — |
| `async on_message(self, message)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`component_v2_zelda.parser`](../component_v2_zelda/parser.md), [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`modules.webhook_manager`](../modules/webhook_manager.md)
- **External Library Roles**: `discord`, `plyer`, `requests`, `unicodedata`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
