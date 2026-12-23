# `utils/atomic_io` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Thread-safe atomic JSON read/write helpers.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `atomic_write_json(path, data, indent)` | Atomically write JSON data to `path` using a temp file and os.replace. |
| `atomic_update_json(path, updater, indent)` | Safely read, transform, and atomically rewrite a JSON object file. |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
