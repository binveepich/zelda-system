# `core/` — Core Orchestration Layer

> **Mode**: `PURE-ARCHITECTURE` (`Build b421`) — Specification blueprints only; zero executable code.

Central runtime state, fleet coordinators, watchdogs, eco/rest/cycle managers, and rate limiters.

## Sub-Packages
| Package | Summary |
| :--- | :--- |
| [`backup/`](backup/README.md) | Password-derived ZBAK1 (PBKDF2-HMAC-SHA256 + AES-256-GCM) atomic archive and snapshot builder. |

## Module Specifications
| Specification | Scale | Summary |
| :--- | :--- | :--- |
| [`battle_friend.md`](battle_friend.md) | Medium-Large | Kranus-grade send-confirmed mutual pairing for OwO 'Battle with a friend' quests. |
| [`boss_coordinator.md`](boss_coordinator.md) | Medium-Large | Shared-channel Guild Boss Fleet Coordinator |
| [`bot.md`](bot.md) | Large (Core Subsystem) | Core Orchestration Layer module |
| [`captcha_retry.md`](captcha_retry.md) | Compact | Smart retry decision logic for transient captcha provider failures. |
| [`captcha_stats.md`](captcha_stats.md) | Medium | Per-account captcha timestamp tracking and adaptive hunt/battle slowdown. |
| [`captcha_wave.md`](captcha_wave.md) | Medium | Process-wide captcha wave shield |
| [`deepsleep_manager.md`](deepsleep_manager.md) | Medium | Synchronised DeepSleep: fleet-wide pause/wake without disconnecting gateway sessions. |
| [`defaults.md`](defaults.md) | Large (Core Subsystem) | Built-in defaults, internalized static tables, sparse-override helpers, and unified config resolvers for Zelda System |
| [`drop_quota.md`](drop_quota.md) | Medium | Persistent OwO-day drop quota tracker (3 lootboxes & 3 weapon crates per OwO day). |
| [`eco_automation.md`](eco_automation.md) | Medium-Large | Eco Farm Automation: persisted eco<->farm phase state and switching rules. |
| [`eco_day.md`](eco_day.md) | Medium | Eco day done coordinator: hold risky farm commands until OwO reset after daily+quest+drops finish. |
| [`gateway_options.md`](gateway_options.md) | Compact | Lean Discord gateway options for multi-account self-bot efficiency. |
| [`gem_dormancy.md`](gem_dormancy.md) | Compact | Gem dormancy: suspend risky Farm/gamble commands when primary gems & boxes run dry. |
| [`global_rate_limiter.md`](global_rate_limiter.md) | Compact | Thread-safe global token bucket shared across account loops and threads. |
| [`group_chat.md`](group_chat.md) | Medium-Large | Multi-account conversational Group Level Chat engine with 3-day script deduplication. |
| [`hunt_counter.md`](hunt_counter.md) | Medium | Persistent OwO-day hunt/battle counter, 5-tier slowdown, and Risk-Zone long rest. |
| [`loop_watchdog.md`](loop_watchdog.md) | Medium | Sample stack frames when an account event loop stalls for >5s (never reads locals). |
| [`lost_command.md`](lost_command.md) | Compact | Recover a hunt or battle command that silently fell out of the scheduler/queue cycle. |
| [`memory_watchdog.md`](memory_watchdog.md) | Medium | Process memory, object-census, and gc.freeze() watchdog. |
| [`money_flow.md`](money_flow.md) | Medium-Large | Scheduled warehouse Cowoncy transfers with OwO-day limits & SQLite ledger. |
| [`presets.md`](presets.md) | Medium | Non-destructive runtime preset overlays (custom / farm / eco / eco_huntbot / eco_farm_auto*). |
| [`quest_coordinator.md`](quest_coordinator.md) | Medium-Large | Fleet-wide multi-account QuestHandler coordinator with cross-loop locking and guild checks. |
| [`quest_done.md`](quest_done.md) | Medium | Persistent per-account completion timestamps for OwO Daily, Weekly, and Quests tabs. |
| [`quest_reroll.md`](quest_reroll.md) | Large (Core Subsystem) | Safe Quest Auto-Reroll with row-shift protection and post-reroll board verification. |
| [`reconnect_governor.md`](reconnect_governor.md) | Medium | Fleet-wide pacing and mass-disconnect backoff for gateway IDENTIFY/RESUME. |
| [`reply_fallback.md`](reply_fallback.md) | Medium | Recover missed OwO channel replies and DM captcha warnings via REST history fallback. |
| [`reset_guard.md`](reset_guard.md) | Compact | Reset guard: defer long breaks overlapping OwO daily reset until daily quests finish. |
| [`rest_state.md`](rest_state.md) | Medium | Rest timers and owed long breaks persisted to disk across restarts. |
| [`session_cycle.md`](session_cycle.md) | Medium-Large | Session cycling: scheduled fleet rest followed by clean exit-75 restart & resume. |
| [`standby.md`](standby.md) | Medium | Start-Idle / Standby boot controller and clean restart resume store. |
| [`state.md`](state.md) | Medium-Large | Core Orchestration Layer module |
| [`target_filter.md`](target_filter.md) | Medium-Large | Pre-dispatch gateway event filter for multi-account efficiency. |
| [`vote_timing.md`](vote_timing.md) | Compact | OwO reset-aligned Top.gg AutoVote scheduling (00:00 US/Pacific and 12h midday). |

---
Back to [Zelda System Root README](../README.md) · [Architecture Suite](../architecture/README.md)
