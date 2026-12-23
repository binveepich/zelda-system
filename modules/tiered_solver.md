# `modules/tiered_solver` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
 TieredCaptchaSolver - automatic multi-tier hCaptcha solving.  Tier order: 1. Captchaly 2. YesCaptcha 3. Nopecha 4. AntiCaptcha 5. Local AI ONNX solver (letterword captchas only)

## 2. Design Invariants & Contracts
- Deterministic fallback chain: `Captchaly -> YesCaptcha -> NopeCHA -> AntiCaptcha` (paired with local shared CPU ONNX for image captchas).
- Resilient startup balance probe separates `auth`, `network`, and `no_credits` failure modes.

## 3. Public Interface Contract (Declarative Signatures)
### Class `TieredCaptchaSolver`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `reload(self)` | — |
| `async get_balance(self)` | Balance for every activated tier: {name: balance}. |
| `async probe_all_balances(self)` | Startup-resilient balance probe distinguishing network errors from zero-balance/auth. |
| `async solve_hcaptcha(self, retries)` | Try each activated tier in order with resilient balance gating and structured failure reports. |
| `async solve_letterword(self, url, letter_count)` | Local AI ONNX solver - last-resort tier for letterword captchas. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `setup_tiered_solver(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](../core/defaults.md), [`modules.services.anticaptcha`](services/anticaptcha.md), [`modules.services.captchaly`](services/captchaly.md), [`modules.services.nopecha`](services/nopecha.md), [`modules.services.yescaptcha`](services/yescaptcha.md)

## 5. Architectural Cross-References
- [ADR-0007: Tiered Captcha Solver & Wave Shield](../architecture/decisions/0007-tiered-captcha-solver-and-wave-shield.md)
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
