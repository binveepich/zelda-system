# `core/eco_automation` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Eco Farm Automation: persisted eco<->farm phase state and switching rules.

## 2. Design Invariants & Contracts
- `eco -> farm` switches when tracked lootboxes `>= threshold (100)` outside the `ANTI_FLAP_SECONDS (1800s)` window.
- `farm -> eco` switches when any enabled primary gem (`huntGem`, `empoweredGem`, `luckyGem`) hits `<= 0` AND `boxes_left <= 0` outside anti-flap.
- Persists state atomically with file-signature cache invalidation and background writer flush.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `PHASES` | `('eco', 'farm')` |
| `DEFAULT_LOOTBOX_THRESHOLD` | `100` |
| `REPLACE_TRIES` | `4` |
| `REPLACE_WAIT` | `0.03` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `EcoState`
Thread-safe atomic persistence for per-account Eco<->Farm phase & box tracking.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, path)` | — |
| `load(self)` | — |
| `record(self, uid)` | — |
| `phase(self, uid)` | — |
| `since(self, uid)` | — |
| `reason(self, uid)` | — |
| `opened_at(self, uid)` | — |
| `tracked_boxes(self, uid)` | — |
| `set_tracked_boxes(self, uid, normal, fabled)` | — |
| `add_tracked_boxes(self, uid, normal, fabled)` | — |
| `set_phase(self, uid, phase, reason, now)` | — |
| `mark_opened(self, uid, now)` | — |
| `flush(self, timeout)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `decide(phase, lootboxes, gems_left, boxes_left, since, now, threshold, anti_flap_seconds)` | Return `(new_phase or None, reason)` for Eco <-> Farm switching. |
| `usable_gem_counts(available_gems, gem_cfg, gem_tiers)` | Return `{kind: total_usable_count}` across enabled tiers for primary farm gem types. |
| `async evaluate_eco_to_farm(bot, normal_boxes, now, eco_state)` | Evaluate Eco -> Farm flip for an `eco_farm_auto*` account. |
| `async evaluate_farm_to_eco(bot, gems_left, boxes_left, now, eco_state)` | Evaluate Farm -> Eco flip for an `eco_farm_auto*` account. |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md)

## 6. Architectural Cross-References
- [Eco & Gem Dormancy State Diagram](../architecture/diagrams/07-eco-gem-dormancy-state.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
