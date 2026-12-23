# `web_platform/auth` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Multi-user email + password authentication, RBAC and login rate limiting for zelda-web.  Storage: `config/auth.json` (schema_version 2), written atomically (tmp file + `os.replace`). Pure standard library + werkzeug; no Flask import at module level except inside request helpers, so the CLI (`zelda_users.py`) can use :class:`AuthStore` without a web server.

## 2. Design Invariants & Contracts
- Schema v2 `auth.json` supporting `admin` and `operator` roles with username (`3–64` chars) or email (`<= 254` chars) login IDs.
- Uses `scrypt` (fallback `pbkdf2:sha256:600000`) and evaluates a dummy hash for unknown accounts to equalize timing.
- Enforces password length bounds `[8, 256]` and sliding-window login rate limiting.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `SCHEMA_VERSION` | `2` |
| `ROLES` | `('admin', 'operator')` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `AuthError`
Domain error carrying a stable machine-readable `code`.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, code, message, status)` | — |

### Class `AuthStore`
Thread-safe multi-user store backed by `auth.json`.  `path` may be a `Path`/`str` or a zero-arg callable returning one (so callers can re-point the store at runtime).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path)` | — |
| `path(self)` | — |
| `load(self)` | Load (migrating / initialising when needed) and return the v2 document. |
| `secret_key(self)` | — |
| `list_users(self)` | — |
| `find_by_id(self, uid)` | — |
| `find_by_email(self, email)` | — |
| `has_users(self)` | — |
| `create_user(self, email, display_name, password, role)` | — |
| `update_user(self, uid, display_name, role, active)` | — |
| `set_password(self, uid, password)` | — |
| `delete_user(self, uid)` | — |
| `touch_login(self, uid)` | — |
| `verify_credentials(self, email, password)` | Return `(user, reason)`. `reason` in ok \| invalid \| disabled. Constant-time-ish. |

### Class `LoginRateLimiter`
Bounded in-memory failed-login limiter keyed by `(ip, email)` and by `ip`.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, max_attempts, window_seconds, max_keys, clock)` | — |
| `check(self, ip, email)` | Return `(allowed, retry_after_seconds)`. |
| `record_failure(self, ip, email)` | — |
| `clear(self, ip, email)` | — |
| `reset(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `utc_now_iso()` | — |
| `normalize_email(email)` | — |
| `validate_email(email)` | Validate a login id: an email address or a plain username (3-64 chars, no spaces/@/quotes). |
| `validate_role(role)` | — |
| `validate_password(password)` | — |
| `hash_password(password)` | scrypt when the Python/OpenSSL build supports it, otherwise pbkdf2:sha256:600000. |
| `new_secret_key()` | — |
| `is_valid_secret(value)` | — |
| `new_user_id()` | — |
| `public_user(user)` | Safe projection (never includes the password hash). |
| `atomic_write_json(path, data)` | — |
| `get_client_ip(req)` | Real client IP: `CF-Connecting-IP` > first `X-Forwarded-For` hop > `remote_addr`. |
| `is_https_request(req)` | — |
| `mask_discord_token(token)` | `MTIz...abcd` style preview. Tokens too short to mask safely are fully hidden. |
| `token_ref(secret_key, token)` | Stable opaque reference for an account token (HMAC; not reversible). |
| `make_session_interface()` | Session interface that marks the cookie `Secure` only on HTTPS requests. |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `werkzeug`

## 6. Architectural Cross-References
- [OpenAPI 3.2.1 Control Plane Contract](../architecture/contracts/http/control-plane-openapi.yaml)
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
