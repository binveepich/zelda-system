# `utils/config_migrator` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Idempotent configuration migrator & per-account sparse compactor.  Converts any legacy settings.json (NeuraSelf era) into the required_settings.json.example.txt canonical schema while preserving 100% of user credentials, API keys, webhook URLs, target IDs, channel lists, toggles, and customized tuning values.  Output schema is flat + nested commands tree (matches required_settings.json.example.txt).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `LEGACY_WEBHOOK_USERNAMES` | `('Neura-Self', 'NeuraSelf', 'Neura', 'Zelda-System')` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_legacy_config(cfg)` | Return True if cfg has the old 7-section or legacy webhook structure.  Canonical flat configs and sparse per-account overrides (e.g. `{"commands": {...}}`) return False so per-account overrides never get expanded with default values. |
| `upgrade_legacy_webhook_identity(wh)` | Upgrade legacy webhook identity in-place (username + avatar). Returns True if changed.  Only legacy names (Neura-Self / NeuraSelf / Neura / Zelda-System / bot_name) and a blank or old avatar are rewritten; `url`, `ping_user_id`, `pet_ranks` and `events` are never touched. |
| `needs_boss_guild_migration(cfg)` | Return True if *cfg* carries legacy boss guild flags awaiting conversion to `guild_mode`. |
| `migrate_to_flat_schema(raw_cfg)` | Alias: migrate_to_v245_schema (backward compat). |
| `migrate_and_compact_account_override(global_cfg, account_cfg)` | Migrate a per-account config (legacy or sparse canonical) into a minimal sparse diff. |
| `migrate_config_directory(config_dir)` | Idempotently migrate & slim config files in `config_dir`.  - settings.json -> global_settings.json (serialized via USER_DEFAULTS; never re-injects INTERNAL_DEFAULTS) - Extracts legacy JSON captcha secrets into `config/captcha.toml` - Migrates `config/proxies.json` -> `config/proxies.txt` (archiving  |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](../core/defaults.md), [`utils.atomic_io`](atomic_io.md)

## 5. Architectural Cross-References
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
