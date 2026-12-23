# `core/presets` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Non-destructive runtime preset overlays (custom / farm / eco / eco_huntbot / eco_farm_auto*).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CUSTOM` | `'custom'` |
| `FARM` | `'farm'` |
| `PHASES` | `('eco', 'farm')` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_preset_name(name)` | — |
| `is_auto_preset(preset_name)` | — |
| `is_eco_phase(preset_name, phase)` | Return True when the account currently operates in Eco phase. |
| `is_farm_phase(preset_name, phase)` | Return True when the account operates in an active Farm mode (farm / auto-farm / custom). |
| `eco_keeps_boxes(preset_name, phase)` | Return True when boxes must be preserved unopened for Eco accumulation. |
| `auto_farm_phase(preset_name, phase)` | Return True when an eco_farm_auto* account is currently in its Farm phase. |
| `overlay_for(preset_name, phase)` | Return the dotted settings overlay dict for `preset_name` and `phase`. |
| `apply_overlay(raw, overlay)` | Return a deep copy of `raw` with dotted `overlay` keys applied (never mutates `raw`). |
| `effective_settings(uid, raw, phase_of)` | Return `(effective_cfg, preset_name, active_phase)` without mutating `raw`. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](defaults.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
