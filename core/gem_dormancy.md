# `core/gem_dormancy` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Gem dormancy: suspend risky Farm/gamble commands when primary gems & boxes run dry.

## 2. Design Invariants & Contracts
- Suppresses risky farm/gamble commands when primary gems and lootboxes are exhausted and `gem_dormancy_enabled = true`.
- Always permits allowlisted maintenance lanes (`daily`, `captcha`, `quest`, `checklist`, `cookie`, `inv`, `check_balance`, `auto_vote`, `boss`, `bf_*`, `level_quotes`).
- Automatically clears upon gem restock or `America/Los_Angeles` midnight reset.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `PRIMARY_GEM_TYPES` | `('huntGem', 'empoweredGem', 'luckyGem')` |
| `DORMANCY_LOG` | `str` |
| `DORMANCY_WAKE_LOG` | `str` |

## 4. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `is_dormancy_enabled(cfg)` | — |
| `is_dormant(bot, now)` | Return True if the bot is currently in active Gem Dormancy. |
| `activate(bot, missing_kinds, now)` | Enter `gem_dormant` until the next OwO reset when enabled in config. |
| `restock(bot, log_msg)` | Wake an account from Gem Dormancy when gems are restocked or OwO day resets. |
| `allows(cmd_data_or_id, content, options, bot)` | Return True if a queued/scheduled command may run during Gem Dormancy. |
| `holds(bot, cmd_data_or_id, content, options, now)` | Return True when Gem Dormancy suppresses this command. |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md), [`core.defaults`](defaults.md)

## 6. Architectural Cross-References
- [Eco & Gem Dormancy State Diagram](../architecture/diagrams/07-eco-gem-dormancy-state.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
