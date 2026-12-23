# `modules/zelda_logs` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal external integration modules component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `ZeldaLogs`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, last_logs_maxlen)` | — |
| `log(self, bot, log_type, message, data, subsystem)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`modules.file_logger`](file_logger.md)
- **External Library Roles**: `rich`

## 4. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
