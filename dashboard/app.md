# `dashboard/app` — Architecture Specification

> **Subsystem**: Web Dashboard Host & UI | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal web dashboard host & ui component for Zelda System.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `PRIORITY_HIGH` | `1` |
| `BLOCK_DURATION` | `300` |
| `MAX_ATTEMPTS` | `5` |
| `SSE_MAX_SECONDS` | `900.0` |
| `FLEET_CASH_COOLDOWN_SECONDS` | `20.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `auth_store()` | — |
| `load_auth_config()` | Return the (migrated) v2 auth document, or None if it cannot be read/created. |
| `login_required(f)` | Page-level guard: unauthenticated requests are redirected to /login. |
| `api_login_required(f)` | API guard: unauthenticated requests get a JSON 401. |
| `admin_required(f)` | Admin-only API guard (401 when anonymous, 403 for operators). |
| `create_wsgi_server(host, port)` | Build a production Waitress WSGI server (fallback to threaded Werkzeug). |
| `run_server(host, port)` | Serve the Flask dashboard via Waitress WSGI. |
| `check_rate_limit(ip)` | — |
| `fail_login(ip)` | — |
| `utils_deep_merge_copy(base, override)` | Deep-merged copy (`override` wins); used to compute the stored config for tier pinning. |
| `protect_large_ints(obj)` | — |
| `home()` | — |
| `login()` | — |
| `logout()` | — |
| `api_health()` | Public liveness probe (no user/account data). |
| `auth_me()` | — |
| `users_collection()` | — |
| `users_item(uid)` | — |
| `users_reset_password(uid)` | — |
| `account_list()` | — |
| `get_bot(account_id)` | — |
| `fleet_overview()` | — |
| `security_fleet()` | Return fleet-wide per-account security telemetry in one consolidated payload. |
| `stats()` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.state`](../core/state.md), [`modules.webhook_manager`](../modules/webhook_manager.md), [`utils.utils`](../utils/utils.md), [`web_platform`](../web_platform/README.md)
- **External Library Roles**: `aiohttp`, `flask`, `importlib`, `werkzeug`

## 5. Architectural Cross-References
- [Subsystem Index (`dashboard/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
