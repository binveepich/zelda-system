# `core/captcha_retry` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Smart retry decision logic for transient captcha provider failures.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `RETRY_BACKOFF_SECONDS` | `(20.0, 40.0)` |
| `MAX_SOLVE_ROUNDS` | `3` |
| `MIN_SECONDS_LEFT` | `180.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `should_retry(failure_text, round_no, elapsed, timeout)` | Return True only for transient provider/network failures with >=180s left before deadline. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
