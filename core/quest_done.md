# `core/quest_done` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Persistent per-account completion timestamps for OwO Daily, Weekly, and Quests tabs.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `TABS` | `('daily', 'weekly', 'quests')` |
| `CARD_RESET_SLACK_S` | `3600` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `DoneStore`
Thread-safe JSON persistence tracking completed OwO quest/checklist tabs per account.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path, clock)` | — |
| `until(self, uid, tab)` | — |
| `mark(self, uid, tab, until)` | — |
| `marked_at(self, uid, tab)` | — |
| `clear(self, uid, tab)` | — |
| `rest_until(self, uid)` | — |
| `set_next_sweep(self, uid, ts)` | — |
| `next_sweep(self, uid)` | — |
| `snapshot(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `next_owo_reset(now)` | Next `00:00 America/Los_Angeles` strictly after `now` (epoch seconds). |
| `last_owo_reset(now)` | Latest `00:00 America/Los_Angeles` at or before `now` (epoch seconds). |
| `next_weekly_reset(now)` | Next Monday `00:00 America/Los_Angeles` strictly after `now` (epoch seconds). |
| `row_complete(row)` | Return True if a board row is complete or `current >= total`. |
| `page_done_until(page, now)` | Return epoch timestamp a swept tab stays done until, or `None` if rows remain open. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
