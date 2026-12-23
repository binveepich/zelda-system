# `core/memory_watchdog` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Process memory, object-census, and gc.freeze() watchdog.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `TICK_SECONDS` | `30.0` |
| `FREEZE_AFTER_SECONDS` | `300.0` |
| `DEFAULT_LOG_EVERY_MINUTES` | `10.0` |
| `DEFAULT_REFREEZE_MINUTES` | `60.0` |
| `DEFAULT_WARN_PERCENT` | `80.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `MemoryWatchdog`
Tracks fleet RSS/caches and runs gc.freeze() 5 minutes after startup.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, enabled, log_every_minutes, warn_percent, gc_freeze_enabled, gc_refreeze_minutes, freeze_after_seconds, clients_fn, ...)` | — |
| `format_line(self, status, total, bots, up)` | — |
| `tick(self)` | — |
| `start(self)` | — |
| `stop(self, timeout)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `read_status(path)` | Return `{"rss", "peak", "swap"}` in bytes on Linux/ProcFS or Windows. |
| `mem_total(path)` | — |
| `client_up(bot)` | — |
| `census(bots)` | Count internal discord.py-self caches and asyncio tasks across fleet instances. |
| `start(settings)` | — |
| `stop(timeout)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`modules.file_logger`](../modules/file_logger.md)
- **External Library Roles**: `ctypes`

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
