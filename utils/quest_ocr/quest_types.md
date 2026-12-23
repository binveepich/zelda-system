# `utils/quest_ocr/quest_types` — Architecture Specification

> **Subsystem**: Quest OCR Extractors | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Canonical OwO quest & checklist classification across OCR cards and V2/embed text.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_quest_phrase(text)` | Lowercase quest text with markdown, custom emojis, and leading row numbers removed. |
| `strip_counts(text)` | Remove embedded integers so count-based tasks map to one canonical phrase. |
| `match_quest_key(text)` | Match a possibly noisy OCR or V2 phrase to its canonical `QUEST_IDS` key. |
| `lookup_quest(text)` | Return `QUEST_IDS` metadata dict for `text`, or `{}` when unknown. |
| `extract_emote_verb(text)` | Return an explicit OwO emote verb mentioned in a quest description, or None. |
| `extract_gamble_mode(text)` | Return explicit gamble subcommand ('cf', 'slots', 'bj') if required by quest text, else None. |
| `shares_progress(quest_id)` | — |
| `is_passive(quest_id)` | — |
| `quest_delay_rank(quest_id)` | — |
| `classify_quests(fresh_quests)` | Split extracted OCR quest rows into `(recognized, unknown)` preserving board order. |
| `parse_v2_multiline_quest_rows(text_blocks)` | Parse numbered multi-line Text-Mode quest blocks into raw quest rows.  `text_blocks` is a list of lines (or text blobs containing newlines). Each row has `slot`, `pos`, `raw_title`, `title`, `description`, `quest` (`"title description"` for :func:`classify_quests`), `current`, `total`, `complete`, ` |
| `is_v2_all_claimed_quests_board(text_lines, claim_ok)` | Return True when a V2 Quests tab shows only claimed slot(s) and zero active quests.  Strict safety invariant: returns False for blank, unparseable, or OCR-failed boards that lack explicit `CLAIMED` / `Rewards earned` / `finished all of your quests` markers, or whenever any active unclaimed quest row |
| `evaluate_quest_solvability(row, bot, fleet_bots, now)` | Evaluate quest solvability; delegates to :func:`core.quest_reroll.evaluate_quest_solvability`. |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`utils/quest_ocr/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
