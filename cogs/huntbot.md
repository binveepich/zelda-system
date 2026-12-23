# `cogs/huntbot` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
 HuntBot Cog — strictly isolated from Bot-Suspicion Security Captcha: - Handles HuntBot status, essence trait upgrades, and HuntBot password prompts inline - Never calls bot.pause("captcha") and never triggers WaveShield fleet holds - On password solve failure/timeout, backs off ONLY the HuntBot schedule timer

## 2. Design Invariants & Contracts
- Strict isolation invariant: HuntBot `BEEP BOOP` prompts NEVER set `captcha_flag`, NEVER call `bot.pause('captcha')`, and NEVER notify `WaveShield`.
- Timer precedence: active `cooldown_until > now` overrides `_next_run_at` and `DEFAULT_CHECK_INTERVAL (900.0s)`.
- Short scheduled `_next_run_at > now` (`20s` post-return, `60s` status probe, `120s` confirm recheck, or password/cowoncy backoff) is preserved across `trigger_action()` without locking `is_busy = True`.
- Duration parser strips markdown tokens (`*_~` and backticks), emoji/mention tags, and anchors on phrases (`I will be back in ...`, `remaining: ...`) or Discord `<t:UNIX:R>` timestamps.
- Config reloads preserve active `cooldown_until`; cowoncy/password failures back off HuntBot only.

## 3. Public Interface Contract (Declarative Signatures)
### Class `HuntBot`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `get_status_summary(self, now)` | Return live HuntBot status/schedule summary for dashboard and telemetry. |
| `trigger_action(self)` | — |
| `async register_actions(self)` | — |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `parse_huntbot_remaining_seconds(content, now)` | Parse exact remaining HuntBot seconds from OwO text (Xd Xh Ym Zs or <t:...:R>). |
| `async setup(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`modules.huntbot_manager`](../modules/huntbot_manager.md), [`modules.huntbot_solver`](../modules/huntbot_solver.md)
- **External Library Roles**: `discord`

## 5. Architectural Cross-References
- [ADR-0004: Strict HuntBot & Captcha Isolation](../architecture/decisions/0004-strict-huntbot-and-captcha-isolation.md)
- [HuntBot State Machine Diagram](../architecture/diagrams/05-huntbot-state-machine.mmd)
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
