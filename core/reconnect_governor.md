# `core/reconnect_governor` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Fleet-wide pacing and mass-disconnect backoff for gateway IDENTIFY/RESUME.

## 2. Design Invariants & Contracts
- Serializes fleet gateway `IDENTIFY`/`RESUME` attempts with `min_interval_seconds = 3.0s`.
- Triggers randomized backoff (`30–120s` envelope) when `>= 10` disconnects occur inside `5.0s`.

## 3. Public Interface Contract (Declarative Signatures)
### Class `ReconnectGovernor`
Serialize gateway IDENTIFY/RESUME attempts across the fleet and back off on mass drops.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, min_interval_seconds, mass_threshold, mass_window_seconds, backoff_base_seconds, backoff_jitter_seconds, backoff_duration_seconds, clock, ...)` | — |
| `async acquire(self)` | Wait for a fleet-paced reconnect slot; returns total seconds waited. |
| `set_min_interval(self, seconds)` | — |
| `configure_detection(self, mass_threshold, mass_window_seconds, backoff_base_seconds, backoff_jitter_seconds, backoff_duration_seconds)` | — |
| `enter_backoff_mode(self, base_seconds, jitter_seconds, duration_seconds)` | — |
| `is_backoff_active(self)` | — |
| `current_delay(self)` | — |
| `record_disconnect(self)` | Record a gateway disconnect; return True if mass-disconnect backoff triggered. |
| `reset(self)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [arc42 §06 Runtime View](../architecture/arc42/06-runtime-view.md)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
