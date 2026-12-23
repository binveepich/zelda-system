# `zelda_engines/quest_engine` — Architecture Specification

> **Subsystem**: High-Level Engines | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
 Non-blocking Quest & Checklist automation engine inspired by kranus-enhanced: - Canonical phrase normalization & delay-ranked task prioritization - Non-blocking execution (never stalls grinding.py when an alt/cooldown is unavailable) - Safe stuck/unknown quest auto-reroll (only when no completed row awaits claim) - Automated pending checklist action runner (daily, cookie, quest claim, hunt/battle nudges)

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `STUCK_REROLL_HOURS` | `6.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `QuestProgressTracker`
Track per-quest progress timestamps to identify stuck quests for safe rerolling.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `update(self, quests, now)` | — |
| `stuck_seconds(self, quest, now)` | — |

### Class `ZeldaQuestEngine`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `classify_task_id(cls, description)` | Return canonical task ID for a quest description, or None when unrecognized. |
| `note_quest_claim(self, ts)` | — |
| `get_reroll_status(self, owo_day)` | Return structured per-account reroll status for auto/manual gates. |
| `schedule_post_reroll_resweep(self, delay_seconds)` | Schedule a one-shot delayed `owo quest` re-sweep to verify a reroll. |
| `async request_slot_reroll(self, slot, force, resweep_delay)` | Validate, enqueue `owo quest rr <slot>`, and schedule verification sweep. |
| `verify_pending_reroll(self, new_quests)` | Check whether the previous `owo quest rr` removed the intended row. |
| `start(self)` | — |
| `async run_solver_tick(self, now)` | Execute one non-blocking Checklist + Quest evaluation pass. |
| `async execute_pending_checklist(self, checklist_state, now)` | Execute doable pending OwO checklist items non-blockingly. |
| `is_alt_quest(self, desc)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_task_text(text)` | Clean markdown, custom emojis, and leading row numbers from quest/checklist text. |
| `classify_quest_task(description)` | Classify an OwO quest or checklist description into structured task metadata. |
| `pick_reroll_slot(quests, tracker, now, stuck_hours)` | Return 1-based slot to reroll on the Quests board, or None.  Safety rule (from kranus-enhanced): never reroll while any quest is completed/unclaimed, because claiming shifts row positions on OwO's board. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`utils.quest_ocr`](../utils/quest_ocr/README.md)

## 5. Architectural Cross-References
- [Subsystem Index (`zelda_engines/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
