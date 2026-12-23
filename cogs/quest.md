# `cogs/quest` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
 Unified 3-Tab OwO Quest & Checklist Cog: - Handles both `owo cl` (`checklist`) and `owo quest` via Components V2 + 2-pass local Tesseract OCR - Downloads tab PNG bytes BEFORE claiming or switching tabs (prevents CDN 404s) - Sweeps Quests -> Daily -> Weekly (skipping tabs already marked done in data/quest_done.json) - Verifies post-claim MESSAGE_UPDATE + post-claim OCR with 0 open rows before marking quest_done.json - Feeds OCR lootbox/crate counts to drop_quota.QUOTA.settle() - Schedules real-time 5-10s claim sweeps on quest completion and syncs checklists on daily/cookie/vote/boss

## 2. Public Interface Contract (Declarative Signatures)
### Class `Quest`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async register_actions(self)` | — |
| `async cog_unload(self)` | — |
| `trigger_action(self)` | — |
| `trigger_checklist(self)` | — |
| `async request_checklist_sync(self, reason, force)` | Queue a debounced `owo checklist` (`owo cl`) check when daily checklist items remain open. |
| `schedule_claim_sweep(self, delay, reason)` | Schedule a claim sweep (`owo quest`) in 5-10s when a quest completes. |
| `mark_checklist_item_progress(self, key, count)` | Update cached checklist item locally; return True if all items just became complete. |
| `async on_socket_raw_receive(self, msg)` | — |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `parse_checklist_lines(lines, already_claimed)` | Parse checklist lines from OwO Embeds or Components V2 into structured checklist state. |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`component_v2_zelda`](../component_v2_zelda/README.md), [`core`](../core/README.md), [`core.defaults`](../core/defaults.md), [`utils.quest_ocr`](../utils/quest_ocr/README.md), [`utils.quest_ocr.get_quest_details`](../utils/quest_ocr/get_quest_details.md), [`utils.quest_ocr.local_ocr`](../utils/quest_ocr/local_ocr.md), [`utils.quest_ocr.quest_types`](../utils/quest_ocr/quest_types.md), [`zelda_engines.quest_engine`](../zelda_engines/quest_engine.md)
- **External Library Roles**: `discord`, `uuid`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
