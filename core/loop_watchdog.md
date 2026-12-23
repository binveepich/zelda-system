# `core/loop_watchdog` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Sample stack frames when an account event loop stalls for >5s (never reads locals).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `HEARTBEAT_SECONDS` | `0.5` |
| `TICK_SECONDS` | `1.0` |
| `REPEAT_SECONDS` | `30.0` |
| `STACK_FRAMES` | `12` |
| `DEFAULT_BLOCKED_AFTER` | `5.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `LoopWatchdog`
Daemon monitor that detects blocked asyncio event loops via heartbeat staleness.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, blocked_after, tick_seconds, repeat_seconds, frames_fn, clock)` | — |
| `register(self, bot, thread_id)` | — |
| `unregister(self, bot)` | — |
| `start(self)` | — |
| `stop(self, timeout)` | — |
| `check(self, now)` | Run one pass over registered bots; returns list of blocked reports emitted. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async run_heartbeat(bot)` | Stamp `bot.loop_heartbeat_at` every HEARTBEAT_SECONDS while active. |
| `stack_text(frame)` | Format innermost STACK_FRAMES as `file:line func` without local variables. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`modules.file_logger`](../modules/file_logger.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
