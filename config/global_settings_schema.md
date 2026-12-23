# `config/global_settings` — Tier 1 User Settings Dictionary

- Mirrors the exact user-tier key hierarchy enforced by `assert_user_tier`.

| Top-Level Group | Key Sub-Fields | Purpose |
| :--- | :--- | :--- |
| `core` | `prefix` (`"owo "`) | Command prefix preserved verbatim across full/shortform variants. |
| `multi_account` | `start_idle`, `session_cycle.{enabled, after_minutes, rest_minutes[2]}` | Fleet standby boot and clean exit-`75` cycling schedule. |
| `stealth` | `typing_enabled`, `speed_preset`, `adaptive_slowdown`, `human_break.*`, `deepsleep.*` | Pacing jitter, breaks, and gateway-preserving sleep windows. |
| `security` | `enabled`, `open_captcha_url_on_pc`, `open_captcha_url_on_mobile`, `notifications.{desktop, mobile}.*`, `captcha_solver.enabled` | Captcha handling and platform alert switches. |
| `webhook` | `enabled`, `url`, `username`, `avatar_url`, `ping_on_bot_captcha`, `ping_on_huntbot_captcha`, `ping_user_id`, `pet_ranks[]`, `events.{rare_pet, captcha, captcha_solved, daily, boss, rare_boxes, vote}` | Sky-Blue (`#0EA5E9`) alert routing and filters. |
| `auto_vote` | `enabled`, `webhook_notify`, `cooldown_hours` (`12`), `use_account_proxy` | Decoupled Top.gg AutoVote policy. |
| `reactionBot` | `enabled`, `hunt_and_battle`, `owo`, `pray_and_curse`, `cooldown[2]` | Automated command reaction triggers. |
| `level_grind` | `enabled`, `cooldown[2]`, `min_length`, `max_length`, `group_chat_enabled`, `group_chat_channels[]`, `group_chat_max_lines_per_hour`, `group_chat_night_slowdown` | Level grinding and natural group conversation controls. |
| `utilities` | `autochannel.{enabled, cooldown[2], channels[]}` | Periodic channel rotation. |
| `gambling` | `min_balance`, `max_balance`, `bet_strategy`, `max_bet` | Guardrails for gambling cogs. |
| `eco_automation` | `preset`, `lootbox_threshold` (`100`), `gem_dormancy_enabled` | Non-destructive preset selector and eco thresholds. |
| `commands` | `owo`, `hunt`, `battle`, `curse`, `pray`, `cookie`, `daily`, `check_balance`, `coinflip`, `slots`, `blackjack`, `sell_sac`, `gems`, `giveaway`, `huntbot`, `open`, `checklist`, `quest`, `rpp`, `shop`, `boss`, `cash_transfer`, `weapon`, `team_builder` | Per-feature schedules, targets, limits, and safety thresholds. |
