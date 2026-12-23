# `modules/webhook_manager` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Shared rate-limited Discord webhook transport for Zelda System.  Architecture: - GlobalRateLimiter: thread-safe token bucket shared across all accounts & loops - WebhookSender: dedicated background asyncio worker + thread-safe Queue, HTTPS URL validation, single reused ClientSession, Discord 429 Retry-After handling, exponential 5xx backoff, multipart binary uploads, and clean flush - all_ready_event: optional startup readiness gate preventing startup bursts - Template rendering & post-render sanitization guaranteeing zero raw {tokens} - WebhookManager: per-bot async facade wired into WebhookSender + GlobalRateLimiter

## 2. Design Invariants & Contracts
- Emits 1 mandatory coalesced `system_startup` summary plus 7 optional event groups (`rare_pet`, `captcha`, `captcha_solved`, `daily`, `boss`, `rare_boxes`, `vote`).
- Routes through `GlobalRateLimiter` (`3.0 req/s`), enforces `PRIORITY_CRITICAL (0) < HIGH (1) < LOW (2)`, handles `429 Retry-After` and exponential `5xx` backoff.
- Post-render sanitizer guarantees zero raw `{placeholder}` leaks and redacts secrets.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `WEBHOOK_USERNAME` | `'Zelda System'` |
| `WEBHOOK_SKY_COLOR` | `959977` |
| `ZELDA_BUILD` | `'b411'` |
| `WEBHOOK_EVENT_IDS` | `('rare_pet', 'captcha', 'captcha_solved', 'daily', 'boss', 'rare_boxes', 'vote')` |
| `RARE_PET_RANKS` | `('S', 'L', 'F', 'H', 'd', 'B')` |
| `PRIORITY_CRITICAL` | `0` |
| `PRIORITY_HIGH` | `1` |
| `PRIORITY_LOW` | `2` |
| `POLL_SECONDS` | `0.05` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `WebhookPriority`
Canonical webhook enqueue priority levels.

### Class `GlobalRateLimiter`
Limit callers across threads and event loops with a shared one-token bucket.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, rate_per_second)` | — |
| `set_rate(self, rate_per_second)` | Set the shared refill rate while preserving current bucket state. |
| `rate_per_second(self)` | — |
| `try_acquire(self)` | Take a token immediately, returning False when the bucket is empty. |
| `async acquire(self)` | Wait asynchronously until a shared token is available. |

### Class `SafeFormatDict`
Dict for `str.format_map` that substitutes missing keys with `'N/A'`.

### Class `WebhookSender`
Thread-safe shared Discord webhook sender with rate limiting & 429 retry.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, webhook_url, limiter, max_retries, start_worker)` | — |
| `start_loop(self)` | — |
| `stop(self, timeout)` | Flush queued webhook events up to `timeout` seconds and stop worker thread. |
| `send(self, data, webhook_url, image_bytes, filename, priority, event_id)` | Thread-safely enqueue a sanitized webhook payload for background delivery. |
| `async post_direct(self, url, payload, image_bytes, filename, session)` | POST a single sanitized webhook payload with Discord 429 & 5xx retry handling. |
| `async custom_send(self, data, webhook_url, image_bytes, filename)` | Deliver to an override webhook URL respecting GlobalRateLimiter and 429. |
| `async worker(self)` | — |

### Class `WebhookManager`
Per-bot async webhook manager delegating to the shared `WebhookSender`.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot, sender, min_interval_sec, max_retries)` | — |
| `async enqueue(self, payload, url, priority, image_bytes, filename, event_id)` | Sanitize and enqueue payload into the shared rate-limited `WebhookSender`. |
| `async emit(self, event_id, webhook_url, priority)` | Emit a Zelda System webhook event (supports `captcha_verified` alias -> `captcha_solved`). |
| `async send_captcha_verified(self, method, captcha_kind, captcha_type, solved_result, solve_duration, webhook_url)` | Enqueue a HIGH/CRITICAL priority `captcha_solved` notification with Zelda System branding. |
| `async flush(self, timeout)` | — |
| `async close(self, timeout)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `begin_fleet_startup()` | Hold webhook delivery briefly while fleet wave startup completes. |
| `mark_fleet_ready()` | Release deferred startup webhooks once fleet startup is complete. |
| `async await_all_ready(timeout)` | Wait asynchronously until `all_ready_event` is set or timeout elapses. |
| `is_valid_webhook_url(url)` | Return True if `url` is a syntactically valid HTTPS Discord webhook URL. |
| `render_template_text(text, context, is_url)` | Expand `{placeholder}` tokens safely without ever leaking raw `{...}` syntax. |
| `sanitize_webhook_payload(payload)` | Recursively eliminate any unexpanded `{token}` placeholders in a Discord payload. |
| `normalize_pet_rank_code(code)` | Normalize a rare pet rank label or code into canonical ('S','L','F','H','d','B') or ''. |
| `normalize_pet_ranks(ranks)` | Normalize a configured `pet_ranks` list preserving canonical order/uniqueness. |
| `resolve_webhook_url_for_event(cfg, event_id)` | Resolve webhook target URL supporting single-URL and security/activity split configs.  For security/captcha events: `webhook.security_url` -> `webhook.activity_url` -> `webhook.url` (plus legacy fallbacks). Single-webhook configs using only `webhook.url` resolve cleanly. |
| `resolve_webhook_config(cfg)` | Return normalized `webhook` configuration from canonical or legacy config dicts. |
| `parse_embed_color(color_val, default)` | Convert hex string (`#0EA5E9` / `0x0EA5E9`) or int into Discord color int. |
| `build_template_payload(template, context, username, avatar_url, ping_user_ids, image_bytes, include_timestamp)` | Render a Discord webhook JSON payload from a template dict and normalized context. |
| `get_shared_webhook_sender(default_url)` | Return the shared process-wide `WebhookSender` instance. |
| `shutdown_shared_webhook_senders(timeout)` | Flush and stop the shared process-wide `WebhookSender` cleanly. |
| `async emit_system_startup_webhook(bots, global_cfg, template_path)` | Emit one consolidated `system_startup` webhook after account startup waves complete. |
| `resolve_webhook_templates_path(base_dir)` | Resolve `webhook_templates.json` path with silent `config/` override support.  Precedence: 1. Manual user override in `<config_dir>/webhook_templates.json` 2. Default engine asset in `<data_dir>/webhook_templates.json` 3. Repository fallback `<BASE_DIR>/data/webhook_templates.json` (when DATA_DIR is |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `aiohttp`

## 6. Architectural Cross-References
- [AsyncAPI Event Contracts](../architecture/contracts/events/zelda-events-asyncapi.yaml)
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
