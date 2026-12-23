# `core/deepsleep_manager` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Synchronised DeepSleep: fleet-wide pause/wake without disconnecting gateway sessions.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `STATE_SCHEMA` | `1` |
| `AWAKE` | `'awake'` |
| `SLEEPING` | `'sleeping'` |
| `STEP_SECONDS` | `1.0` |
| `POLL_SECONDS` | `1.0` |
| `WRITE_TRIES` | `5` |
| `WRITE_WAIT` | `0.05` |
| `DEFAULT_RUN_MINUTES` | `(80.0, 100.0)` |
| `DEFAULT_SLEEP_MINUTES` | `(120.0, 300.0)` |
| `DEFAULT_JITTER_SECONDS` | `(5.0, 45.0)` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `DeepSleepManager`
Shared fleet sleep/wake schedule.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, settings, path, step, poll, clock, rng)` | — |
| `configure(self, settings)` | — |
| `start(self, settings)` | — |
| `stop(self, timeout)` | — |
| `restore(self)` | — |
| `tick(self)` | — |
| `enabled(self)` | — |
| `sleeping(self)` | — |
| `cycle(self)` | — |
| `wake_delay(self, account_index)` | — |
| `release_time(self, account_index)` | — |
| `holding(self, client)` | — |
| `async wait_until_awake(self, account_index, captcha_active)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `captcha_in_progress(client)` | True while account is solving or waiting on a captcha; DeepSleep lets it finish. |
| `start(settings)` | — |
| `stop(timeout)` | — |
| `enabled()` | — |
| `sleeping()` | — |
| `holding(client)` | — |
| `cycle()` | — |
| `wake_delay(account_index)` | — |
| `async wait_until_awake(account_index, captcha_active)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
