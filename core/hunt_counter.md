# `core/hunt_counter` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Persistent OwO-day hunt/battle counter, 5-tier slowdown, and Risk-Zone long rest.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `FLUSH_EVERY_SECONDS` | `10.0` |
| `KEEP_DAYS` | `3` |
| `SLOW_ZONE_HUNTS` | `200` |
| `SLOW_ZONE_FACTOR` | `1.5` |
| `RISK_ZONE_HUNTS` | `250` |
| `REPLACE_TRIES` | `4` |
| `REPLACE_WAIT` | `0.03` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `HuntCounter`
Tracks hourly hunt/battle totals per OwO day and persists Risk-Zone rests.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path, clock, rng)` | — |
| `flush(self)` | — |
| `record_hunt(self, account_id, ts)` | — |
| `record_battle(self, account_id, ts)` | — |
| `hunts_today(self, account_id, now)` | — |
| `battles_today(self, account_id, now)` | — |
| `slowdown_factor(self, account_id, now)` | — |
| `in_risk_zone(self, account_id, now)` | — |
| `start_rest(self, account_id, seconds, now)` | — |
| `rest_until(self, account_id, now)` | — |
| `is_resting(self, account_id, now)` | — |
| `end_rest(self, account_id)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `owo_day_start(ts)` | Epoch seconds of the most recent OwO reset (00:00 America/Los_Angeles) at or before `ts`. |
| `next_owo_reset(ts)` | Epoch seconds of the next OwO reset (00:00 America/Los_Angeles) strictly after `ts`. |
| `mark_counted_message(bot, kind, msg_id)` | Return True if `(kind, msg_id)` has not yet been counted on `bot`. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `pytz`

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
