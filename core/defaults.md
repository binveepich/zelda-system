# `core/defaults` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Built-in defaults, internalized static tables, sparse-override helpers, and unified config resolvers for Zelda System.  Layering order at runtime: core/defaults.py  <-  config/global_settings.json  <-  config/<user_id>_settings.json  <-  advanced_overrides

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MIN_GRIND_COOLDOWN_SECONDS` | `15.0` |
| `GRIND_COOLDOWN_COMMANDS` | `('hunt', 'battle')` |
| `AUTO_VOTE_MIN_COOLDOWN_HOURS` | `12.0` |
| `AUTO_VOTE_MAX_COOLDOWN_HOURS` | `24.0` |
| `AUTO_VOTE_DEFAULT_COOLDOWN_HOURS` | `12.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `deep_merge_inplace(base, override)` | Recursively merge `override` into `base` in place and return `base`. |
| `deep_merge(base, override)` | Return a new dict representing `base` overridden by `override`. |
| `strip_retired_and_secret_paths(cfg)` | Return a copy of `cfg` with deprecated keys and `captcha.toml` secrets removed. |
| `get_default_settings()` | Return a fresh deep copy of the full runtime merged defaults (INTERNAL + USER). |
| `get_user_default_settings()` | Return a fresh deep copy of the slim everyday user-facing defaults (USER_DEFAULTS). |
| `build_effective_user_config(raw_global, account_override)` | Merge `USER_DEFAULTS <- raw_global <- account_override` without injecting unmodified `INTERNAL_DEFAULTS`. |
| `serialize_user_settings(cfg)` | Serialize config for `config/global_settings.json` cleanly.  - Starts from `USER_DEFAULTS` overlaid with `cfg`. - Strips deprecated keys and captcha keys moved to `config/captcha.toml`. - Strips any `INTERNAL_DEFAULTS` key equal to its internal default, while preserving explicit non-default internal |
| `prepare_per_account_sparse_override(raw_global, new_config)` | Compute a minimal sparse per-account diff against the effective user-layer global config.  Prevents Trap B bloat by ensuring hidden `INTERNAL_DEFAULTS`, retired keys, `advanced_overrides`, and `captcha.toml` secrets are never injected into `<uid>_settings.json` when `raw_global` is slim. |
| `get_cached_global_settings(path)` | Return mtime-cached raw global settings dict without re-reading unchanged files. |
| `get_cached_accounts(path)` | Return mtime-cached accounts list from accounts.json. |
| `clear_json_cache()` | Clear shared JSON mtime cache (for tests). |
| `get_cmd_priorities(config_dir)` | — |
| `get_shortforms(config_dir)` | — |
| `get_log_misc(config_dir)` | — |
| `compute_sparse_diff(global_cfg, account_cfg)` | Return minimal nested dict containing ONLY keys in `account_cfg` that differ from `global_cfg`.  If `account_cfg` is identical to `global_cfg`, returns `{}`. |
| `build_effective_config(global_cfg, account_override)` | Merge `DEFAULT_SETTINGS <- global_cfg <- account_override`. |
| `get_config_value(cfg, *paths, default)` | Return the first present value across one or more dot-separated paths. |
| `get_advanced(cfg, key, default)` | Resolve engineering/tuning parameter. Priority:  1. `cfg["advanced_overrides"][key]` (explicit user override) 2. `config/captcha.toml` `[solver]` (for captcha solver retry/timeout keys when file exists) 3. Nested path in cfg (e.g., core.monitor_bot_id, multi_account.wave_size, security.captcha_solve |
| `get_api_keys(cfg, prefer_auto_vote, captcha_toml_path)` | Return unified captcha/turnstile API keys.  Priority: 1. `config/captcha.toml` `[keys]` (single source of truth when non-empty) 2. Legacy JSON dict keys under `security.captcha_solver` / `auto_vote` (backward compat & unit tests) |
| `get_prefix(cfg)` | Get bot prefix (from core.prefix). |
| `get_typing_enabled(cfg)` | Get stealth/typing enabled flag. |
| `get_typing_speed(cfg)` | Get typing speed preset (fast/medium/slow). |
| `get_adaptive_slowdown_enabled(cfg)` | Resolve adaptive slowdown toggle with strict precedence for `stealth.adaptive_slowdown`. |
| `parse_grind_cooldown(cmd_cfg, cmd_name)` | Validate and return `(min_seconds, max_seconds)` for hunt/battle cooldown.  Raises `ValueError` when the configured cooldown is malformed, has `min > max`, or is below `MIN_GRIND_COOLDOWN_SECONDS` (15s). |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
