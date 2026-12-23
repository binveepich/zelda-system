# `cogs/weapon` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Safe OwO Weapon Economy Cog (opt-in via commands.weapon.enabled).  Features: - Weapon list inspection (`owo w` pagination) & detail stat parsing (`owo w <uwid>`) - Automatic favorite protection (`weapon_favorite` star click) for equipped / backup / Empowered / Team Builder weapons - Shard-to-crate exchange (`owo buy 100` at 40 shards/crate) and crate opening - Strict confirm-card guard before ANY Sell/Dismantle click: clicks Cancel immediately if any protected weapon appears OR if `...and N more` hides items.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `RARITIES` | `('common', 'uncommon', 'rare', 'epic', 'mythical', 'legendary', 'fabled')` |
| `CRATE_SHOP_ID` | `100` |
| `CRATE_SHARD_COST` | `40` |
| `CRATE_OPEN_BATCH` | `15` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `Weapon`
Opt-in OwO weapon scanner, favorite protector, shard exchange, and guarded seller.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async register_actions(self)` | — |
| `async cog_unload(self)` | — |
| `block_rank(self, rank)` | — |
| `async run_cycle(self)` | — |
| `async on_message(self, message)` | — |
| `async on_message_edit(self, _before, after)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `parse_weapon_row(line)` | Parse one row from OwO's `owo w` listing. |
| `parse_weapon_page(text)` | Parse one page of `owo w` -> `{"owner", "weapons", "none", "page", "pages"}`. |
| `parse_weapon_detail(text)` | Parse an `owo w <uwid>` detail embed/V2 card for stats, wear, empowered, and quality. |
| `parse_shard_balance(text)` | Parse `owo ws` shard count. |
| `parse_confirm_list(text)` | Parse an `owo sell` / `owo dismantle` confirmation card. |
| `register_protected_uwids(uid, uwids)` | Register protected weapon IDs (equipped/team/reserve) so Weapon never sells them. |
| `get_protected_uwids(uid)` | — |
| `compute_protected_weapons(records, extra_protected)` | Identify all weapons requiring protection: equipped, Empowered, best reserve per type, and Team Builder set. |
| `confirm_guard(uid, text, records, extra_protected)` | Return abort reason string if a Sell/Dismantle confirm card must be cancelled, or None if safe.  Aborts unconditionally when: - Any protected weapon (equipped, favourite, reserve, Empowered, or extra_protected) appears - `...and N more` or total > listed rows hides items (`hidden == True`) - Card we |
| `find_cancel_button(buttons)` | Locate the red Cancel button on an OwO Sell/Dismantle confirm card. |
| `find_confirm_button(buttons)` | Locate the green Sell/Dismantle confirm button (never Cancel). |
| `find_favorite_button(buttons)` | Return `(button, currently_favorited)` on an `owo w <uwid>` detail card. |
| `async setup(bot)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`component_v2_zelda`](../component_v2_zelda/README.md), [`core`](../core/README.md), [`core.defaults`](../core/defaults.md)
- **External Library Roles**: `discord`

## 5. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
