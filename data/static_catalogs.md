# Static Reference Catalogs Specification

| Logical Catalog | Consumer Subsystems | Architectural Role |
| :--- | :--- | :--- |
| `battle_species` | `cogs/team_builder` | Pet species stat metadata used to score and fill Boss/Team slots (1–3). |
| `battle_weapons` | `cogs/weapon`, `cogs/team_builder` | Weapon traits and rarity classes supporting B2 guard and Team Builder selection. |
| `level_dialogues` | `cogs/level_quotes`, `core/group_chat` | Localized conversational pools enforcing 3-day non-repetition windows during Group Level Chat. |
| `webhook_templates` | `modules/webhook_manager` | Default title/description/footer templates for `system_startup` and 7 event types (supports optional user override). |
| `zelda_quotes` | `cogs/level_quotes` | Fallback quote corpus for level-grinding lanes. |
