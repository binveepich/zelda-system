# `utils/platform` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal shared utilities & persistence component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_termux()` | — |
| `get_platform()` | — |
| `get_python_cmd()` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
