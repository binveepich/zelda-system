# `web_platform/bootstrap` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Idempotent runtime bootstrap for zelda-web (config templates, Logs/, data/).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `EXAMPLE_SUFFIX` | `'.example'` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `ensure_runtime_configs(base_dir)` | Create every missing live `config/<name>` from `config/<name>.example`.  * Never overwrites an existing live file. * Ensures `Logs/` and `data/` exist. * Returns the list of live files that were created by this call. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
