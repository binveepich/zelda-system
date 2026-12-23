# `core/gateway_options` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Lean Discord gateway options for multi-account self-bot efficiency.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `library_options(doc)` | Return option names documented by the installed `discord.Client`. |
| `gateway_options(gateway, supported)` | Build lean `discord.Client` keyword options when `lean` is enabled (default True). |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
