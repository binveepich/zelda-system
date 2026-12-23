# `core/captcha_wave` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Process-wide captcha wave shield.  When at least `WAVE_ACCOUNTS` distinct accounts hit a captcha within `WAVE_WINDOW_SECONDS`, eligible sibling accounts are paused (`wave_hold`) for a randomized `HOLD_SECONDS` duration and released staggered over `RESUME_SPREAD_SECONDS`.

## 2. Design Invariants & Contracts
- Tracks distinct captcha-hit accounts within `WAVE_WINDOW_SECONDS = 300.0s`.
- Once `>= WAVE_ACCOUNTS (3)` distinct accounts hit bot-suspicion captcha, active non-flagged siblings enter `wave_hold` for randomized `20–40m`, followed by staggered release over `10m`.
- Ignores accounts already paused by `captcha`, `manual`, `stopped`, `wave_hold`, or `deepsleep`, and excludes trigger accounts.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `WAVE_ACCOUNTS` | `3` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `WaveShield`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, clients_fn, clock, wall_clock, rng, timer, log, deepsleep_holding_fn)` | — |
| `note_captcha(self, account_id)` | Record a captcha for `account_id`; return True if this triggered a wave hold. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `note_captcha(account_id)` | — |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 6. Architectural Cross-References
- [ADR-0007: Tiered Captcha Solver & Wave Shield](../architecture/decisions/0007-tiered-captcha-solver-and-wave-shield.md)
- [Captcha & WaveShield Flow](../architecture/diagrams/06-captcha-and-wave-shield.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
