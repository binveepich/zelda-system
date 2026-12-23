# `config/captcha` — Unified Captcha Solver TOML Schema

- Loaded by [`utils/captcha_config`](../utils/captcha_config.md) and updated atomically via `/api/captcha/config`.

## `[solver]` Section
| Key | Type / Allowed Values | Purpose |
| :--- | :--- | :--- |
| `service` | `tiered` \| `captchaly` \| `yescaptcha` \| `nopecha` \| `anticaptcha` | Primary hCaptcha solver selection. |
| `turnstile_service` | `""` (auto-tiered) \| `captchaly` \| `yescaptcha` \| `capsolver` | AutoVote Turnstile provider override. |
| `tier_retries` | integer (default `3`) | Retry budget per web solver tier. |
| `turnstile_retries` | integer (default `3`) | Retry budget for Turnstile challenges. |
| `max_captcha_retries` | integer (default `5`) | Overall captcha resolution attempt ceiling. |
| `image_captcha_max_retries` | integer (default `2`) | Retry cap for letterword image captchas. |
| `image_captcha_verify_timeout_sec` | integer (default `25`) | Verification reply wait window in seconds. |

## `[keys]` Section (Secrets — Presence Only Exposed in API)
- Provider slots: `captchaly`, `yescaptcha`, `nopecha`, `anticaptcha`, `capsolver`.
