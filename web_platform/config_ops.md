# `web_platform/config_ops` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
User-tier settings operations for zelda-web (Phase 2).  * `backup_file`           - rotate a copy of a config file into `data/config_backups/` before it is replaced. * `pin_internal_tier`     - make web saves unable to change engine/tuning keys (`INTERNAL_DEFAULTS` only paths and `advanced_overrides`): they are always restored from what is on disk. * `SettingsOps`           - read effective user-tier settings and apply validated dotted patches to the global file or to one account's sparse `<uid>_settings.json` override.  All writes are validated with `core.defaults.validate_runtime_settings` (15s hunt/battle floor, AutoVote cooldown window), backed up, and written atomically. Paths use `pathlib` so the module is OS-agnostic.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `BACKUP_KEEP` | `10` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `SettingsError`
Validation / input error; `str(exc)` is safe to show to the user (no secrets).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, code, errors)` | — |

### Class `SettingsOps`
Read / patch user-tier settings. `config_dir` and `data_dir` are resolved lazily (test-friendly).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, config_dir, data_dir, on_account_saved, on_global_saved)` | — |
| `config_dir(self)` | — |
| `backup_dir(self)` | — |
| `global_path(self)` | — |
| `account_path(self, uid)` | — |
| `raw_global(self)` | — |
| `raw_override(self, uid)` | — |
| `effective_user(self, uid)` | — |
| `has_override(self, uid)` | — |
| `patch_account(self, uid, patch)` | Apply a user-tier dotted patch to one account's override. Returns the written sparse override. |
| `copy_account(self, source_uid, target_uid)` | Copy the source account's effective user-tier settings onto the target as a sparse override. |
| `patch_global(self, patch)` | Apply a user-tier dotted patch to `global_settings.json` (engine tier preserved). |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `backup_file(path, backup_dir, keep)` | Copy `path` to `backup_dir/<name>.<timestamp>.bak` and keep only the newest `keep` copies. |
| `internal_only_paths()` | Leaf paths that exist in `INTERNAL_DEFAULTS` but not in `USER_DEFAULTS` (engine tier). |
| `pin_internal_tier(payload, stored)` | Return `payload` with engine-tier keys forced back to their `stored` (on-disk) values.  The web UI may only edit the user tier. Anything the browser sends for `advanced_overrides` or an `INTERNAL_DEFAULTS`-only path is discarded and replaced by the current on-disk value (if any). |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `auth`, `ui_presets`

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
