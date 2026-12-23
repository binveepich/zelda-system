# 07. Glossary & Ubiquitous Language

> Standard: **arc42 §12** | Baseline: **Zelda System `Build b421`**

| Term | Definition |
| :--- | :--- |
| **`3-NO` Gate** | Mandatory specification-repo audit requiring `0` code/binary files, `0` hidden execution surfaces, and `0` secrets or operational runbooks. |
| **AutoProtocol** | Automatic proxy transport probing sequence (`socks5 → http → socks4`) applied when a `proxies.txt` entry omits an explicit scheme. |
| **BossCoordinator** | Process-wide thread-safe planner coordinating shared-channel Guild Boss turns, quest-holder priority, `pending_turns()`, stale card refreshes, `404` eviction, and `429` channel backoff. |
| **Component V2** | Discord's structured message component tree (containers, sections, text displays, buttons) used by OwO for quests, checklists, boss cards, and confirmation dialogs. |
| **Cowoncy** | In-game currency in OwO; tracked via daily balances, reserve guards, and Warehouse Money Flow limits. |
| **DeepSleep** | Scheduled long sleep window that holds farm dispatches while preserving active Discord Gateway connections. |
| **Drop Quota (`3/3`)** | OwO's daily per-account cap of `3` lootboxes (`050`) and `3` weapon crates (`100`) reset at `00:00 America/Los_Angeles`. |
| **Eco / Farm Phase** | Operating modes managed by `EcoAutomation`: `eco` conserves high-tier gems and accumulates boxes; `farm` actively hunts/battles and consumes gems/boxes. |
| **Exit Code `75`** | Intentional process exit code emitted by `SessionCycle` after flushing state and writing `resume_accounts.json`, signaling the host supervisor to restart cleanly. |
| **Gem Dormancy** | Protective state suspending risky farm/gamble commands when primary gems (`huntGem`, `empoweredGem`, `luckyGem`) and lootboxes are exhausted until restock or Pacific reset. |
| **GlobalRateLimiter** | Process-wide thread-safe single-token bucket (`3.0 req/s`) shared across all accounts and threads to throttle Discord webhook deliveries. |
| **Hunt Risk-Zone** | Five-tier progressive slowdown multiplier triggered by daily OwO hunt counts (`200+` → `1.5x` up to `400+` → `3.0x`). |
| **HuntBot (`ah`)** | Automated passive OwO hunting sub-mechanic with its own return timer and inline `BEEP BOOP` password prompt, strictly isolated from security captchas. |
| **MADR 4.0.0** | Markdown Architectural Decision Records format with YAML frontmatter used in `03-decisions/`. |
| **ONNX Solver** | Local shared-session CPU neural inference engine used as the first solver tier for letterword image captchas. |
| **OwO Day** | Calendar day anchored to `00:00 America/Los_Angeles` (Pacific Time, DST-aware). |
| **Pending Turns** | Thread-safe `BossCoordinator` view reporting unfinished `"first"` and `"extra"` ticket turns for a given boss `battle_id`. |
| **QuestCoordinator** | Process-wide resolver matching peer-dependent quests (`action`, `pray`, `curse`, `cookie`, `battle_friend`) to visible same-guild helper accounts. |
| **ReconnectGovernor** | Fleet-wide pacing guard enforcing `3s` spacing on gateway `IDENTIFY`/`RESUME` and randomized `30–120s` backoff on mass disconnects (`>=10` within `5s`). |
| **Sparse Override** | Per-account JSON file storing only Tier 1 settings keys that differ from `global_settings.json`. |
| **Standby Mode** | Boot state allowing control-plane operation and gateway readiness without dispatching farm commands until accounts are explicitly activated. |
| **Two-Pass OCR** | Ephemeral PNG extraction strategy combining Pass 1 (`--psm 4` for quest text/rewards) and Pass 2 (`--psm 11` for right-aligned `x/y` counts). |
| **`v2_text`** | Native Component V2 multiline quest/checklist extraction path utilizing progress bar glyphs (`▰`/`▱`) without invoking OCR. |
| **Wave Launch** | Staggered account startup pattern (`wave_size: 10`, `1.5–3.5s` intra-wave, `3.0–6.0s` inter-wave). |
| **WaveShield** | Fleet-wide captcha dampening guard pausing non-flagged active siblings (`wave_hold`, `20–40m` + `10m` staggered resume) when `>= 3` distinct accounts hit captcha in `300s`. |
| **`ZBAK1`** | Password-derived authenticated backup envelope (`MAGIC "ZBAK1" | 16B salt | 12B nonce | AES-256-GCM ciphertext | 16B tag`). |
