# 06. Runtime View (arc42 §06)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

This section describes the primary runtime scenarios and interaction flows. Corresponding strict Mermaid diagrams live in [`architecture/diagrams/`](../diagrams/).

## Scenario 1: Fleet Startup & Wave Launch
1. Bootstrap validates environment integrity, initializes the rotating session logger, and installs the global asyncio exception handler.
2. Startup inspects `data/resume_accounts.json` (if present, age `<= 600s` with `60s` clock-skew allowance) or `multi_account.start_idle` to determine standby vs immediate activation.
3. Proxy pool loads `config/proxies.txt` and health state `data/proxy_state.json`; captcha providers load `config/captcha.toml` and run resilient balance probes (`auth`, `network`, `no_credits`).
4. `begin_fleet_startup()` arms the coalesced `system_startup` webhook gate (`all_ready_event`).
5. Accounts launch in waves (default `wave_size: 10`), staggered `1.5–3.5s` per account and `3.0–6.0s` per wave, passing gateway `IDENTIFY`/`RESUME` through `ReconnectGovernor`.
6. Once ready, `mark_fleet_ready()` releases the single coalesced `system_startup` webhook summary.

## Scenario 2: Hybrid Quest & Checklist Sweep + Smart Reroll
See [`architecture/diagrams/03-quest-ocr-and-reroll-flow.mmd`](../diagrams/03-quest-ocr-and-reroll-flow.mmd).
1. Account enters sweep across `Quests` → `Daily` → `Weekly` tabs using the configured prefix.
2. Detection picks `v2_text` if multiline Component V2 progress bars (`▰`/`▱`) exist; otherwise downloads the PNG attachment through the account proxy to ephemeral `ocr_staging/`, upscales `3x`, runs Pass 1 (`--psm 4`) for quest text and Pass 2 (`--psm 11`) for `x/y` counts, then deletes the staged image immediately.
3. Finished slots trigger Component V2 claim actions (`quests:claim`, `checklist:claim`, `weeklychecklist:claim`); board updates re-verify completion before recording done state.
4. Peer-dependent quests register requests in `QuestCoordinator`, which selects a sibling sharing the same guild channel (`cookie` prioritizes highest OwO level; `battle_friend` waits for `sent_message_id` before clicking `Accept`).
5. Unsolvable/blocked/stalled slots pass through the 6-layer Auto-Reroll Guard (`BR-12`) or operator manual slot reroll via the dashboard, followed by a `6s` post-reroll resweep.

## Scenario 3: Shared-Channel Guild Boss Coordination
See [`architecture/diagrams/04-boss-coordinator-state.mmd`](../diagrams/04-boss-coordinator-state.mmd).
1. Upon observing a boss card in a guild passing `guild_mode` (`"all"` or `"specific"`), `BossCoordinator` constructs a `_BossPlan` ordered by `fight_order()` (quest holders first at `0.3–1.0s`, non-quest accounts highest-level first at `1.0–3.0s`).
2. Each account inspects `pending_turns(battle_id, now)` (thread-safe across both `"first"` turns and `"extra"` ticket grace windows of `30s`, offset `5s` after first turn).
3. Non-disabled `Fight!`/`Confirm` buttons are clicked with a tracking nonce; success validates against gateway `INTERACTION_CREATE`/`SUCCESS`/`FAILURE` or `MESSAGE_UPDATE`.
4. Ephemeral out-of-ticket notices mark the account cooling down until `no_ticket_cooldown_seconds` / Pacific reset without blocking teammates; `already_fought_reply` calls `turn_done()`.
5. If a card exceeds `600s` without clicks, one account acquires `claim_channel_refresh()` (cooldown `300s`, in-flight lock `30s`) to refresh. HTTP `404`/`10008` evicts the message fleet-wide (`3600s`); `429` imposes channel-scoped backoff (`60–600s`).

## Scenario 4: HuntBot Cycle (`ah` / `huntbot`)
See [`architecture/diagrams/05-huntbot-state-machine.mmd`](../diagrams/05-huntbot-state-machine.mmd).
1. Scheduler triggers HuntBot; `trigger_action()` checks `cooldown_until` first, then `_next_run_at`, falling back to `DEFAULT_CHECK_INTERVAL (900s)` only when both have expired.
2. OwO replies either:
   - `"I AM BACK WITH..."` → schedules short restart (`20s`).
   - Remaining time / `<t:...:R>` → parses exact seconds and sets `cooldown_until` + `is_busy = False`.
   - Password prompt (`BEEP BOOP`, including Discord reply messages) → routes strictly to `huntbot_solver`, submits answer, schedules `CONFIRM_RECHECK_DELAY (120s)`.
   - Missing duration → schedules `STATUS_PROBE_DELAY (60s)`.
   - Insufficient cowoncy / invalid amount → backs off HuntBot schedule only.
3. At no point does HuntBot invoke security captcha pause or `WaveShield`.

## Scenario 5: Security Captcha & Wave Shield
See [`architecture/diagrams/06-captcha-and-wave-shield.mmd`](../diagrams/06-captcha-and-wave-shield.mmd).
1. Bot-suspicion captcha triggers `bot.pause("captcha")`, fires a `CRITICAL` webhook alert (redacted), and invokes `WaveShield.note_captcha(account_id)`.
2. Local shared-session ONNX attempts letterword captchas first; web hCaptcha challenges iterate `Captchaly → YesCaptcha → NopeCHA → AntiCaptcha` with resilient balance gating. Unresolved challenges remain queued for manual operator resolution in the control plane (`/api/captcha/current`, `/api/captcha/submit`).
3. If `>= 3` distinct accounts record captcha within `300s`, `WaveShield` places non-flagged active siblings into `wave_hold` for randomized `20–40m`, releasing each staggered across an additional `10m`.

## Scenario 6: Eco Automation & Gem Dormancy
See [`architecture/diagrams/07-eco-gem-dormancy-state.mmd`](../diagrams/07-eco-gem-dormancy-state.mmd).
1. Accounts running `eco_farm_auto*` evaluate `decide()` outside the `1800s` anti-flap window.
2. Dropping `lootboxes >= threshold` flips `eco -> farm`; exhausting any primary gem AND reaching `0` boxes flips `farm -> eco`.
3. Independently, when `gem_dormancy_enabled` is true and primary gems + boxes are empty, `GemDormancy` pauses risky farm/gamble commands until restock or next `America/Los_Angeles` midnight while keeping safe maintenance commands running.

## Scenario 7: Session Cycle & Clean Exit-`75` Restart
See [`architecture/diagrams/08-session-cycle-and-restart.mmd`](../diagrams/08-session-cycle-and-restart.mmd).
1. After `after_minutes` of runtime, `SessionCycle` transitions `armed -> resting` for randomized `rest_minutes`.
2. When rest completes (and `restart_after_rest == true`), `standby.persist_for_restart()` writes non-flagged UIDs to `data/resume_accounts.json`.
3. Graceful shutdown closes AutoVote clients, bot HTTP/gateway sessions, stops `BatchedSQLiteWorker`, executes `PRAGMA wal_checkpoint(TRUNCATE)`, flushes debounced stats/eco/rest/hunt/log writers, and exits with code **`75`** so the external supervisor restarts a fresh process.

## Scenario 8: Warehouse Money Flow
See [`architecture/diagrams/09-money-flow-sequence.mmd`](../diagrams/09-money-flow-sequence.mmd).
1. Each account with `cash_transfer.enabled` picks a randomized timestamp inside the Pacific day window (`start + after_min` to `end - before_min`).
2. Transfer amount respects `reserve`, `min_give`, `max_give`, sender daily level limit, and receiver remaining daily level limit.
3. Ledger inserts a `planned` row (`UNIQUE(owo_day, sender_uid)`), awaits OwO confirmation card within `90s`, clicks confirm, updates `confirmed_amount` and `money_receiver_state`, or increments `fail_streak` (suspending receiver at `>= 2` failures).
