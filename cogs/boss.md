# `cogs/boss` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_FIGHT_ATTEMPTS` | `3` |
| `MIN_PRECLICK_STABILIZATION_SECONDS` | `0.65` |
| `VERIFY_TIMEOUT_SECONDS` | `4.0` |
| `ACK_GRACE_SECONDS` | `0.75` |
| `RETRY_BACKOFF_BASE_SECONDS` | `1.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `Boss`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `boss_quest_need(self)` | Return remaining boss fights/tickets needed by active daily quests. |
| `async maybe_refresh_quest_boss(self)` | When this account has an active boss quest, refresh a boss card in its target channel.  Strictly respects guild_mode/ignore_guilds and enforces a long cooldown (>= 10 min) so questing never spams `owo boss`. |
| `async initial_boss_scan(self)` | — |
| `async cog_load(self)` | Create initial scan task in async context. |
| `async cog_unload(self)` | — |
| `async register_actions(self)` | — |
| `async on_socket_raw_receive(self, msg)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`component_v2_zelda`](../component_v2_zelda/README.md), [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`utils.atomic_io`](../utils/atomic_io.md)
- **External Library Roles**: `discord`

## 5. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
