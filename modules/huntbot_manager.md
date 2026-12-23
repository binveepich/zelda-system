# `modules/huntbot_manager` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System - HuntBot Upgrade Manager

## 2. Public Interface Contract (Declarative Signatures)
### Class `TraitSpec`
### Class `HuntBotManager`
Implements the 'Meta Strategy' where traits are upgraded in stages to maximize profit and reach 24h duration goals.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `allocate(self, essence, levels, invested, enabled, config)` | — |
| `compute_password_backoff(content, failure_streak)` | Compute HuntBot-only retry delay (seconds) when password solving fails or resets. |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
