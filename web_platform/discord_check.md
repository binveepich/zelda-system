# `web_platform/discord_check` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Discord token check for the Add-Account wizard (Phase 2).  `check_token` calls `GET /users/@me` once and returns only public profile fields (id, username, display name, avatar URL). The token itself is never logged, echoed back, or stored by this module. The HTTP getter is injectable so tests never touch the network.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CDN` | `<str>` |
| `USER_AGENT` | `str` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `SlidingWindowLimiter`
Small bounded per-key limiter (token checks: default 10 per 5 minutes per web user).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, max_calls, window_seconds, max_keys)` | — |
| `hit(self, key, now)` | Record a call; returns `(allowed, retry_after_seconds)`. |
| `reset(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `uid_from_token(token)` | Discord user id encoded in the token's first segment (decoded locally, no network). |
| `looks_like_token(token)` | — |
| `avatar_url(user_id, avatar_hash, discriminator)` | — |
| `check_token(token, http_get, proxy_url, timeout)` | Return `{"valid": bool, ...}`. On success adds id / username / global_name / avatar_url. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
