# `modules/huntbot_solver` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System - HuntBot Password Solver

## 2. Public Interface Contract (Declarative Signatures)
### Class `ZeldaSolver`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `async solve(self, image_input, session, confidence, proxy_kwargs, bot)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `validate_huntbot_password(raw)` | Return lowercased 5-letter ASCII password if valid, else empty string. |
| `async solveHbCaptcha(captcha_url, session, proxy_kwargs, bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `PIL`, `numpy`

## 4. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
