# `config/` — Configuration Schema Specifications

> **Zero-Secret Notice**: Live config files are strictly excluded. This directory documents **key names, types, defaults, and validation rules only**.

| Specification | Covers |
| :--- | :--- |
| [`accounts_schema.md`](accounts_schema.md) | Managed account registry structure and settings mode semantics. |
| [`auth_schema.md`](auth_schema.md) | Control-plane RBAC identity store (`schema_version = 2`). |
| [`captcha_schema.md`](captcha_schema.md) | Unified TOML solver preferences and 5-provider key layout. |
| [`global_settings_schema.md`](global_settings_schema.md) | Complete Tier 1 user-facing configuration key dictionary. |
| [`proxies_format.md`](proxies_format.md) | 6 supported proxy text formats and `AutoProtocol` probing rules. |
| [`sparse_overrides.md`](sparse_overrides.md) | Per-account sparse delta override and 4-layer merge precedence. |

Back to [Root README](../README.md) · [Architecture Suite](../architecture/README.md)
