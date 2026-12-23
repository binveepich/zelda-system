# `modules/zelda_human` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal external integration modules component for Zelda System.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_TYPING_COMMAND_SECONDS` | `4.5` |
| `MAX_TYPING_QUOTE_SECONDS` | `8.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `ZeldaHuman`
| Method Signature | Role |
| :--- | :--- |
| `async check_and_run_human_break(bot)` | Run scheduled human break independently of typing_enabled/skip_typing.  Returns True if a break was executed during this call. |
| `async zelda_send(bot, channel, content)` | — |
| `zelda_calculate_typing_speed(text, wpm)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_time(val)` | Normalize configured delay values in seconds (never divide >= 2s by 1000). |
| `normalize_mistake(val)` | — |
| `validate_pair(min_val, max_val)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](../core/defaults.md), [`utils.misspell`](../utils/misspell.md)

## 5. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
