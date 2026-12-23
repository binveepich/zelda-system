# `core/bot` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal core orchestration layer component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `ZeldaBot`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, token, channels, proxy_url, proxy_auth, proxy_label, account_index, account_name)` | — |
| `async setup_hook(self)` | — |
| `get_startup_delay(self, offset)` | — |
| `async on_ready(self)` | — |
| `async on_command_error(self, ctx, error)` | — |
| `async await_deepsleep(self)` | Pause command dispatch during a global DeepSleep window without disconnecting. |
| `async connect(self, reconnect)` | Connect/reconnect through the fleet-wide ReconnectGovernor. |
| `gateway_connected(self)` | — |
| `hand_history_message(self, message)` | Inject a message fetched from REST history into the cog pipeline once (deduped). |
| `is_risk_resting(self, now)` | — |
| `dispatch(*args)` | — |
| `mark_help_channel(self, channel_id, ttl)` | Temporarily watch `channel_id` so OwO replies to cross-channel help commands are processed. |
| `watched_channel_ids(self)` | Return all channel IDs this account should accept OwO responses from (primary + channels + feature + active help). |
| `is_watched_channel(self, channel_id)` | — |
| `async send_message(self, content, skip_typing, priority, target_channel_id, bypass_pause)` | — |
| `stats(self)` | — |
| `get_autovote_telemetry(self)` | Return structured live AutoVote telemetry for Dashboard and webhook snapshots. |
| `get_telemetry_snapshot(self)` | Collect rich per-account state telemetry for webhook account_summary embeds. Returns dict with keys: username, state, uptime_hhmm, stats, gems_status, quest_summary, huntbot_summary, inventory. |
| `log(self, log_type, message, data, subsystem)` | — |
| `log_trace(self, subsystem, event, message, data, level)` | Emit a structured deep-debug trace event to `debug.jsonl` without cluttering CLI output. |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`component_v2_zelda`](../component_v2_zelda/README.md), [`component_v2_zelda.parser`](../component_v2_zelda/parser.md), [`core`](README.md), [`core.defaults`](defaults.md), [`core.gateway_options`](gateway_options.md), [`core.loop_watchdog`](loop_watchdog.md), [`core.lost_command`](lost_command.md), [`core.reconnect_governor`](reconnect_governor.md), [`core.reply_fallback`](reply_fallback.md), [`core.state`](state.md), [`core.target_filter`](target_filter.md), [`modules.captcha_solver`](../modules/captcha_solver.md), [`modules.file_logger`](../modules/file_logger.md), [`modules.identity`](../modules/identity.md), [`modules.web_solver`](../modules/web_solver.md), [`modules.webhook_manager`](../modules/webhook_manager.md), [`modules.zelda_human`](../modules/zelda_human.md), [`modules.zelda_logs`](../modules/zelda_logs.md)
- **External Library Roles**: `aiohttp`, `discord`, `rich`, `unicodedata`

## 4. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
