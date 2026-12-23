# `utils/captcha_config` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Unified Captcha Solver Secrets & Provider Config (config/captcha.toml).  Single source of truth for all captcha/Turnstile API keys, provider selection, and retry/timeout tuning across Discord security verification and Top.gg AutoVote.  Read via stdlib `tomllib` (Python 3.11+) with `tomli` fallback (Python 3.10). Write via a zero-dependency deterministic TOML serializer using atomic file replace.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CAPTCHA_TOML_FILENAME` | `'captcha.toml'` |
| `PROVIDER_NAMES` | `('captchaly', 'yescaptcha', 'nopecha', 'anticaptcha', 'capsolver')` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `resolve_captcha_toml_path(path)` | Resolve active `captcha.toml` path (respects explicit arg, monkeypatch, or state.CONFIG_DIR). |
| `clear_captcha_config_cache()` | Clear mtime-based captcha.toml cache (used after writes and in tests). |
| `normalize_captcha_config(raw)` | Normalize a raw dict onto `DEFAULT_CAPTCHA_CONFIG`. |
| `load_captcha_config(path, use_cache)` | Load and normalize `config/captcha.toml` with mtime-based caching. |
| `format_captcha_toml(data)` | Deterministically serialize captcha config to clean, commented TOML. |
| `save_captcha_config(data, path)` | Atomically write `config/captcha.toml` with 0o600 permissions on POSIX. |
| `ensure_captcha_toml_exists(path)` | Create `config/captcha.toml` with clean defaults if it does not exist yet. |
| `mask_secret_key(value)` | Redact a captcha API key for safe logging/UI display. |
| `mask_captcha_config(data)` | Return a copy of captcha config with all non-empty API keys redacted. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
