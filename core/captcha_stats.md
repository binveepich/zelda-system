# `core/captcha_stats` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Per-account captcha timestamp tracking and adaptive hunt/battle slowdown.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `SLOWDOWN_STEPS` | `((4, 1.75), (3, 1.5), (2, 1.25))` |
| `MAX_SLOWDOWN_FACTOR` | `4.0` |
| `REPLACE_TRIES` | `4` |
| `REPLACE_WAIT` | `0.03` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `CaptchaStats`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path, clock)` | — |
| `record_captcha(self, account_id, ts)` | — |
| `recent_captchas(self, account_id, window)` | — |
| `slowdown_factor(self, account_id)` | Cooldown multiplier (>= 1.0) based on captchas in the last 72h. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async paced_wait(bot, base_seconds, stats, hunt_counter_obj)` | Multiply command cooldown by captcha/hunt-zone factor ONLY when adaptive slowdown is enabled. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
