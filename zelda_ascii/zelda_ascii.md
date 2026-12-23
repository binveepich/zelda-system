# `zelda_ascii/zelda_ascii` — Architecture Specification

> **Subsystem**: Terminal Banner Renderer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System — CLI ASCII Banner Renderer

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `BRAND` | `'ZELDA SYSTEM'` |
| `BUILD_LABEL` | `'Build b411'` |
| `NOISE` | `<str>` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `decode_frame(logo_lines, progress)` | — |
| `glitch_frame(logo_lines)` | — |
| `show_banner(banner_type, animate)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `rich`

## 5. Architectural Cross-References
- [Subsystem Index (`zelda_ascii/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
