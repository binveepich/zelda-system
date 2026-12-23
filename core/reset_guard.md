# `core/reset_guard` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Reset guard: defer long breaks overlapping OwO daily reset until daily quests finish.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `HELD_LONG_BREAK_LOG` | `str` |
| `OWED_REST_LOG` | `str` |
| `OWED_RESTORED_LOG` | `str` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `last_owo_reset(now)` | — |
| `next_owo_reset(now)` | — |
| `day_done(bot, now)` | Return True if the account's daily checklist & quest work appears complete. |
| `holds_long_rest(bot, now, length)` | Return True if a long break starting now would overlap the pre-reset window or unfinished post-reset quests. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
