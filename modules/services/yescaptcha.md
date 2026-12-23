# `modules/services/yescaptcha` — Architecture Specification

> **Subsystem**: Captcha Provider Adapters | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
YesCaptcha provider used by Zelda's OwO web-verification and image-captcha flows.  The upstream project uses the standard `createTask` -> `getTaskResult` protocol. This implementation keeps that protocol, adds `ImageToTextTask` support for classic text-image captchas, enforces wall-clock deadlines, and preserves provider failure metadata so the security state machine can decide whether retrying is useful instead of treating every failure as an ambiguous empty solution.

## 2. Public Interface Contract (Declarative Signatures)
### Class `YesCaptchaBalanceProbe`
Structured YesCaptcha startup/runtime balance probe outcome.

| Method Signature | Role |
| :--- | :--- |
| `usable(self)` | — |
| `startup_message(self)` | — |

### Class `YesCaptchaProviderError`
A credential-safe YesCaptcha API failure.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, stage, code, message, retryable, http_status)` | — |
| `as_dict(self)` | — |

### Class `YesCaptchaService`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, api_key, site_key)` | — |
| `async get_balance(self)` | — |
| `async probe_balance_resilient(self, attempts, backoff_seconds)` | Async resilient balance probe retrying transient network failures with backoff. |
| `async solve_hcaptcha(self, retries)` | Create and poll an hCaptcha task, returning a verified-shape token. |
| `async solve_image(self, image_data, letter_count, retries)` | Create and poll an ImageToTextTask, returning the case-sensitive solved string. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `probe_yescaptcha_balance(api_key, attempts, backoff_seconds, post, sleep, min_points)` | Probe YesCaptcha balance synchronously, retrying only transient network failures. |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `aiohttp`, `requests`

## 4. Architectural Cross-References
- [Subsystem Index (`modules/services/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
