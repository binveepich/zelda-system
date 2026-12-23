# `modules/topgg_browser_voter` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Stealth headless Chromium AutoVote driver for Top.gg (Patchright/Playwright).  Security & proxy isolation invariants: - Browser navigation to Top.gg routes ONLY through `proxy`: the route AutoVote picked for this vote from `config/proxies.txt` (or the main IP when that list is empty). - Discord OAuth2 authorization (carrying the raw Discord token) NEVER runs through the Top.gg browser context or `auto_vote.proxy`. It runs via an isolated HTTP session routed strictly through `discord_proxy` (or direct if the account has no Discord proxy configured).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEFAULT_VOTE_TIMEOUT` | `90.0` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `BrowserBinaryMissingError`
Raised when Playwright/Patchright or Chromium executable is unavailable.

### Class `TopGGBrowserVoter`
Headless stealth Chromium voter implementing the same client contract as TopGGClient.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, discord_token, proxy, bot_config, timeout, discord_proxy, playwright_factory)` | — |
| `get_session_token(self)` | — |
| `export_cookies(self)` | — |
| `get_session_expires_at(self)` | — |
| `async open(self)` | — |
| `async close(self)` | Cancel pending response listeners and close browser/Playwright handles. |
| `async vote(self, cached_cookies, max_captcha_retries)` | Execute headless Top.gg vote under a strict outer timeout. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `normalize_socks5h(proxy_url)` | Upgrade `socks5://` to `socks5h://` for remote DNS resolution where supported. |
| `normalize_playwright_proxy(proxy_url)` | Parse `proxy_url` into a Playwright/Chromium proxy config dict without exposing secrets in logs. |
| `browser_binary_status()` | Check whether Patchright/Playwright and its Chromium executable are installed. |
| `parse_cooldown_remaining_ms(text)` | Extract remaining Top.gg vote cooldown in milliseconds from page text. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`modules.topgg_client`](topgg_client.md)

## 5. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
