# `utils/vote_pacer` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Thread-safe bounded concurrency vote pacer.

## 2. Public Interface Contract (Declarative Signatures)
### Class `VotePacer`
Coordinate vote dispatch across threads/event-loops.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, stack_size, stagger_min, stagger_max)` | — |
| `active_count(self)` | — |
| `update_limits(self, stack_size, stagger_min, stagger_max)` | — |
| `stack_size(self)` | — |
| `async slot(self, check_stopped)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `get_or_create_pacer(stack_size, stagger_min, stagger_max)` | — |
| `reset_global_pacer()` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
