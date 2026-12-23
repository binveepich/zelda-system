# `modules/services/captchaly` — Architecture Specification

> **Subsystem**: Captcha Provider Adapters | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Captchaly hCaptcha service with enterprise auto-detection and resilient balance probing.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CAPTCHALY_TIMEOUT_SECONDS` | `120` |
| `VARIANT_STANDARD` | `'standard'` |
| `VARIANT_ENTERPRISE` | `'enterprise'` |
| `NESTED_BALANCE_PATHS` | `(('account', 'balance'), ('data', 'balance'), ('data', 'credits'))` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `CaptchalyBalance`
### Class `CaptchalyService`
Captchaly hCaptcha solver with standard/enterprise auto-detection and endpoint caching.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, api_key, site_key, auto_detect_enterprise, captcha_type)` | — |
| `known_variant(cls, site_key)` | — |
| `remember_variant(cls, site_key, variant)` | — |
| `forget_variant(cls, site_key)` | — |
| `endpoint_for(variant)` | — |
| `alternate_variant(self)` | — |
| `async probe_balance(self, session)` | — |
| `async get_balance(self)` | — |
| `async solve_hcaptcha(self, retries, force_variant)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `aiohttp`

## 5. Architectural Cross-References
- [Subsystem Index (`modules/services/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
