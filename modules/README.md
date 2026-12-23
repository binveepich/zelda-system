# `modules/` — External Integration Modules

> **Mode**: `PURE-ARCHITECTURE` (`Build b421`) — Specification blueprints only; zero executable code.

Captcha/HuntBot solvers, Top.gg voting backends, webhook transport, session logger, and humanizer.

## Sub-Packages
| Package | Summary |
| :--- | :--- |
| [`services/`](services/README.md) | Isolated third-party hCaptcha/image/Turnstile provider clients used by the tiered solver chain. |

## Module Specifications
| Specification | Scale | Summary |
| :--- | :--- | :--- |
| [`captcha_solver.md`](captcha_solver.md) | Medium-Large | External Integration Modules module |
| [`file_logger.md`](file_logger.md) | Medium-Large | Session-pinned file logger for Zelda System |
| [`huntbot_manager.md`](huntbot_manager.md) | Compact | Zelda System - HuntBot Upgrade Manager |
| [`huntbot_solver.md`](huntbot_solver.md) | Medium | Zelda System - HuntBot Password Solver |
| [`identity.md`](identity.md) | Medium | External Integration Modules module |
| [`tiered_solver.md`](tiered_solver.md) | Medium |  TieredCaptchaSolver - automatic multi-tier hCaptcha solving |
| [`topgg_browser_voter.md`](topgg_browser_voter.md) | Medium-Large | Stealth headless Chromium AutoVote driver for Top.gg (Patchright/Playwright) |
| [`topgg_client.md`](topgg_client.md) | Large (Core Subsystem) | Headless Top.gg AutoVote client using split Discord/Top.gg curl_cffi sessions |
| [`web_solver.md`](web_solver.md) | Medium-Large |  WebSolver - handles hCaptcha solving and the manual-solve queue |
| [`webhook_manager.md`](webhook_manager.md) | Large (Core Subsystem) | Shared rate-limited Discord webhook transport for Zelda System |
| [`zelda_human.md`](zelda_human.md) | Medium-Large | External Integration Modules module |
| [`zelda_logs.md`](zelda_logs.md) | Compact | External Integration Modules module |

---
Back to [Zelda System Root README](../README.md) · [Architecture Suite](../architecture/README.md)
