# `core/group_chat` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Multi-account conversational Group Level Chat engine with 3-day script deduplication.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_CONVERSATIONS` | `6` |
| `ACCOUNTS_PER_CONVO` | `3` |
| `GAP_BETWEEN_CONVOS` | `(5.0, 45.0)` |
| `NIGHT_GAP_FACTOR` | `1.5` |
| `TYPE_SECONDS` | `(1.0, 4.0)` |
| `TYPE_PER_CHAR` | `0.12` |
| `TYPING_MAX` | `8.0` |
| `RECENT_DIALOGUE_DAYS` | `3` |
| `FOLLOWUP_CHANCE` | `0.7` |
| `MAX_CHAIN` | `3` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `DialogueLine`
### Class `Dialogue`
### Class `ChatAction`
### Class `GroupChatPlanner`
Pure planner coordinating 2-4 idle accounts in shared channels (max 6 dialogues).

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, dialogues, rng, clock, hour_of, night_factor)` | — |
| `set_idle(self, uid, idle, name, channel_id)` | Update idle status; non-idle accounts yield and exit all active dialogues immediately. |
| `eligible_idle_uids(self)` | — |
| `active_conversation_count(self)` | — |
| `recent_dialogue_ids(self, now)` | — |
| `next_action(self, now)` | Advance state and return the next due `ChatAction`, or None if idle/waiting. |
| `mark_sent(self, convo_id, now)` | — |
| `mark_failed(self, convo_id)` | — |

### Class `GroupChatCoordinator`
Fleet coordinator routing multi-account channel planners for `cogs/level_quotes.py`.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `planner_for(self, channel_id, night_factor)` | — |
| `update_bot_state(self, channel_id, uid, idle, name, night_factor)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `slot_of_hour(hour)` | — |
| `local_hour(ts)` | — |
| `typing_duration_for(text, base_seconds, night, night_factor)` | Scale simulated typing duration linearly with message length (~0.12s/char). |
| `load_dialogues(path)` | Load pre-written conversation scripts from `path` (falls back cleanly if missing). |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md)

## 5. Architectural Cross-References
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
