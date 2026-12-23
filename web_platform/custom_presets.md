# `web_platform/custom_presets` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
User-owned settings presets for zelda-web.  A custom preset is a flat `{dotted.path: value}` patch of user-tier settings, saved under a name with an optional colour and description. Built-in presets (`ui_presets.UI_PRESETS`) cannot be edited directly. Their name and colour can still be changed (kept as an overlay here), and they can be copied into an editable custom preset.  What a preset may hold: * Ordinary presets never capture channel / guild / user IDs, webhook settings, tokens, proxies or API keys (`is_private_path`). That keeps a preset portable between accounts. * A personal preset (`keep_ids`, created from a seed in `seed_presets`) also keeps the owner's channel, guild, quest, giveaway and boss IDs. It never holds a secret or a user ID (`NEVER_PATHS`, `_SECRET_RE`).  Storage: `config/custom_presets.json` (local only, gitignored). Every write validates the content first and copies the previous file into `data/config_backups` before it replaces it.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CUSTOM_PREFIX` | `'c_'` |
| `STORE_VERSION` | `2` |
| `MAX_PRESETS` | `60` |
| `MIN_NAME` | `2` |
| `MAX_NAME` | `40` |
| `MAX_DESC` | `160` |
| `MAX_TEXT` | `200` |
| `MAX_LIST` | `64` |
| `MAX_NUMBER` | `10000000` |
| `COLORS` | `('teal', 'blue', 'violet', 'pink', 'amber', 'green', 'red', 'slate')` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `CustomPresetError`
Stable error code in `str(exc)`; `path` and `detail` say which setting failed (never a secret).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, code, path, detail)` | — |

### Class `CustomPresetStore`
Thread-safe JSON store. `path_fn` and `backup_dir_fn` are resolved lazily so tests can redirect them.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path_fn, backup_dir_fn)` | — |
| `path(self)` | — |
| `ensure_seeds(self)` | — |
| `list_public(self)` | Presets without their patch body (what the browser lists). |
| `get_public(self, preset_id)` | — |
| `get_patch(self, preset_id)` | — |
| `builtin_meta(self, preset_id)` | — |
| `save(self, name, description, icon, patch, source, created_by, pace, ...)` | Create a preset (or overwrite `overwrite_id`). Private paths are dropped; bad values are refused. |
| `update_custom(self, preset_id, name, description, color, patch)` | Change any of name / description / colour / content of one custom preset. `None` means unchanged. |
| `update_builtin(self, preset_id, color)` | Recolour a built-in preset. Its name and settings are fixed; an empty colour clears the colour. |
| `delete(self, preset_id)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_private_path(path)` | — |
| `path_allowed(path, keep_ids)` | True when `path` may be stored in a preset. `keep_ids` is only for personal presets. |
| `is_custom_id(preset_id)` | — |
| `value_kind(path, default)` | How the editor and the validator treat `path`: bool, number, numbers, enum, id, ids, url, list or text. |
| `clean_patch(patch, keep_ids)` | Validate a flat patch strictly: unknown, private or badly typed entries raise `CustomPresetError`. |
| `snapshot_patch(effective_user_cfg, keep_ids)` | Flat `{path: value}` of every user-tier leaf of `effective_user_cfg` that may be stored. |
| `schema_for(patch)` | Editor hints for each path of `patch`: its kind and, for enums, the allowed options. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
