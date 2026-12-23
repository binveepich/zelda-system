# `core/vote_timing` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
OwO reset-aligned Top.gg AutoVote scheduling (00:00 US/Pacific and 12h midday).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `AFTER_JITTER` | `(20.0, 120.0)` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `current_reset(ts)` | Epoch seconds of 00:00 US/Pacific for the OwO day holding `ts`. |
| `voted_today(last_vote_at, ts)` | Return True if `last_vote_at` occurred after the current OwO day's reset. |
| `reset_slot(user_id, ts)` | — |
| `hold_target(ts, rng, last_vote_at, check_today)` | Target reset/midday window if a second vote is close to an anchor; never holds missing today's vote. |
| `aligned_vote_time(earliest, rng)` | Return reset/midday aligned vote epoch >= `earliest`. |
| `next_vote_after_success(now, cooldown_hours, rng)` | Compute next vote time after a successful vote within strict [12h, 24h] limits. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `pytz`, `zlib`

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
