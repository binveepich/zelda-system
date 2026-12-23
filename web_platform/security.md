# `web_platform/security` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internet-facing hardening for zelda-web (Cloudflare Tunnel -> 127.0.0.1:8100).  * Security response headers (CSP, frame denial, nosniff, referrer policy, HSTS on HTTPS only). * Same-origin check for state-changing requests (CSRF defence in depth on top of SameSite=Lax). * Bounded SSE stream slots (per user + global) so idle tabs can never starve Waitress threads. * Public URL helpers (`ZELDA_WEB_PUBLIC_URL`) shared by the origin check and captcha links.  Pure helpers; :func:`install` wires them into a Flask app without touching bot core code.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `ALLOWED_ORIGINS_ENV` | `'ZELDA_WEB_ALLOWED_ORIGINS'` |
| `HSTS_VALUE` | `'max-age=15552000'` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `StreamSlots`
Counting semaphore keyed by user for long-lived SSE responses.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, per_user, total)` | — |
| `acquire(self, user_key)` | — |
| `release(self, user_key)` | — |
| `active(self, user_key)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_public_url(value)` | — |
| `public_url()` | — |
| `allowed_hosts(extra)` | — |
| `origin_allowed(origin, referer, request_host, extra_hosts)` | Same-origin test for unsafe methods.  Browsers always send `Origin` on cross-origin POST/PUT/PATCH/DELETE; non-browser clients (CLI, tests) usually send neither header and are allowed (they carry no ambient browser cookies). |
| `install(app, is_https)` | Register the origin check (before_request) and security headers (after_request). |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
