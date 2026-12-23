# `core/rest_state` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Rest timers and owed long breaks persisted to disk across restarts.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEBOUNCE_SECONDS` | `30.0` |
| `REPLACE_TRIES` | `4` |
| `REPLACE_WAIT` | `0.03` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `RestState`
Thread-safe atomic persistence for per-account break timers and owed long rests.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path, clock)` | — |
| `get(self, uid)` | — |
| `update(self, uid, force)` | — |
| `flush(self, force)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `owo_day_of(ts)` | Return ISO date string of the OwO Pacific-time day holding `ts`. |
| `owed_entry(seconds, now)` | — |
| `owed_valid(owed, now)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
