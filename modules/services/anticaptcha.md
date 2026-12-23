# `modules/services/anticaptcha` — Architecture Specification

> **Subsystem**: Captcha Provider Adapters | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal captcha provider adapters component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `AntiCaptchaService`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, api_key, site_key)` | — |
| `async get_balance(self)` | — |
| `async solve_hcaptcha(self, retries)` | — |
| `async solve_image(self, image_data, letter_count, retries)` | Create and poll an Anti-Captcha ImageToTextTask. |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `aiohttp`

## 4. Architectural Cross-References
- [Subsystem Index (`modules/services/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
