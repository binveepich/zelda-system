# `web_platform/captcha_link` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Remote captcha solving link for Discord webhooks.  web-managed `config/webhook_templates.json` overlay: a copy of the stock `data/webhook_templates.json` whose `captcha` alert gains a tap-to-open link to `<public_url>/#security`. The bot core already prefers `config/webhook_templates.json` (and reloads it on mtime change), so no core file changes.  Rules: * A `config/webhook_templates.json` written by a human (no `_zelda_web_managed` marker) is never touched; :func:`sync_webhook_templates` reports `user_override` instead. * When the public URL is unset, a previously web-managed overlay is removed (stock templates again).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MANAGED_MARKER` | `'_zelda_web_managed'` |
| `OVERLAY_NAME` | `'webhook_templates.json'` |
| `SECURITY_FRAGMENT` | `'#security'` |
| `LINK_FIELD_NAME` | `'📱 Giải Captcha từ xa / Solve remotely'` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `solve_url(public_url)` | — |
| `build_overlay(stock, public_url)` | Return the stock templates document with the remote-solve link added to the captcha alert. |
| `sync_webhook_templates(base_dir, public_url)` | Create/refresh/remove the managed overlay. Returns `{"status": ..., "path": ..., "solve_url": ...}`.  status: `written` \| `unchanged` \| `removed` \| `disabled` \| `user_override` \| `no_stock`. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`web_platform.auth`](auth.md), [`web_platform.security`](security.md)

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
