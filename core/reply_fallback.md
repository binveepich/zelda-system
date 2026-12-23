# `core/reply_fallback` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Recover missed OwO channel replies and DM captcha warnings via REST history fallback.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DM_HISTORY_LIMIT` | `5` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `FetchLimiter`
Process-wide cap on concurrent Discord REST history reads.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `try_acquire(self, limit)` | — |
| `release(self)` | — |
| `async acquire(self, limit)` | — |

### Class `ReplyFallback`
Per-account fallback fetching missed OwO guild replies and DM captcha prompts.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, limiter, first_check_after, check_every, dm_check_every, max_concurrent_fetches, history_limit)` | — |
| `start(self)` | — |
| `stop(self)` | — |
| `note_dm_message(self, message)` | — |
| `async run(self)` | — |
| `async tick(self, now)` | — |
| `async read_channel(self, channel, after_id, since)` | — |
| `async read_messages(self, channel, after_id, since, limit, keep)` | — |
| `async check_dm(self)` | While Gateway is down, poll OwO DM history so DM captchas are recovered immediately. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `utc_timestamp(moment)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.global_rate_limiter`](global_rate_limiter.md)
- **External Library Roles**: `discord`

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
