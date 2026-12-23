# `cogs/giveaway` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEFAULT_JOIN_DELAY` | `(40.0, 100.0)` |
| `DEFAULT_BACKFILL_LIMIT` | `6` |
| `DEFAULT_STARTUP_STAGGER` | `(5.0, 20.0)` |
| `DEFAULT_BACKFILL_SPACING` | `(2.5, 6.0)` |
| `OWO_GIVEAWAY_MARKER` | `'a new giveaway appeared!'` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `Giveaway`
Multi-account safe OwO Bot main-server giveaway auto-joiner.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, db_path, startup_stagger, backfill_spacing)` | — |
| `async on_message(self, message)` | — |
| `async register_actions(self)` | — |
| `async cog_load(self)` | — |
| `async cog_unload(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`utils`](../utils/README.md)
- **External Library Roles**: `discord`

## 5. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
