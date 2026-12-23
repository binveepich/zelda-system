# JSON, TOML, Text & Binary State Store Dictionary

> Baseline: **Zelda System `Build b421`** | All files reside locally outside public specification repos and use atomic temp-file replacement.

## 1. Configuration Stores (User-Managed)

| Logical File | Format | Key Groups / Schema | Sensitivity |
| :--- | :--- | :--- | :--- |
| `accounts.json` | JSON | `accounts[]`: `{ name, token, channels[], enabled, proxy_id, settings_mode ("shared" \| "per_account") }` | **Secret** (contains Discord tokens) |
| `auth.json` | JSON (`schema_version = 2`) | Operator list (`id`, `email`, `display_name`, `role`, `password_hash`, `created_at`), session secret material | **Secret** (contains hashes & signing secret) |
| `captcha.toml` | TOML | `[solver]` (`service`, `turnstile_service`, `tier_retries`, `turnstile_retries`, `max_captcha_retries`, `image_captcha_max_retries`, `image_captcha_verify_timeout_sec`); `[keys]` (`captchaly`, `yescaptcha`, `nopecha`, `anticaptcha`, `capsolver`) | **Secret** (API keys) |
| `proxies.txt` | Line-delimited Text | 1 proxy per line (`#` comments); 6 supported formats (`host:port`, `user:pass@host:port`, `host:port@user:pass`, `host:port:user:pass`, `user:pass:host:port`, `protocol://...`); protocols `http`, `https`, `socks4`, `socks5`, `socks5h`, or omitted for `AutoProtocol` | **Secret** (may carry credentials) |
| `global_settings.json` | JSON (Tier 1) | `core.prefix`, `multi_account.*`, `stealth.*`, `security.*`, `webhook.*`, `auto_vote.*`, `reactionBot.*`, `level_grind.*`, `utilities.*`, `gambling.*`, `eco_automation.*`, `commands.*` | **Personal** (may hold channel/webhook refs) |
| `<uid>_settings.json` | JSON (Sparse Override) | Subset of Tier 1 dotted keys differing from `global_settings.json` | **Personal** |
| `custom_presets.json` | JSON | Named custom presets (`c_*`) with dotted patches, icon/color/pace metadata, and local accent overrides for built-in presets | **Personal** |

## 2. Runtime State Stores

| Logical File | Format | Purpose & Key Fields | Retention / Reset |
| :--- | :--- | :--- | :--- |
| `stats.json` | JSON | Debounced (`1.5s`) per-UID counters (`hunt_count`, `battle_count`, `owo_count`, `total_cmd_count`, `cash`/`current_cash`/`balance`, `cash_synced`, `owo_level`, `quest_data`, `next_quest_timer`, `gambling_stats`, `captchas_solved`, `bans_detected`, `warnings_detected`). | Persistent; flushed on exit. |
| `proxy_state.json` | JSON | Decoupled health metrics, latency, failure streaks, and resolved `AutoProtocol` per proxy entry. | Persistent runtime state. |
| `eco_state.json` | JSON | Per-UID `{ phase ("eco" \| "farm"), since, lootboxes, ... }`. | Persistent; atomic writer thread. |
| `drop_quota.json` | JSON | Per-UID `{ day, lootbox: { n, limit: 3, seen, sends }, crate: { n, limit: 3, seen, sends } }`. | Pruned daily at `00:00 America/Los_Angeles`. |
| `quest_rerolls.json` | JSON | Daily slot reroll ledger, locked/exhausted markers, and timestamps. | Aligned to `America/Los_Angeles`. |
| `resume_accounts.json` | JSON | List of clean non-flagged UIDs eligible to resume automatically after clean exit-`75` restart. | Valid for `MAX_AGE_SECONDS = 600s` (`60s` clock skew). |
| `webhook_templates.json` | JSON | Title/description/footer templates for `system_startup` and 7 event types; optional user override supported. | Static defaults + optional override. |
| `battle_species.json` / `battle_weapons.json` | JSON | Reference catalogs used by Team Builder B2 and Weapon Economy guards. | Static reference data. |
| `config_backups/*.bak` | JSON | Timestamped snapshots created automatically before mutating configs via the control plane. | Rolling backups. |
| `ocr_staging/` | PNG (Ephemeral) | Temporary downloaded quest/checklist cards processed by 2-pass OCR. | Deleted immediately after parsing. |

## 3. Binary Encrypted Archive Envelope (`ZBAK1`)

```text
Offset  Length   Field          Description
------  -------  -------------  -----------------------------------------------
0       5 B      MAGIC          ASCII literal "ZBAK1" (version 1 identifier)
5       16 B     SALT           CSPRNG random salt for PBKDF2-HMAC-SHA256
21      12 B     NONCE          CSPRNG random nonce for AES-256-GCM
33      N B      CIPHERTEXT     Encrypted snapshot payload (AAD = bytes[0..33])
33+N    16 B     GCM_TAG        AES-256-GCM authentication tag
```

- **KDF Parameters**: `PBKDF2-HMAC-SHA256`, `200,000` iterations, `32`-byte derived key.
- **Integrity**: Entire 33-byte header is bound as GCM `associated_data`; any modification fails closed with `DecryptError`.
