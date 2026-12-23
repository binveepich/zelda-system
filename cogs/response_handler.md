# `cogs/response_handler` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal domain feature cogs component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `ResponseHandler`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `match_command_type(self, content)` | Map spaced/unspaced command text (e.g. 'owo h', 'owoh', 'o h', 'oh', 'owob') to canonical command type. |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, before, after)` | — |
| `extract_webhook_text(message, owner)` | Full searchable text: content + embed title/description/fields/footer + flattened Components V2. |
| `extract_image_url(message)` | First valid HTTP/HTTPS embed thumbnail or image URL (used for {animal_image_url}). |
| `build_owo_preview(message, max_len, owner)` | Build a single-line human-readable summary of an OwO message.  Combines content, embed title/description/fields, and flattened Components V2 text. Whitespace is collapsed and the result capped. |
| `extract_cowoncy_balance(text)` | Extract Cowoncy integer balance from OwO text (content, embeds, or Components V2).  Replaces Discord custom emoji tags `<:cowoncy:12345>` with their shortcode name so emoji snowflake IDs are never misread as Cowoncy digits. |
| `extract_account_level(text, owner, allow_bare_level)` | Extract the account's OwO level from text or a Discord message (content, embeds, V2 text).  Supports `Level 45`, `Level: 45`, `Lvl 45`, `Lv. 45`, and `Lv 45` on profile/level replies while continuing to reject pet/battle cards and give prompts. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](../core/README.md), [`core.state`](../core/state.md), [`utils`](../utils/README.md), [`utils.quest_ocr`](../utils/quest_ocr/README.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
