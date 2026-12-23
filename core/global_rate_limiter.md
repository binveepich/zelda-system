# `core/global_rate_limiter` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Thread-safe global token bucket shared across account loops and threads.

## 2. Design Invariants & Contracts
- Process-wide thread-safe single-token bucket (`rate = 3.0 req/s`, `capacity = 1.0`) shared across threads and asyncio loops.

## 3. Public Interface Contract (Declarative Signatures)
### Class `GlobalRateLimiter`
Limit callers across threads and event loops with a single-token bucket.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, rate_per_second)` | — |
| `set_rate(self, rate_per_second)` | — |
| `rate_per_second(self)` | — |
| `try_acquire(self)` | — |
| `async acquire(self)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [AsyncAPI Event Contracts](../architecture/contracts/events/zelda-events-asyncapi.yaml)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
