# `dashboard/health_rules` — Architecture Specification

> **Subsystem**: Web Dashboard Host & UI | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Health classification rules (good / warn / bad / unknown) for fleet telemetry.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CAPTCHA_FLAG_REASON` | `str` |
| `NO_GEM_REASON` | `str` |
| `GEM_DORMANT_REASON` | `str` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `load_thresholds(path)` | — |
| `evaluate_account_health(entry, cfg, run_age_s)` | Classify an account row into `(health, reasons)` where health is good\|warn\|bad\|unknown.  A `captcha_flag` account is classified `bad` in EVERY state (including paused/resting/offline) so operators never miss flagged accounts. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md)

## 5. Architectural Cross-References
- [Subsystem Index (`dashboard/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
