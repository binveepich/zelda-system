# `cogs/cookie` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System - Daily Cookie Cog with Post-Reset Hold & Level-Prioritized Quest Slots

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `POST_RESET_HOLD_SECONDS` | `600.0` |
| `STARTUP_QUEST_HOLD_SECONDS` | `45.0` |
| `HOLD_POLL_SECONDS` | `(60.0, 90.0)` |
| `NO_TARGET_BACKOFF_SECONDS` | `600.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `Cookie`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `release_pending_slot_sync(self, backoff_seconds)` | Synchronously roll back any claimed `cookie_by` slot and clear lockout state. |
| `async release_pending_slot(self, backoff_seconds)` | Roll back any claimed `cookie_by` slot if a dispatch fails or is rejected. |
| `async resolve_cookie_target(self, now, hold_seconds)` | Select a level-prioritized cookie quest slot, enforce startup/post-reset holds, or select a validated non-bot peer. |
| `nudge_from_checklist(self, now)` | Unlock a stale local cookie cooldown when OwO Daily Checklist confirms cookie is 0/1. |
| `nudge_for_quest_slot(self, now)` | Wake up a held/idle sibling Cookie cog immediately when a peer registers a cookie_by quest slot. |
| `trigger_action(self)` | — |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |
| `async register_actions(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`utils.atomic_io`](../utils/atomic_io.md)
- **External Library Roles**: `discord`

## 5. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
