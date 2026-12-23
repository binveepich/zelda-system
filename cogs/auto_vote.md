# `cogs/auto_vote` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Headless Top.gg AutoVote cog running independently of the farm queue.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_IP_SWITCHES` | `2` |
| `MAX_FLEET_STAGGER_SECONDS` | `120.0` |
| `RATE_LIMIT_MIN_SECONDS` | `3600.0` |
| `RATE_LIMIT_MAX_SECONDS` | `3900.0` |
| `CF_BACKOFF` | `(1800.0, 3600.0)` |
| `FAIL_BACKOFF_BASE_SECONDS` | `600.0` |
| `FAIL_BACKOFF_MAX_SECONDS` | `3600.0` |
| `FAIL_BACKOFF` | `(600.0, 900.0)` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `VoteEgress`
One outbound route for a Top.gg vote: a proxy from config/proxies.txt, or the main IP.

| Method Signature | Role |
| :--- | :--- |
| `direct(cls)` | — |
| `from_url(cls, url)` | — |

### Class `AutoVote`
Background cog that votes for OwO Bot on Top.gg independently of zelda_queue.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, db_path, client_cls, ip_switch_delay, vote_timeout)` | — |
| `get_telemetry(self)` | Return structured live AutoVote status and Unix epoch timestamps for the Dashboard. |
| `async register_actions(self)` | — |
| `async cog_unload(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_egress_key(proxy)` | Return a deterministic key identifying the outbound IP/proxy egress. |
| `egress_cooldown_remaining(proxy, now)` | Return remaining seconds of 429 cooldown for this egress, or 0.0. |
| `trip_egress_cooldown(proxy, retry_after, now)` | Trip a 60-65 minute (or Retry-After) 429 cooldown for this egress. |
| `reset_egress_cooldowns()` | Clear all per-egress 429 cooldowns (used by tests). |
| `async setup(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`modules.topgg_browser_voter`](../modules/topgg_browser_voter.md), [`modules.topgg_client`](../modules/topgg_client.md), [`utils`](../utils/README.md), [`utils.vote_pacer`](../utils/vote_pacer.md)
- **External Library Roles**: `discord`, `importlib`

## 5. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
