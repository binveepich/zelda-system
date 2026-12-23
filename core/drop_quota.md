# `core/drop_quota` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Persistent OwO-day drop quota tracker (3 lootboxes & 3 weapon crates per OwO day).

## 2. Design Invariants & Contracts
- Tracks daily `lootbox` (`050`) and `crate` (`100`) drops up to `DAILY_LIMIT = 3` each aligned to `America/Los_Angeles` midnight.
- Deduplicates reply parsing using a bounded message-ID ring buffer (`maxlen=500`).
- Prunes stale prior-day entries atomically on save.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DAILY_LIMIT` | `3` |
| `KINDS` | `('lootbox', 'crate')` |
| `REPLACE_TRIES` | `4` |
| `REPLACE_WAIT` | `0.03` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `DropQuotaTracker`
Tracks daily lootboxes & weapon crates per account aligned to America/Los_Angeles midnight.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path, clock)` | — |
| `record_drop(self, account_id, kind, n, limit, now, msg_id, seen)` | Record a drop of `kind` for today's OwO day; returns new total. |
| `settle(self, account_id, kind, board_count, exact, now)` | Sync daily count against OwO's checklist/board progress without dropping below seen count. |
| `found(self, account_id, kind, now)` | — |
| `limit(self, account_id, kind, default, now)` | — |
| `remaining(self, account_id, kind, quota_limit, now)` | — |
| `done(self, account_id, kind, quota_limit, now)` | — |
| `all_done(self, account_id, box_limit, crate_limit, now)` | — |
| `summary(self, account_id, box_limit, crate_limit, now)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_kind(kind)` | — |
| `parse_drop(content)` | Parse `You found a **lootbox**! [1/3]` or `**weapon crate**` replies. |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.rest_state`](rest_state.md)

## 6. Architectural Cross-References
- [Runtime State Stores](../data/runtime_state_stores.md)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
