# 04. Business Rules and Domain Invariants

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`**

These invariants MUST hold in any independent re-implementation to preserve correctness and account safety.

## 1. Temporal Boundary: The OwO Day
- **BR-01**: All daily resets (cookies, lootbox/crate drop quotas, quest reroll ledger, hunt risk counter, warehouse Cowoncy transfer windows) align to **`00:00 America/Los_Angeles`** (Pacific Time, DST-aware via IANA `ZoneInfo("America/Los_Angeles")`, UTC fallback only if zone data is absent).

## 2. Two-Tier Config & Sparse Override Precedence
- **BR-02**: Effective account configuration resolves in strict precedence order:
  1. Internal core defaults (non-user-facing tuning constants).
  2. User global settings (`global_settings.json`).
  3. Per-account sparse override (`<user_id>_settings.json`), storing ONLY keys that diverge from global.
  4. Non-destructive runtime preset overlay (`custom` applies no overlay; `eco`/`farm`/`eco_huntbot`/`eco_farm_auto*` overlay command enable flags, gem order/tiers, box opening, and dormancy).
- **BR-03**: Built-in presets are immutable in content and name (only display accent color may be customized locally). Custom presets (`c_*`) are freely editable, copyable, overwritable, and deletable.

## 3. HuntBot vs Security Captcha Isolation
- **BR-04**: HuntBot (`ah` / `huntbot`) password verification prompts are gameplay mechanics and **MUST NEVER**:
  - set `bot.captcha_flag`,
  - call `bot.pause("captcha")`,
  - emit a security captcha wave event to `WaveShield`.
- **BR-05**: HuntBot timer precedence:
  - Active `cooldown_until > now` (real OwO return duration) always takes priority over `_next_run_at` and `DEFAULT_CHECK_INTERVAL (900s)`.
  - Explicit short scheduled `_next_run_at > now` (e.g., `20s` post-return, `60s` status probe, `120s` confirm recheck, or password/cowoncy backoff) MUST be preserved across `trigger_action()` without forcing `is_busy = True`.
  - Only when both timers are expired does dispatch reset to `900s`.

## 4. Guild Boss Turn Ordering & Channel Protection
- **BR-06**: Turn priority key for `fight_order(accounts)` is `(0 if quest_need > 0 else 1, -level, str(id))`: active Boss Quest holders always attack first, ties broken by highest level, then deterministic string ID order.
- **BR-07**: Boss button selection MUST reject `no`, `cancel`, `inspect`, and `leaderboard` controls; fallback style matching accepts Discord success/green (`style` in `{"success", "green", "3"}`) only among non-disabled clickable components.
- **BR-08**: A `429`/slowmode response on a boss channel scales backoff as `min(600s, max(retry_after, 60s) * (1 + 0.25 * min(strikes - 1, 4)))` and scopes strictly to boss channel refresh — never pausing unrelated `hunt` or `battle` lanes.
- **BR-09**: Once a boss card message returns HTTP `404` / Discord code `10008` (Unknown Message), it is evicted fleet-wide (`EVICTED_MESSAGE_TTL_SECONDS = 3600s`) and its plan is marked `over = True`.

## 5. Quest Resolution, Help Channels & 6-Layer Reroll Safety
- **BR-10**: Cross-account quest assistance MUST resolve a channel visible to both requester and helper within the **same Discord guild**. Canonical help ID aliases normalize `pray_by -> pray`, `curse_by -> curse`, `cookie_by -> cookie`.
- **BR-11**: Quest categories used by reroll evaluation:
  - Self-solvable: `owo`, `hunt`, `battle`, `battle_xp`, `hunt_count`, `battle_count`, `daily_task`, `quest_claim_task`, `pray_self`, `curse_self`, `open_lootbox`, `open_crate`, `sell_animal`, `sacrifice_animal`.
  - Passive drops: `find_rarity`, `find_lootbox`, `find_weapon_crate`.
  - Peer-dependent: `action_send`, `action_receive`, `pray`, `curse`, `cookie`, `battle_friend` (subset requiring alt account: all except `action_send`).
- **BR-12 (6-Layer Auto-Reroll Guard)**: An automated reroll proceeds ONLY when all six guards pass:
  1. Never blind-reroll invalid/blank rows (`0/0`).
  2. Never reroll locked quests (reply tokens like `"locked quest"` disable reroll for that slot).
  3. Current completion percentage `< reroll_max_progress_pct` (default `20%`).
  4. Cowoncy reward `< reroll_protect_reward_cowoncy` (default `1000`).
  5. No unclaimed finished quests sit on the board (prevents row-shift index errors when buttons shift).
  6. Verified clickable Component V2 `Reroll` button and exhausted/blocked daily limit check (default `reroll_blocked_hours = 3h`, `reroll_stuck_hours = 6h`, board staleness `7200s`, post-reroll resweep delay `6s`).

## 6. Eco Automation, Drop Quotas & Gem Dormancy
- **BR-13**: Daily drop limits default to `DAILY_LIMIT = 3` each for `lootbox` (`050`) and `crate` (`100`).
- **BR-14**: `eco <-> farm` transitions obey `ANTI_FLAP_SECONDS = 1800s` (30 minutes).
  - `eco -> farm`: requires `lootboxes >= threshold` (default `100`).
  - `farm -> eco`: requires at least one enabled primary gem kind (`huntGem`, `empoweredGem`, `luckyGem`) at `<= 0` AND `boxes_left <= 0`.
- **BR-15**: While `gem_dormant == True`, only `DORMANCY_ALLOWED_IDS` (or commands explicitly flagged `force_send`) execute. Dormancy automatically clears when gems restock or when `now >= gem_dormant_until` (next OwO reset).

## 7. Captcha Wave Shield & Restart Resume Exclusion
- **BR-16**: `WaveShield` ignores accounts already paused by `captcha`, `manual`, `stopped`, `wave_hold`, or `deepsleep`, and ignores the accounts that triggered the wave.
- **BR-17**: `standby.is_flagged(bot)` MUST exclude any account with `captcha_flag`, `banned`, active `captcha` pause, or stop/fatal reasons matching `ban`, `captcha`, `fatal`, or `kill` from `resume_accounts.json`.

## 8. Warehouse Money Flow Level-Tiered Daily Limits
- **BR-18**: Daily Cowoncy `(send_limit, receive_limit)` scale by OwO level `1..99` (clamped to `[1, 99]`). Sample anchor brackets:

| Level Bracket | Daily Send Limit | Daily Receive Limit |
| :--- | ---: | ---: |
| Level `1` | `64,000` | `64,000` |
| Level `9` | `176,000` | `176,000` |
| Level `10` | `5,190,000` | `7,785,000` |
| Level `20` | `10,330,000` | `20,660,000` |
| Level `30` | `15,470,000` | `38,675,000` |
| Level `50` | `25,750,000` | `90,125,000` |
| Level `70` | `36,030,000` | `162,135,000` |
| Level `90` | `46,310,000` | `254,705,000` |
| Level `99` | `46,436,000` | `255,398,000` |

- **BR-19**: Within each decade `10..99`, each +1 level increments `send_limit` by `+14,000` (with tier jumps of `+5,000,000` at every multiple of `10`); `receive_limit = send_limit * multiplier` where `multiplier` grows from `1.0` (Lv 1–9), `1.5` (Lv 10–19), `2.0` (Lv 20–29), `2.5` (Lv 30–39), `3.0` (Lv 40–49), `3.5` (Lv 50–59), `4.0` (Lv 60–69), `4.5` (Lv 70–79), `5.0` (Lv 80–89), to `5.5` (Lv 90–99). *(Derived directly from the `GIVE_LIMITS` table.)*
- **BR-20**: A sender has at most one ledger row per `(owo_day, sender_uid)` (`UNIQUE` constraint). A receiver reaches `suspended = 1` when `fail_streak >= DEAD_AFTER_FAILURES (2)`.

## 9. Weapon & Shop Guardrails
- **BR-21**: Weapon `sell`/`dismantle` MUST abort immediately if the target item is marked Favorite, equipped by Team Builder, or matches truncated listing notices (`"...and N more"`).
- **BR-22**: Purchasing Weapon Crate (`item 100`) consumes `40` Weapon Shards and MUST NOT be gated by Cowoncy balance checks.
