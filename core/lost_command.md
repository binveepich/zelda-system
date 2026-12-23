# `core/lost_command` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Recover a hunt or battle command that silently fell out of the scheduler/queue cycle.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CHECK_EVERY_SECONDS` | `60.0` |
| `LOST_AFTER_SECONDS` | `300.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `LostCommandWatch`
Per-command watchdog that re-queues `cmd_id` if no activity/reply occurs for >300s.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, cmd_id, requeue, active, check_every, lost_after, clock)` | — |
| `alive(self)` | — |
| `due(self)` | — |
| `async check(self)` | — |
| `async run(self)` | — |
| `start(self)` | — |
| `stop(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_lost(bot, cmd_id)` | Return True when `cmd_id` is registered, not queued, not sending, and not awaiting reply. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
