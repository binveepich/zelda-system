# `core/eco_day` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Eco day done coordinator: hold risky farm commands until OwO reset after daily+quest+drops finish.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `REST_LOG` | `str` |
| `REST_END_LOG` | `str` |
| `REST_OK_TAG` | `'eco_rest_ok'` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `invalidate_daily_cache(daily_file)` | Clear cached `stats_daily.json` contents for one path or all paths. |
| `resting(bot, now)` | Return True while the account is holding in Eco Day Done rest. |
| `allows(cmd_data_or_id, content, options, bot)` | Return True if a command is permitted while Eco Day Done rest is active. |
| `holds(bot, cmd_data_or_id, content, options, now)` | Return True when Eco Day Done rest suppresses this command. |
| `is_daily_claimed(bot, now)` | — |
| `is_eco_day_complete(bot, now, drop_quota_obj)` | Return True if an active Eco-phase account has completed daily, quests, and 3/3 drops. |
| `release_owed_rest(bot, rest_state_obj)` | Clear pending pre-reset ResetGuard debt once Eco day completes. |
| `evaluate_eco_day(bot, now, drop_quota_obj, rest_state_obj)` | Evaluate and transition Eco Day Done rest state; returns True if resting. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
