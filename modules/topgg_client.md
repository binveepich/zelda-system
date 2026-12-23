# `modules/topgg_client` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Headless Top.gg AutoVote client using split Discord/Top.gg curl_cffi sessions.  Security invariants: - Raw Discord tokens are sent ONLY to `discord.com` via `discord_session`, routed strictly through the account's own Discord proxy (or direct if the account has no Discord proxy configured) — never through `auto_vote.proxy` or rotated voting proxies. - `Bearer <jwt>` is sent ONLY to Top.gg GraphQL endpoints using `__Secure-authjs.session-token`. - Raw tokens, session cookies, and proxy credentials are never logged.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `BOT_DISCORD_ID` | `'408785106942164992'` |
| `TOPGG_ENTITY_ID` | `'4283331369380249600'` |
| `TOPGG_CLIENT_ID` | `'422087909634736160'` |
| `TOPGG_REDIRECT` | `<str>` |
| `TOPGG_LOGIN_REFERER` | `str` |
| `GET_CURRENT_USER_QUERY` | `str` |
| `VOTE_STATUS_QUERY` | `str` |
| `VOTE_ENTITY_MUTATION` | `str` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `CloudflareChallenge`
Raised when Top.gg returns HTTP 403 with `cf-mitigated: challenge`.

### Class `TopGGRateLimitError`
Raised when Top.gg responds with HTTP 429 rate limiting.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, message, retry_after, context)` | — |

### Class `TopGGVoteResult`
Structured result of a Top.gg vote attempt.

### Class `TopGGClient`
Split-session async Top.gg client for a single Discord account.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, discord_token, proxy, bot_config, timeout, session_factory, discord_proxy)` | — |
| `get_session_expires_at(self)` | Return parsed session expiry Unix timestamp (or 30-day fallback only for validated sessions). |
| `async open(self)` | Open a single (optionally proxied) curl_cffi AsyncSession. |
| `async close(self)` | Safely close Top.gg and Discord sessions. |
| `session(self)` | Top.gg session (uses the Top.gg/AutoVote proxy when configured). |
| `login_session(self)` | Alias to the Top.gg session so CF cookies and IP match on top.gg. |
| `discord_session(self)` | Dedicated session for discord.com using only the account's own Discord proxy (or direct). |
| `get_session_token(self)` | — |
| `build_auth_header(self)` | — |
| `export_cookies(self)` | Export top.gg cookies from `login_session` as a dict. |
| `load_cookies(self, cookies)` | Load saved top.gg cookies into `login_session`. |
| `async warmup(self)` | — |
| `async fetch_csrf_token(self)` | — |
| `async trigger_signin(self, csrf_token)` | — |
| `async discord_authorize(self, authorize_url)` | — |
| `async exchange_callback(self, callback_url)` | — |
| `async run_oauth_flow(self)` | — |
| `async validate_session(self)` | — |
| `async validate_session_graphql(self)` | Validate cached Top.gg session via GraphQL GetCurrentUser. |
| `async check_vote_status(self, auth_header)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `parse_time_until_next_vote(raw_val, now)` | Parse Top.gg `timeUntilNextVote` (numeric ms, epoch ms, or ISO-8601 UTC timestamp).  Returns `(remaining_ms, next_vote_epoch_seconds)` or `(0, 0.0)` if invalid/past. |
| `encode_vote_data(trace_id, captcha_token)` | Encode `{"traceId": ..., "captcha"?: ...}` as base64 JSON for VoteEntity. |
| `extract_turnstile_providers(bot_config)` | Extract ordered Turnstile providers from Zelda's `settings.json` structure.  Reads explicit keys under `auto_vote` (`turnstile_service`, `yescaptcha_api_key`, `captchaly_api_key`, `capsolver_api_key`, `turnstile_retries`) and falls back to `security.captcha_solver` when `auto_vote` keys are left bla |
| `async solve_turnstile_async(bot_config, proxy)` | Solve Cloudflare Turnstile using configured Zelda providers in priority order. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`modules.file_logger`](file_logger.md), [`utils.proxy_manager`](../utils/proxy_manager.md)
- **External Library Roles**: `uuid`

## 5. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
