# `web_platform/ui_presets` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Basic-mode settings model and one-tap presets for zelda-web (Phase 2).  Everything here maps friendly, non-technical choices onto *user-tier* keys of `core.defaults.USER_DEFAULTS` only. Engine/tuning keys (`INTERNAL_DEFAULTS`) are never produced by this module, so Basic mode and presets cannot break the bot core.  Patches are flat `{"dotted.path": value}` dicts; `apply_patch` expands them onto a nested config.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `PACE_ORDER` | `('safe', 'balanced', 'fast')` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `PresetError`
Raised for unknown presets or invalid Basic-mode values (message is a stable error code).

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `get_path(cfg, path, default)` | — |
| `set_path(cfg, path, value)` | — |
| `apply_patch(cfg, patch)` | Return a deep copy of `cfg` with every dotted `patch` entry applied. |
| `is_user_tier_path(path)` | True when `path` names a leaf that exists in `core.defaults.USER_DEFAULTS`. |
| `assert_user_tier(patch)` | — |
| `list_presets()` | — |
| `preset_patch(preset_id)` | — |
| `quest_channel_patch(channel_id)` | — |
| `basic_view(effective_user_cfg)` | Friendly Basic-mode snapshot. Never includes secrets (webhook URL is reported as set / not set). |
| `basic_patch(changes)` | Translate a (partial) Basic-mode form into a user-tier dotted patch. Unknown keys are ignored. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
